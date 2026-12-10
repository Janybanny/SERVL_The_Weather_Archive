# Introduction and Goals {#section-introduction-and-goals}

## Requirements Overview {#\_requirements_overview}

## Quality Goals {#\_quality_goals}

## Stakeholders {#\_stakeholders}

+--------------+---------------------------+---------------------------+
| Role/Name | Contact | Expectations |
+==============+===========================+===========================+
| _\<Role-1\>_ | _\<Contact-1\>_ | _\<Expectation-1\>_ |
+--------------+---------------------------+---------------------------+
| _\<Role-2\>_ | _\<Contact-2\>_ | _\<Expectation-2\>_ |
+--------------+---------------------------+---------------------------+

# Context and Scope {#section-context-and-scope}

## Business Context {#\_business_context}

**\<Diagram or Table\>**

**\<optionally: Explanation of external domain interfaces\>**

## Technical Context {#\_technical_context}

**\<Diagram or Table\>**

**\<optionally: Explanation of technical interfaces\>**

**\<Mapping Input/Output to Channels\>**

# Solution Strategy {#section-solution-strategy}

This chapter summarises the fundamental decisions and solution approaches that shape the architecture of **The Weather Archive**. Building blocks are described in detail in chapter 5, runtime flows in chapter 6, cross-cutting concepts (e.g. caching, error handling) in chapter 8, and individual architecture decisions in chapter 9.

## Overview {#_solution_strategy_overview}

The Weather Archive is built as a **serverless, event-driven application on AWS**. All backend logic runs in **AWS Lambda functions written in C# (.NET)**, so we have no servers to run and costs grow with usage. Images and videos are stored in Amazon S3, metadata in Amazon RDS for PostgreSQL, and Redis Cloud caches read results.

The system consists of four parts:

| Part | Responsibility | Triggered by |
|---|---|---|
| **FrontendWebApplication** | Search page with autocomplete. Topic view with video, plot, date picker, and hour slider | User (browser) |
| **APIService** (multiple Lambdas) | REST API: topic autocomplete, available dates/hours, video and plot data per date, webcam upload | HTTP requests via API Gateway |
| **PictureService** (Lambda) | Compresses new images | S3 event: new object in the uncompressed bucket |
| **VideoService** (Lambda) | Builds one video per topic from the images of the last full day | Time-based schedule (daily) |

Storage:

| Store | Content |
|---|---|
| **S3 – uncompressed bucket** | Original high-resolution webcam images |
| **S3 – compressed bucket** | Compressed images (input for the video) |
| **S3 – video bucket** | One video per topic and day |
| **RDS PostgreSQL** | Topics, image entries (location, topic, timestamp, weather metadata), videos |
| **Redis Cloud** | Cache for read results of the APIService |

---

## Technology Decisions {#_technology_decisions}

| Concern | Decision | Reason |
|---|---|---|
| Programming language | **C# on .NET 10** (AWS Lambda managed runtime, LTS) | The team knows C#. AWS offers an LTS managed runtime that it updates automatically. One language for all Lambdas keeps build, tests, and shared code consistent. |
| API entry point | **Amazon API Gateway (REST API)** | Routes HTTP requests to the API Lambdas. Has built-in **API keys and usage plans** for webcam authentication (US 12). |
| Data access | `AWSSDK.S3`, `Npgsql` (+ Dapper), `StackExchange.Redis` | Standard, well-maintained .NET clients for S3, Postgres, and Redis. |
| Image storage | **Amazon S3**, separate buckets for uncompressed and compressed images | Required by the spec. Separate buckets allow different lifecycle rules (e.g. originals → Glacier) and prevent the PictureService from triggering itself. |
| Image compression | **SkiaSharp** (MIT), scale to max. 1280 px width, JPEG/WebP quality ≈ 75–80 | Fast, maintained by Microsoft, simple license. *Alternatives:* ImageSharp (license conditions), NetVips, Magick.NET, ffmpeg. |
| Video creation | **ffmpeg** (static binary as a Lambda layer), controlled via `FFMpegCore`, output H.264 MP4 | ffmpeg is the de-facto standard. MP4/H.264 plays natively in every browser through the HTML5 `<video>` element. |
| Metadata storage | **Amazon RDS for PostgreSQL** | Required by the spec. Hourly averages are computed in SQL (`date_trunc('hour', ts)` + `AVG`). |
| Cache | **Redis Cloud** | Required by the spec (US 18–21). |
| Triggering the PictureService | **S3 `ObjectCreated` event** on the uncompressed bucket | Native AWS integration, no extra components. The new image is the actual event the service reacts to. (The original diagram shows an event from the DB; see 4.6.) |
| Scheduling | **Amazon EventBridge Scheduler**, daily shortly after midnight (Europe/Vienna) | Starts the VideoService for the last full day (US 26). |
| Frontend | **Single-page application**, hosted as static files on **S3 + CloudFront** | No server needed, accessible in any browser. Framework: React or Blazor WebAssembly (to be decided; Blazor would keep the whole stack in C#). |
| Plot | **Chart.js** (or a Blazor wrapper for it) | Light library for line charts (temperature, humidity, air pressure). |
| Infrastructure as Code | **AWS SAM** or **AWS CDK (C#)** | Reproducible deployment of Lambdas, API Gateway, buckets, scheduler, and IAM roles. |
| Secrets | **AWS Secrets Manager** | DB credentials and the Redis Cloud connection string are not kept in code. |

---

## Top-Level Decomposition {#_top_level_decomposition}

The decomposition follows these fundamental decisions:

- **Separation by responsibility:** one Lambda per task (API, compression, video). Each part can be developed, deployed, and scaled on its own.
- **Event-driven processing:** compression is **decoupled from upload**. The webcam only waits for the image to be stored. A new image in S3 triggers the compression asynchronously.
- **Batch processing for videos:** the VideoService runs **once a day** and builds one video per topic from the previous day's images. Each image belongs to exactly one day and therefore to exactly one video (US 29).
- **Separate buckets per processing stage** (uncompressed → compressed → video). Each stage can get its own lifecycle and access rules, and the PictureService cannot trigger itself.
- **Data loaded once per date:** the frontend loads video and plot data once per selected date. The **hour slider works client-side only**, so moving it causes no API calls.

---

## Caching Strategy {#_caching_strategy}

The APIService follows the **cache-aside** pattern. It reads from Redis Cloud first and goes to PostgreSQL only on a cache miss (US 18–21). Mainly read results are cached (topics, available dates/hours, data per topic and date). Data of past days no longer changes and can stay in the cache for a long time. If Redis fails, the API falls back to the database.

---

## Approaches to Achieve Quality Goals {#_approaches_to_achieve_quality_goals}

| Quality goal | Approach |
|---|---|
| **Performance** | Redis cache-aside. Compressed images and one compact MP4 per day. Data loaded once per date, so the hour slider works without API calls. Frontend delivered via CloudFront. Aggregations done in SQL. |
| **Scalability** | Lambdas scale automatically. Upload is decoupled from compression (async S3 event). The VideoService handles topics independently and can fan out to one invocation per topic. |
| **Security** | Webcam uploads need an API Gateway **API key** (US 12). Users only have read access. All buckets are private, and videos are served through **presigned URLs**. Lambdas use least-privilege IAM roles. Secrets live in Secrets Manager. RDS runs in a private subnet. |
| **Reliability** | Async invocations with retries and a **dead-letter queue** (SQS) for failed picture/video jobs. Idempotent processing (same key, `video_id`), so retries create no duplicates. |
| **Usability** | Google-like start page (US 1). Autocomplete only allows valid topics (US 3). Only available dates and hours can be selected (US 7–8). Clear error messages (US 4, 10). |
| **Maintainability** | One language (C#) for all Lambdas. Shared library for DB/S3/Redis access. One Lambda per responsibility. Infrastructure as Code. OpenAPI spec for the REST API. |
| **Cost efficiency** | Pay-per-use serverless. Compression cuts storage and traffic costs. Lifecycle rule moves originals to S3 Glacier. |

### Error handling
- **Webcams** get standard HTTP status codes with a JSON error body (US 13): `400` invalid or missing fields, `403` missing or invalid API key (API Gateway), `413` image too large, `500`/`503` internal error.
- **Users** see human-readable messages, e.g. *"Please select a city from the list."* or *"No data available for Vienna on 11/11/2022."* (US 4, 10).

---

## Key Decisions and Open Points {#_key_decisions_and_open_points}

The most important architecture decisions are documented in **chapter 9**.

| Topic | Decision / status | → |
|---|---|---|
| PictureService trigger | S3 event instead of the DB event in the given diagram | ch. 9 |
| Video period | One video per topic and day | ch. 9 |
| Image compression | SkiaSharp instead of ffmpeg | ch. 9 |
| Upload of large images | Direct POST vs. presigned S3 URL (open) | ch. 9 |
| Frontend framework | React vs. Blazor WebAssembly (open) | ch. 9 |

---

# Building Block View {#section-building-block-view}

## Whitebox Overall System {#\_whitebox_overall_system}

```mermaid

architecture-beta
  group aws(cloud)[AWS]

    service frontend(internet)[Frontend] in aws
    service api(logos:aws-lambda)[ApiService] in aws
    service picture(logos:aws-lambda)[PictureService] in aws
    service video(logos:aws-lambda)[VideoService] in aws
    service s3uncompressed(logos:aws-s3)[UncompressedS3] in aws
    service s3compressed(logos:aws-s3)[CompressedS3] in aws
    service s3video(logos:aws-s3)[VideoS3] in aws
    service postgresdb(logos:aws-rds)[MetadataDB] in aws
    junction junctioncenter in aws

  group rediscloud(cloud)[REDIS Cloud]
    service redis(logos:redis)[Cache] in rediscloud

  service webcam1(mdi:webcam)[Webcams]
  service user(mdi:user)[User]


  frontend:R--> L:api
  api:B -- T:junctioncenter
  junctioncenter:L --> R:s3uncompressed
  junctioncenter:R --> L:postgresdb 
  junctioncenter:B --> T:s3video

  picture:R <-- L:s3uncompressed
  picture:B --> T:s3compressed

  video:L --> R:s3compressed
  video:R --> L:s3video

  api:R --> L:redis

  webcam1:B --> T:api
  user:B --> T:frontend
  

```

Motivation

: _\<text explanation\>_

Contained Building Blocks

: _\<Description of contained building block (black boxes)\>_

Important Interfaces

: _\<Description of important interfaces\>_

### \<Name black box 1\> {#\_name_black_box_1}

_\<Purpose/Responsibility\>_

_\<Interface(s)\>_

_\<(Optional) Quality/Performance Characteristics\>_

_\<(Optional) Directory/File Location\>_

_\<(Optional) Fulfilled Requirements\>_

_\<(optional) Open Issues/Problems/Risks\>_

### \<Name black box 2\> {#\_name_black_box_2}

_\<black box template\>_

### \<Name black box n\> {#\_name_black_box_n}

_\<black box template\>_

### \<Name interface 1\> {#\_name_interface_1}

...​

### \<Name interface m\> {#\_name_interface_m}

## Level 2 {#\_level_2}

### White Box _\<building block 1\>_ {#\_white_box_building_block_1}

_\<white box template\>_

### White Box _\<building block 2\>_ {#\_white_box_building_block_2}

_\<white box template\>_

...​

### White Box _\<building block m\>_ {#\_white_box_building_block_m}

_\<white box template\>_

## Level 3 {#\_level_3}

### White Box \<\_building block x.1\_\> {#\_white_box_building_block_x_1}

_\<white box template\>_

### White Box \<\_building block x.2\_\> {#\_white_box_building_block_x_2}

_\<white box template\>_

### White Box \<\_building block y.1\_\> {#\_white_box_building_block_y_1}

_\<white box template\>_

# Architecture Decisions {#section-design-decisions}

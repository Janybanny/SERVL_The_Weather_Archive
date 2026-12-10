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

# Solution Strategy

This chapter summarises the fundamental decisions and solution approaches that shape the architecture of **The Weather Archive**. Building blocks are described in detail in the [Building Block View](#building-block-view), runtime flows in the [Runtime View](#runtime-view), cross-cutting concepts (e.g. caching, error handling) in [Cross-cutting Concepts](#cross-cutting-concepts), and individual architecture decisions in [Architecture Decisions](#architecture-decisions).

## Overview

The Weather Archive is built as a **serverless, event-driven application on AWS**. All backend logic runs in **AWS Lambda functions written in C# (.NET)**, so we have no servers to run and costs grow with usage. Images and videos are stored in Amazon S3, metadata in Amazon RDS for PostgreSQL, and Redis Cloud caches read results.

The system consists of four parts:

| Part                              | Responsibility                                                                                   | Triggered by                                    |
|-----------------------------------|--------------------------------------------------------------------------------------------------|-------------------------------------------------|
| **FrontendWebApplication**        | Search page with autocomplete. Topic view with video, plot, date picker, and hour slider         | User (browser)                                  |
| **APIService** (multiple Lambdas) | REST API: topic autocomplete, available dates/hours, video and plot data per date, webcam upload | HTTP requests via API Gateway                   |
| **PictureService** (Lambda)       | Compresses new images                                                                            | S3 event: new object in the uncompressed bucket |
| **VideoService** (Lambda)         | Builds one video per topic from the images of the last full day                                  | Time-based schedule (daily)                     |

Storage:

| Store                        | Content                                                                      |
|------------------------------|------------------------------------------------------------------------------|
| **S3 – uncompressed bucket** | Original high-resolution webcam images                                       |
| **S3 – compressed bucket**   | Compressed images (input for the video)                                      |
| **S3 – video bucket**        | One video per topic and day                                                  |
| **RDS PostgreSQL**           | Topics, image entries (location, topic, timestamp, weather metadata), videos |
| **Redis Cloud**              | Cache for read results of the APIService                                     |

## Technology Decisions

| Concern              | Decision                                                                        | Reason                                                                               |
|----------------------|---------------------------------------------------------------------------------|--------------------------------------------------------------------------------------|
| Language             | **C# / .NET 10** (Lambda managed runtime, LTS)                                  | Team knowledge. One language for all Lambdas. AWS updates the runtime automatically. |
| Compute              | **AWS Lambda**                                                                  | Required by the spec. No servers to run, scales automatically.                       |
| API & authentication | **API Gateway** with **API keys** for webcams                                   | Built-in authentication for webcam uploads (US 12).                                  |
| Storage              | **S3** (images, videos), **RDS PostgreSQL** (metadata), **Redis Cloud** (cache) | Required by the spec.                                                                |
| Image compression    | **SkiaSharp**                                                                   | Fast, MIT license. Runs on Lambda without a layer (native Linux assets via NuGet).   |
| Video creation       | **ffmpeg** (Lambda layer) → MP4/H.264                                           | De-facto standard. MP4 plays natively in every browser.                              |
| Event & scheduling   | **S3 events** (PictureService), **EventBridge Scheduler** (VideoService)        | Native AWS integration, no extra components.                                         |
| Frontend             | **Single-page application** on **S3 + CloudFront**                              | No server needed, accessible in any browser.                                         |
| Infrastructure       | **AWS SAM / CDK**, secrets in **Secrets Manager**                               | Reproducible deployment, no secrets in code.                                         |

## Top-Level Decomposition

The decomposition follows these fundamental decisions:

- **Separation by responsibility:** one Lambda per task (API, compression, video). Each part can be developed, deployed, and scaled on its own.
- **Event-driven processing:** compression is **decoupled from upload**. The webcam only waits for the image to be stored. A new image in S3 triggers the compression asynchronously.
- **Batch processing for videos:** the VideoService runs **once a day** and builds one video per topic from the previous day’s images. Each image belongs to exactly one day and therefore to exactly one video (US 29).
- **Separate buckets per processing stage** (uncompressed → compressed → video). Each stage can get its own lifecycle and access rules, and the PictureService cannot trigger itself.
- **Data loaded once per date:** the frontend loads video and plot data once per selected date. The **hour slider works client-side only**, so moving it causes no API calls.

## Caching Strategy

The APIService follows the **cache-aside** pattern. It reads from Redis Cloud first and goes to PostgreSQL only on a cache miss (US 18–21). Mainly read results are cached (topics, available dates/hours, data per topic and date). Data of past days no longer changes and can stay in the cache for a long time. If Redis fails, the API falls back to the database.

→ Cache keys, TTLs, and invalidation: [Cross-cutting Concepts](#cross-cutting-concepts).

## Approaches to Achieve Quality Goals

| Quality goal        | Motivation                                        | Approach                                                                                                                                                   |
|---------------------|---------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Performance**     | Users expect video and plot to load quickly       | Redis cache-aside, compressed images, one compact MP4 per day, one request per date (slider client-side), frontend via CloudFront CDN, aggregations in SQL |
| **Scalability**     | Many cities, one image per webcam every 5 minutes | Lambdas scale automatically. Upload decoupled from processing. VideoService can fan out to one invocation per topic                                        |
| **Security**        | Only authorised webcams may upload data           | API keys via API Gateway, read-only access for users, private buckets with presigned URLs, least-privilege IAM roles, secrets in Secrets Manager           |
| **Reliability**     | Lost images or failed videos must be retryable    | Async invocations with retries and a dead-letter queue, idempotent processing (same key, image ↔ video mapping)                                            |
| **Usability**       | Simple, Google-like operation                     | Only valid topics, dates, and hours can be selected. Human-readable error messages for users, meaningful HTTP status codes for webcams                     |
| **Maintainability** | Small team, clear structure                       | One language (C#), one Lambda per responsibility, shared library for data access, Infrastructure as Code                                                   |
| **Cost efficiency** | Archive grows continuously                        | Pay-per-use serverless, compression reduces storage and traffic, originals moved to S3 Glacier through a lifecycle rule                                    |

## Key Decisions and Open Points

The most important architecture decisions are documented in [Architecture Decisions](#architecture-decisions), risks and technical debt in [Risks and Technical Debts](#risks-and-technical-debts). Summary:

| Topic                                         | Decision / status                                     | Documented in             |
|-----------------------------------------------|-------------------------------------------------------|---------------------------|
| PictureService trigger                        | S3 event instead of the DB event in the given diagram | Architecture Decisions    |
| Video period                                  | One video per topic and day                           | Architecture Decisions    |
| Image compression                             | SkiaSharp instead of ffmpeg                           | Architecture Decisions    |
| Upload of large images                        | Direct POST vs. presigned S3 URL (open)               | Architecture Decisions    |
| Frontend framework                            | React vs. Blazor WebAssembly (open)                   | Architecture Decisions    |
| .NET cold starts, network path to Redis Cloud | Risks                                                 | Risks and Technical Debts |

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

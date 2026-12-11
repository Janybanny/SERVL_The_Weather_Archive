---
date: November 2026
title: '![arc42](images/arc42-logo.svg) Template'
---

#

**About arc42**

arc42, the template for documentation of software and system
architecture.

Template Version 9.1.3-EN. (based upon AsciiDoc version), November 2026

Created, maintained and © by Dr. Peter Hruschka, Dr. Gernot Starke and
contributors. See <https://arc42.org>.

# Introduction and Goals

## Requirements Overview

## Quality Goals

## Stakeholders

| Role/Name    | Contact         | Expectations        |
| ------------ | --------------- | ------------------- |
| _\<Role-1\>_ | _\<Contact-1\>_ | _\<Expectation-1\>_ |
| _\<Role-2\>_ | _\<Contact-2\>_ | _\<Expectation-2\>_ |

# Architecture Constraints

# Context and Scope

## Business Context

**\<Diagram or Table\>**

**\<optionally: Explanation of external domain interfaces\>**

## Technical Context

**\<Diagram or Table\>**

**\<optionally: Explanation of technical interfaces\>**

**\<Mapping Input/Output to Channels\>**

# Solution Strategy

# Building Block View

## Whitebox Overall System

The diagram below illustrates the high-level building blocks and data flows of The Weather Archive across AWS, Redis Cloud, and external clients.

```mermaid

architecture-beta
  group aws(cloud)[AWS]

    service frontend(mdi:application-outline)[Frontend] in aws
    service api(logos:aws-lambda)[ApiService] in aws
    service picture(logos:aws-lambda)[PictureService] in aws
    service video(logos:aws-lambda)[VideoService] in aws
    service s3image(logos:aws-s3)[ImageS3] in aws
    service s3video(logos:aws-s3)[VideoS3] in aws
    service postgresdb(logos:aws-rds)[MetadataDB] in aws
    junction junctioncenter in aws

  group rediscloud(cloud)[REDIS Cloud]
    service redis(logos:redis)[Cache] in rediscloud

  service webcam1(mdi:webcam)[Webcams]
  service user(mdi:user)[User]


  frontend:R--> L:api
  api:B -- T:junctioncenter
  junctioncenter:L --> R:s3image
  junctioncenter:R --> L:postgresdb
  junctioncenter:B --> T:s3video

  picture:R --> L:s3image

  video:T --> B:s3image
  video:R --> L:s3video

  api:R --> L:redis

  webcam1:B --> T:api
  user:B --> T:frontend


```

Motivation

As a student team building The Weather Archive, we are developing a serverless web application that turns 5-minute webcam snapshots and weather data into an accessible archive of time-lapse videos and hourly plots.

Contained Building Blocks

| Building Block (Diagram Name) | Type / Technology                      | Responsibility & Description                                                                                                                                          |
| :---------------------------- | :------------------------------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **User**                      | External Actor                         | End user accessing the weather archive in a web browser to search for cities and view time-lapse videos and weather plots for selected dates and hours.               |
| **Webcams**                   | External System                        | Cameras deployed across cities that send images and weather metadata (temperature, humidity, air pressure, timestamp) every 5 minutes via a REST API.                 |
| **Frontend**                  | Web Application (HTML, JS, CSS on AWS) | Provides the user interface, including a landing page with search as well as a detail view featuring a video player, weather data plot, date picker, and hour slider. |
| **ApiService**                | AWS Lambda (with API Gateway)          | Central REST interface that authenticates webcams via API key, ingests images and metadata, and delivers topics, metadata, and video links to the frontend.           |
| **PictureService**            | AWS Lambda (Event-driven)              | Asynchronously retrieves newly uploaded raw images, compresses/resizes them, saves the compressed images back to `ImageS3`, and deletes the original raw images.      |
| **VideoService**              | AWS Lambda (Scheduled / EventBridge)   | Runs on a recurring schedule, reads compressed images and metadata, renders a browser-compatible video per time window/topic, and stores the resulting video.         |
| **ImageS3**                   | AWS S3 Bucket                          | Single object storage bucket for webcam images, holding raw uploads prior to processing and compressed images used as inputs for video rendering.                     |
| **VideoS3**                   | AWS S3 Bucket                          | Object storage for rendered time-lapse videos retrieved by `ApiService` for delivery to the frontend.                                                                 |
| **MetadataDB**                | AWS RDS (PostgreSQL)                   | Relational database storing all metadata (weather values, timestamps, topics/cities, storage paths for images/videos, and processing state).                          |
| **Cache**                     | Redis Cloud (Redis)                    | In-memory cache storing frequently requested results (topics and time ranges) to improve response times.                                                              |

Interfaces

The table below summarizes the key external and internal interfaces connecting the building blocks of The Weather Archive:

| **Interface**                     | Source → Target                      | Protocol / Trigger     | Payload & Contract                                                  |
| :---------------------------- | :----------------------------------- | :--------------------- | :------------------------------------------------------------------ |
| **User UI Access**            | `User` → `Frontend`                  | HTTPS (Browser)        | Serves static HTML/JS/CSS web app pages.                            |
| **Client Query API**          | `Frontend` → `ApiService`            | REST / HTTPS (`GET`)   | Requests topics, valid dates/hours, hourly metrics, and video URLs. |
| **Webcam Ingestion API**      | `Webcams` → `ApiService`             | REST / HTTPS (`POST`)  | Sends image, city, timestamp, and weather data with API key.        |
| **Image & Video Storage**     | `ApiService` → `ImageS3` / `VideoS3` | AWS SDK (S3)           | Uploads raw images and retrieves rendered video URLs.               |
| **Metadata Persistence**      | `ApiService` → `MetadataDB`          | SQL / TCP (PostgreSQL) | Writes weather records and queries historical time-series data.     |
| **Response Caching**          | `ApiService` → `Cache`               | Redis Protocol (TLS)   | Reads/writes cached JSON responses keyed by city and timeframe.     |
| **Image Compression Trigger** | `ImageS3` → `PictureService`         | S3 ObjectCreated Event | Compresses image, resaves to `ImageS3`, deletes original image.     |
| **Scheduled Video Rendering** | `EventBridge` → `VideoService`       | Cron / Rate Schedule   | Renders unprocessed `ImageS3` images into video on `VideoS3`.       |

## Level 2

### White Box Frontend

```mermaid
architecture-beta
  group frontend(mdi:application-outline)[Frontend]
    service search (mdi:application-outline) [Search Page] in frontend
    service topic (mdi:application-outline) [Topic Page] in frontend


  service api (logos:aws-lambda) [ApiService]
  service user (mdi:user) [User]
  junction userjunction
  junction apijunction


  search:R --> L:topic
  user:B --> T:search
  user:R -- L:userjunction
  userjunction:B --> T:topic

  topic:B --> T:api
  search:B -- T:apijunction
  apijunction:R --> L:api

```

**Motivation:** We want to keep a static site with client side components, which call the needed api endpoints, so we can easily host it without needing a complex host setup.

| **Building Blocks** | Description                                                                  |
| :-------------- | :--------------------------------------------------------------------------- |
| Search Page     | Allows users to autocomplete topics and forwards to the relevant topic pages |
| Topic Page      | Allows users to view the data for a topic                                    |
| User            | User using the frontend                                                      |
| ApiService      | Allows the frontend to fetch data and autocomplete                           |

| **Interface**    | Description                                                                             |
| :----------- | :-------------------------------------------------------------------------------------- |
| Date Picker  | Loads the data for that specific date on the relevant topic                             |
| Time Slider  | Forwards the video to the relevant timestamp and updates the plot to the time specified |
| AutoComplete | Allows the frontend to get autocomplete suggestions                                     |
| FetchVideo   | Allows the frontend to fetch videos from the ApiService                                 |
| FetchData    | Allows the frontend to fetch data from the ApiService                                   |

### White Box ApiService

### White Box ApiService

```mermaid
architecture-beta
  group api(logos:aws-lambda)[ApiSerice]
    service autocomplete (logos:aws-lambda) [AutoComplete] in api
    service addData (logos:aws-lambda) [AddData] in api
    service fetchvideo (logos:aws-lambda) [FetchVideo] in api
    service fetchdata (logos:aws-lambda) [FetchData] in api

  service webcams (mdi:webcam) [Webcams]
  service frontend (mdi:application-outline) [Frontend]
  service s3image (logos:aws-s3) [ImageS3]
  service s3video (logos:aws-s3) [VideoS3]
  service rds (logos:aws-rds) [RDS]
  service cash (logos:redis) [Redis Cloud]

  junction frontendleftjunction
  junction frontendrightjunction
  junction fetchdatajunction
  junction adddatajunction

  webcams:B --> T:addData

  frontend:L -- R: frontendleftjunction
  frontend:R -- L: frontendrightjunction
  frontend:B --> T:autocomplete

  frontendrightjunction:B --> T:fetchvideo
  fetchvideo:B --> T:s3video

  frontendleftjunction:B --> T:fetchdata

  fetchdata:B --> T:rds

  autocomplete:B -- T:fetchdatajunction

  fetchdatajunction:L --> R:rds
  fetchdatajunction:B --> T: cash

  addData:B -- T:adddatajunction

  adddatajunction:R --> L:rds
  adddatajunction:B --> T:s3image



```

**Motivation:** AWS Lambda Functions are used to save and fetch data if required. This is a requirement by the customer. Since the autocomplete is the function that is needed most quickly, and most often it is cached. Requesting data itself is not very complicated and a rather simple request that isn't done too often, so it is not cached.

| **Building Block** | Description |
| :------------- | :---------- |
| Webcams | Webcams upload data to the system every 5 minutes |
| Frontend | The frontend shows data to the user and fetches it from the ApiService |
| ImageS3 | This bucket stores images, either compressed or uncompressed |
| VideoS3 | This bucket stores videos |
| RDS | This postgres database stores all the weather data |
| Redis Cloud | This is a cache, which caches Autocomplete data, so that it is available more quickly for users |
| AutoComplete | autocompletes available topics, so the user can select which one to look at |
| AddData | Allows webcams to add both image and weather data |
| FetchVideo | serves weather videos for specified days |
| FetchData | serves weather data for specified days |

| **Interface** | Description |
| :-------- | :---------- |
| Webcams → AddData | Webcams push image + weather data every 5 minutes (HTTP POST). Only inbound interface of the ApiService from outside the platform. |
| Frontend → AutoComplete | Frontend requests topic suggestions for autocompletion; response = list of available topics. |
| Frontend → FetchVideo | Frontend requests weather videos for a specified set of days. |
| Frontend → FetchData | Frontend requests weather data (measurements/values) for a specified set of days. |
| FetchData → RDS | Read access to all weather measurement data (Postgres). |
| FetchVideo → VideoS3 | Read access to stored video objects. |
| AddData → RDS | Write access: inserts new weather data |
| AddData → ImageS3 | Write access: stores uploaded webcam images |
| AutoComplete → RDS | Read access to topic/metadata set when the cache is cold. |
| AutoComplete → Redis Cloud | Read access to the cached topic list (fast path, cache hit). |

Note on the shared junction: `fetchdatajunction` is drawn between **FetchData**, **RDS** and **Redis Cloud**, and **AutoComplete** attaches to the same junction. So I9/I10 are modelled as data‑layer interfaces used by both AutoComplete and FetchData, not as an AutoComplete → FetchData lambda-to-lambda call.

### White Box PictureService

```mermaid
architecture-beta
  service picture (logos:aws-lambda) [PictureService]
  service s3 (logos:aws-s3) [ImageS3]

  picture:R <--> L:s3
```

**Motivation:** The Picture Service takes newly uploaded images from the ImageS3 bucket, compresses the images and then updates them in the bucket. An AWS Lambda Function is used, since the customer requires it. The function is seperate from the ApiService to seperate concerns and more easily update the compression methods, if needed.

| **Building Block**             | Description                                                                                                                         |
| :----------------------------- | :---------------------------------------------------------------------------------------------------------------------------------- |
| ImageS3 bucket                 | stores images. Sends event notifications to the PictureService when a new picture is added to start the function                    |
| PictureService lambda function | Triggered from the ImageS3 bucket. Takes the image from the bucket, compresses it, then updates the image with the compressed image |

| **Interface**   | Description                 |
| :-------------- | :-------------------------- |
| S3 Notification | Triggers the PictureService |

### White Box VideoService

```mermaid
architecture-beta
  service trigger (mdi:clock-time-three) [Trigger]
  service video (logos:aws-lambda) [VideoService]
  service s3image (logos:aws-s3) [ImageS3]
  service s3video (logos:aws-s3) [VideoS3]

  video:R --> L:s3image
  video:L --> R:s3video
  trigger:B --> T:video
```

**Motivation:** The Video Service runs daily and creates timelaps videos from the weather pictures for the last full day (depending on the timezone of the images). It runs only once a day, so an aws lambda function is used, since it doesn't require a running server all the time.

| **Building Blocks**              | Description                                                                                                                                                                     |
| :------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| ImageS3 bucket                   | Stores images that need to be formed into a video                                                                                                                               |
| VideoService aws lambda function | Grabs images for the last full day from the ImageS3 bucket and then creates a video out of them. Adds timestamps to the video for each hour and stores it in the VideoS3 bucket |
| VideoS3 bucket                   | stores the videos for the full days                                                                                                                                             |

| **Interface**            | Description                                 |
| :----------------------- | :------------------------------------------ |
| Daily AWS Lambda Trigger | Triggers the function for the last full day |

# Runtime View

## \<Runtime Scenario 1\>

- _\<insert runtime diagram or textual description of the scenario\>_

- _\<insert description of the notable aspects of the interactions
  between the building block instances depicted in this diagram.\>_

## \<Runtime Scenario 2\>

## …​

## \<Runtime Scenario n\>

# Deployment View

## Infrastructure Level 1

**_\<Overview Diagram\>_**

Motivation  
_\<explanation in text form\>_

Quality and/or Performance Features  
_\<explanation in text form\>_

Mapping of Building Blocks to Infrastructure  
_\<description of the mapping\>_

## Infrastructure Level 2

### _\<Infrastructure Element 1\>_

_\<diagram + explanation\>_

### _\<Infrastructure Element 2\>_

_\<diagram + explanation\>_

…​

### _\<Infrastructure Element n\>_

_\<diagram + explanation\>_

# Cross-cutting Concepts

## _\<Concept 1\>_

_\<explanation\>_

## _\<Concept 2\>_

_\<explanation\>_

…​

## _\<Concept n\>_

_\<explanation\>_

# Architecture Decisions

# Quality Requirements

## Quality Requirements Overview

## Quality Scenarios

# Risks and Technical Debts

# Glossary

| Term         | Definition         |
| ------------ | ------------------ |
| _\<Term-1\>_ | _\<definition-1\>_ |
| _\<Term-2\>_ | _\<definition-2\>_ |

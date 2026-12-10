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

---
date: November 2026
title: "![arc42](images/arc42-logo.svg) Template"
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
|--------------|-----------------|---------------------|
| *\<Role-1\>* | *\<Contact-1\>* | *\<Expectation-1\>* |
| *\<Role-2\>* | *\<Contact-2\>* | *\<Expectation-2\>* |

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
*\<text explanation\>*

Contained Building Blocks  
*\<Description of contained building block (black boxes)\>*

Important Interfaces  
*\<Description of important interfaces\>*

### \<Name black box 1\>

*\<Purpose/Responsibility\>*

*\<Interface(s)\>*

*\<(Optional) Quality/Performance Characteristics\>*

*\<(Optional) Directory/File Location\>*

*\<(Optional) Fulfilled Requirements\>*

*\<(optional) Open Issues/Problems/Risks\>*

### \<Name black box 2\>

*\<black box template\>*

### \<Name black box n\>

*\<black box template\>*

### \<Name interface 1\>

…​

### \<Name interface m\>

## Level 2

### White Box *\<building block 1\>*

*\<white box template\>*

### White Box *\<building block 2\>*

*\<white box template\>*

…​

### White Box *\<building block m\>*

*\<white box template\>*

## Level 3

### White Box \<\_building block x.1\_\>

*\<white box template\>*

### White Box \<\_building block x.2\_\>

*\<white box template\>*

### White Box \<\_building block y.1\_\>

*\<white box template\>*

# Runtime View

## \<Runtime Scenario 1\>

- *\<insert runtime diagram or textual description of the scenario\>*

- *\<insert description of the notable aspects of the interactions
  between the building block instances depicted in this diagram.\>*

## \<Runtime Scenario 2\>

## …​

## \<Runtime Scenario n\>

# Deployment View

## Infrastructure Level 1

***\<Overview Diagram\>***

Motivation  
*\<explanation in text form\>*

Quality and/or Performance Features  
*\<explanation in text form\>*

Mapping of Building Blocks to Infrastructure  
*\<description of the mapping\>*

## Infrastructure Level 2

### *\<Infrastructure Element 1\>*

*\<diagram + explanation\>*

### *\<Infrastructure Element 2\>*

*\<diagram + explanation\>*

…​

### *\<Infrastructure Element n\>*

*\<diagram + explanation\>*

# Cross-cutting Concepts

## *\<Concept 1\>*

*\<explanation\>*

## *\<Concept 2\>*

*\<explanation\>*

…​

## *\<Concept n\>*

*\<explanation\>*

# Architecture Decisions

# Quality Requirements

## Quality Requirements Overview

## Quality Scenarios

# Risks and Technical Debts

# Glossary

| Term         | Definition         |
|--------------|--------------------|
| *\<Term-1\>* | *\<definition-1\>* |
| *\<Term-2\>* | *\<definition-2\>* |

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

| Baustein (Name im Diagramm) | Typ / Technologie | Verantwortung & Beschreibung |
| :--- | :--- | :--- |
| **User** | Externer Akteur | Endnutzer, der über einen Webbrowser auf das Wetterarchiv zugreift, nach Städten  sucht sowie Videos und Wetter-Plots für bestimmte Tage/Stunden einsieht. |
| **Webcams** | Externes System | Kameras in Städten, die alle 5 Minuten Bilder und Wetter-Metadaten (Temperatur, Luftfeuchtigkeit, Luftdruck, Zeitstempel) via REST-API senden. |
| **Frontend** | Web-Applikation (HTML, JS, CSS auf AWS) | Stellt die Benutzeroberfläche bereit: Startseite mit Suche und Autocomplete-Auswahl sowie Detailansicht mit Video-Player, Wetterdaten-Plot, Date-Picker und Stunden-Slider. |
| **ApiService** | AWS Lambda (inkl. API Gateway) | Zentrale REST-Schnittstelle: Authentifiziert Webcams (API-Key), nimmt Bilder und Metadaten entgegen, prüft vor DB-Zugriffen den Redis-Cache und liefert Topics, Metadaten sowie Video-Links an das Frontend. |
| **PictureService** | AWS Lambda (Event-gesteuert) | Verarbeitet neu hochgeladene Rohbilder asynchron, komprimiert/skaliert sie auf eine kleinere Dateigröße und speichert das Ergebnis im komprimierten Bucket. |
| **VideoService** | AWS Lambda (Zeitgesteuert / EventBridge) | Läuft periodisch nach Zeitplan, liest noch nicht verarbeitete Bilder/Metadaten aus, rendert daraus ein browsertaugliches Video pro Zeitraum/Topic und legt es ab. |
| **UncompressedS3** | AWS S3 Bucket | Objektspeicher für die ursprünglichen, hochauflösenden Rohbilder, die von den Webcams über den `ApiService` hochgeladen werden. |
| **CompressedS3** | AWS S3 Bucket | Objektspeicher für die vom `PictureService` komprimierten Bilder, die anschließend als Grundlage für das Video-Rendering dienen. |
| **VideoS3** | AWS S3 Bucket | Objektspeicher für die fertigen, gerenderten Zeitraffer-Videos, auf die der `ApiService` für die Auslieferung an das Frontend zugreift. |
| **MetadataDB** | AWS RDS (PostgreSQL) | Relationale Datenbank zur Speicherung aller Metadaten (Wetterwerte, Zeitstempel, Topics/Städte, Speicherpfade der Bilder/Videos sowie Verarbeitungsstatus). |
| **Cache** | Redis Cloud (Redis) | In-Memory-Cache zur Zwischenspeicherung häufig abgefragter Ergebnisse (Topics und Zeitfenster), um Zugriffe auf die `MetadataDB` zu reduzieren und Antwortzeiten zu beschleunigen. |

Motivation  
_\<text explanation\>_

Contained Building Blocks  
_\<Description of contained building block (black boxes)\>_

Important Interfaces  
_\<Description of important interfaces\>_

### \<Name black box 1\>

_\<Purpose/Responsibility\>_

_\<Interface(s)\>_

_\<(Optional) Quality/Performance Characteristics\>_

_\<(Optional) Directory/File Location\>_

_\<(Optional) Fulfilled Requirements\>_

_\<(optional) Open Issues/Problems/Risks\>_

### \<Name black box 2\>

_\<black box template\>_

### \<Name black box n\>

_\<black box template\>_

### \<Name interface 1\>

…​

### \<Name interface m\>

## Level 2

### White Box _\<building block 1\>_

_\<white box template\>_

### White Box _\<building block 2\>_

_\<white box template\>_

…​

### White Box _\<building block m\>_

_\<white box template\>_

## Level 3

### White Box \<\_building block x.1\_\>

_\<white box template\>_

### White Box \<\_building block x.2\_\>

_\<white box template\>_

### White Box \<\_building block y.1\_\>

_\<white box template\>_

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

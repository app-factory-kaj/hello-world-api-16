# Hello World API — Design

## Overview

The system is a single stateless Ballerina service, `hello-api`, exposed directly to the internet. It offers one endpoint that returns a fixed "Hello, World" greeting, with no authentication, no input, and no persisted data — its sole purpose is to let an API Consumer verify that the deployment and request/response pipeline works end to end.

## Context (C1)

```mermaid
graph TD
  consumer["API Consumer<br/>(developer / script / service)"]
  system["Hello World API<br/>(hello-api)"]

  consumer -->|"GET /greeting"| system
```

## Domain model (ER)

The service is stateless and persists nothing — there is no domain model. No entities, no database, no state across requests.

## Key flows

```mermaid
sequenceDiagram
  actor Consumer as API Consumer
  participant API as hello-api

  Consumer->>API: GET /greeting
  API-->>Consumer: 200 OK { "message": "Hello, World!" }
```
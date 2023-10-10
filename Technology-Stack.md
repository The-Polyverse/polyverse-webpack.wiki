## State Management

State Management is completely Isomorphic in every deployment mode.

### Refine

Manages UI State and is derived from Application State and user interaction.

### React Router

Manages Application State and is derived from Domain State and user interaction facilitated through UI State Mutation.

### Redux Toolkit

Manages Domain State and is derived from Persistent State and user interaction facilitated through Application State Mutation.

### PouchDB + CouchDB

Manages Persistent State and is derived from user interaction facilitated through Domain State Mutation



|                 |UI    |Application |Domain       |Persistence       |
|-----------------|------|------------|-------------|------------------|
|Client and Server|Refine|React Router|Redux Toolkit|PouchDB or CouchDB|

## Deployment Mode

### Multi Page Application

Both Client and Server are provided by the Server with the Browser being a Dumb Terminal. Does not consume an API.

### Single Page Application

The Client is provided by the Browser and consumes an API provided by the Server

### Progressive Web Application

The Client is provided by the Browser and consumes an API provided by the Browser and kept in sync with the Server

### Application Programming Interface

An API is provided for consumption over HTTP

### Native Client

The Client is installed natively on the device and does not consume an API

### Proxy Native Client

The Client is installed natively on the device and consumes an API

### Proxy Server

The Server consumes another API Server

|      |MPA   |SPA    |PWA            |API   |Native         |
|------|------|-------|---------------|------|---------------|
|Client|Server|Browser|Browser        |-     |API and Browser|
|Server|-     |API    |API and Browser|API   |Proxy          |

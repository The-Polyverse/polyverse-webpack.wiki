## Frontend and Backend Deployment Mode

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

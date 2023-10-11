## Isomorphic State Management

State Management is completely Isomorphic in every deployment mode by carefully synchronising Persistent State between PouchDB and CouchDB instances and configuring Redux to manage strategic State Snapshot caching, Domain Entity caching and Event persistence through PouchDB. Redux then presents its Store as the Source of Truth of Domain State as well as Slices, Selectors and Queries for the application to derive its state from. Application State is managed by React Router through the abstraction of Routes which supply loaders and actions to query for and mutate Domain State and are the sole point of interaction between Redux and the Application layer. The Application State obtained from the loader and the invocation of Application State mutation using actions are forwarded to Refine, which then makes it available to React which then assembles the information into Semantic Markup.

### [HTML, CSS](https://developer.mozilla.org/en-US/)

### [React](https://react.dev/)

Manages UX State and is derived from UI State and user interaction. It supplies a bridge between the obtained UI State and composing it into Semantic Markup and User Interaction.

### [Refine](https://refine.dev/docs/)

Manages UI State and is derived from Application State and user interaction facilitated through UX State Mutation. It supplies a bridge between the obtained Application State and feeding it to a React composed View.

### [React Router](https://reactrouter.com/en/main)

Manages Application State and is derived from Domain State and user interaction facilitated through UI State Mutation. It supplies a bridge between the obtained Domain State and feeding it to Application Routes.

### [Redux Toolkit](https://redux-toolkit.js.org/)

Manages Domain State and is derived from Persistent State and user interaction facilitated through Application State Mutation. It supplies a bridge between the obtained Persistent State and feeding it to the Store.

### [JSON Schema](https://json-schema.org/)

### [PouchDB](https://pouchdb.com/) + [CouchDB](https://docs.couchdb.org/en/stable/index.html)

Manages Persistent State and is derived from user interaction facilitated through Domain State Mutation. It supplies the bridge of obtaining Domain State and Persisting it as well as the interface to conditionally sync & replicate data across http.

### [RESTful Objects](https://restfulobjects.gitlab.io/restfulobjects-spec/spec/1.0/about.html)
### [JSON:API](https://jsonapi.org/)
### [Express](https://expressjs.com/)

|State            |Presentation |UX   |UI    |Application |Domain                   |Persistence        |REST           |HTTP    |TCP    |
|-----------------|-------------|-----|------|------------|-------------------------|-------------------|---------------|--------|-------|
|Management       |HTML, CSS, JS|React|Refine|React Router|Redux Toolkit, JSONSchema|PouchDB and CouchDB|RESTful Objects|JSON:API|Express|

## View

### [React Grid Layout](https://github.com/react-grid-layout/react-grid-layout)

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

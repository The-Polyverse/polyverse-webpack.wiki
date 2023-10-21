# **Architectural Overview**

## **Application Query**
```mermaid
sequenceDiagram
    participant Client
    participant ReactRouter as React Router
    participant ResourceAPI as Resource API
    participant Redux

    Client->>ReactRouter: loader
    ReactRouter->>ReactRouter: loader
    ReactRouter->>ResourceAPI: Retrieve resource
    ResourceAPI->>Redux: Query store
    Redux-->>ResourceAPI: Return data
    ResourceAPI-->>ReactRouter: Return RESTful Objects representation
    ReactRouter-->>Client: Return JSON:API or RESTful Objects representation
```

## **Application Mutation**
```mermaid
sequenceDiagram
    participant Client
    participant ReactRouter as React Router
    participant ResourceAPI as Resource API
    participant Redux

    Client->>ReactRouter: action
    ReactRouter->>ReactRouter: loader
    ReactRouter->>ResourceAPI: Retrieve resource
    ResourceAPI->>Redux: Query store
    Redux-->>ResourceAPI: Return data
    ResourceAPI-->>ReactRouter: Return RESTful Objects representation
    ReactRouter->>ResourceAPI: Execute action
    ResourceAPI->>Redux: Dispatch action
    Redux-->>ResourceAPI: Return result data
    ResourceAPI-->>ReactRouter: Return RESTful Objects representation
    ReactRouter-->>Client: Return JSON:API or RESTful Objects representation
```

**1. Core Components**:
- **React Frontend**: Drives the user interface, rendering components based on resource representations.
- **JSON:API Backend**: Standardises data communication and representation between instances across HTTP.
- **RESTful Objects Backend**: Standardises data communication and representation between instances across HTTP.
- **Refine `Frontend & Backend API`s**: Application crosscutting concerns such as authentication, authorisation, auditing, notifications, subscriptions, and data-sourcing.
- **React Router `Backend API`s**: Routing features that facilitate data management with routes, implemented as a RESTful Objects client.
- **RESTful Objects**: A layer that exposes object models as a RESTful API, including both data (properties & collections) and behaviors
- **Resource**: A central utility for interacting with RESTful Object resources as a client. (Needs Development! -- DOES NOT EXIT)
- **Redux**: Manages centralised application state, and handles data fetching and caching with a focus on asynchronous operations.
- **PouchDB**: Local storage database ensuring offline capabilities, data persistence, and synchronisation with remote databases.

**2. Seamless Local and Remote Data Handling Using Redux**:
- **Local Access via RTK Query**: RTK Query initiates CRUD operations on a PouchDB instance to manage and access the data efficiently. Once fetched, the data is funnelled into the `EntityAdapter`, which handles local caching. This process transforms the remotely fetched data into locally cached data, making it readily accessible to Selectors in subsequent queries.

```mermaid
sequenceDiagram
    participant User
    participant RTKQuery as RTK Query
    participant PouchDB
    participant EntityAdapter

    User->>RTKQuery: Initiate CRUD operation
    RTKQuery->>PouchDB: Execute operation
    PouchDB-->>RTKQuery: Return data/result
    RTKQuery->>EntityAdapter: Funnel data for caching
    EntityAdapter-->>RTKQuery: Confirm cache update
    RTKQuery-->>User: Provide data/response
```

- **Remote Fetch via RTK Query**: RTK Query initiates RESTful requests using JSON:API on remote sources. These sources could include servers implementing RESTful Objects, JSON:API endpoints, or other application instances. Once fetched, the data is funnelled into the `EntityAdapter`, which handles local caching. This process transforms the remotely fetched data into locally cached data, making it readily accessible to Selectors in subsequent queries.

```mermaid
sequenceDiagram
    participant User
    participant RTKQuery as RTK Query
    participant RemoteSource as Remote Source (RESTful Objects/JSON:API/etc.)
    participant EntityAdapter

    User->>RTKQuery: Initiate data fetch
    RTKQuery->>RemoteSource: Execute RESTful request
    RemoteSource-->>RTKQuery: Return data/result
    RTKQuery->>EntityAdapter: Funnel data for caching
    EntityAdapter-->>RTKQuery: Confirm cache update
    RTKQuery-->>User: Provide data/response
```

**3. RESTful Objects Integration**:
- **Object Behaviour and Representation**: Beyond just data, RESTful Objects encapsulate behaviours, allowing actions, properties, and services to be exposed as RESTful resources.
- **Dynamic UI Construction**: The UI can dynamically adjust based on the RESTful Objects representation, generating forms, links, or interactive elements corresponding to the object's properties and actions.

**4. Resource API with React Router and Redux Integration**:
- **Loader Utilisation**: Leverages the React Router `loader` API to manage data prerequisites. The loader processes a fetch request, creates a query object based on the route, and retrieves the resource with the Resource API which uses a Redux Selector behind the scenes and converts it into a RESTful Objects representation. Then, it either returns or throws a fetch response if there was an error.
- **Resource Traversal**: With the provided query object, the Representation API navigates resources, determining what data to fetch, its representation, and if subsequent resources are needed.
- **Recursive Fetching**: For retrieving subsequent resources, a fetch request is constructed, and the loader is invoked with it again. The representation is then extracted from the returned Response object.
- **Action Utilisation**: A React Router `action` processes a fetch request and loads the corresponding representation of its invocation through the `loader` and passes that to the Resource API for execution. Resource API will then dispatch an action to Redux.

**5. Inter-Instance Communication**:
- **Uniform Data Exchange**: Using JSON:API encoding, instances communicate data seamlessly, irrespective of source.
- **Peer-to-Peer Architecture**: Instances can request and share resources, thus acting as both clients and servers in the network, epitomising a decentralised approach.

**6. Proxy-Like Behaviour**:
- Instances can function as intermediaries, sourcing data for others and then caching it for expedited future access.

**7. Main Features**:
- **Resilience & Decentralisation**: The network remains operative even if some nodes are down.
- **Scalability**: The architecture supports the easy addition of nodes or data sources.
- **Uniform Processing**: Thanks to JSON:API, data processing remains consistent regardless of origin.
- **Offline-First Strategy**: PouchDB ensures standalone offline operation of each instance, with the capability to sync or share data when connectivity is restored.

**8. Architecture Layers**:

---

**Presentation & UI Layer**:
- Driven by **React** with JSX components.
- **Atomic Design principles** ensure component modularity and composability.
- Layouts dynamically configured through a tool similar to **react-grid-layout**, reminiscent of Drupal's page manager UI experience.

**CSS & Styling**:
- Managed through **TailwindCSS** and aligns with the atomic design components.
- Grid layout tool provides data to shape responsive design within Tailwind.

**3. Interaction & Logic Layer**:
- **React Router (v6)** manages routing.
- A **universal loader** and **action** mechanism handles data fetching and dispatch at every route.
- Loader possesses recursive capabilities for data that necessitates further fetching.

**Domain, State Management & Business Logic**:
- **Redux** with **Redux Toolkit** steers state management.
- **DDD principles** guide state and action modeling. Entities, aggregates, value objects, and domain events are clearly represented.
- Entity states managed using **EntityAdapter**.
  
**Data Representation & Fetching**:
- **RESTful Objects** define and drive the domain's representation and consumption within React components.
- Data transition involves a 1:1 mapping to **JSON:API** during transfer, with packaging of related data.

**Data Sync & Persistence**:
- **Redux Toolkit Query (RTKQ)** handles synchronization, with `baseQuery` offering dynamic access to both local and remote data sources.
- **PouchDB** is the localized data truth, capable of sync with CouchDB.

**Security & Authorization**:
- Orchestrated by tools or frameworks, with an emphasis on **Refine**.

**Server-side Logic**:
- A bridge exists between **Express** and React Router, enabling server-side rendering and seamless use of the universal loader and action functionalities.

**Domain-Driven Rules & Actions**:
- **json-schema-rules-engine** is the heart and public API of the domain. It encapsulates the essential atomic functionalities required for the system's operation.
- The domain outlines the public API, guiding interactions through the rules engine.
- The rules engine is responsible for the execution of associated actions, based on pre-defined or custom rules.

**Development & Deployment**:
- A lean, largely static codebase is prioritized.
- The architecture is grounded in functional programming, emphasizing stateless functions.
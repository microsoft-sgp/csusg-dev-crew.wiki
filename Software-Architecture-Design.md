
<br />

## Concepts
* Composite root - wires up the dependency injection container at startup
* [Transaction Script](https://martinfowler.com/eaaCatalog/transactionScript.html) - Organizes business logic by procedures where each procedure handles a single request from the presentation layer
* [Domain Model](https://martinfowler.com/eaaCatalog/domainModel.html) - classes and structs interconnected to model the business domain and incorporates both behavior and data.

<br />

## Which architecture should I pick?

<br />
### Summary 

| Scenario                              | Architecture   |
|---------------------------------------|----------------|
| Small/simple app                      | Layered        |
| Enterprise system with complex logic  | Onion          |
| Fast MVP/prototype                    | Layered        |
| Long-term scalable platform           | Onion          |
| Mostly CRUD operations                | Layered        |


<br />

### Small-Medium Projects

<br />

Characteristics
* simple business logic that does not grow complex. 
* You want fast development
* simple app, API, POC or MVP
* You are building:
  * CRUD apps
  * Internal enterprise systems
  * Admin portals
 

#### Layered Architecture

Frontend
 * WebUI, Desktop App, Mobile App, CLI, Foundry Agent Service, more...

Backend
API


<br />

### Medium-Large Projects

<br />

Characteristics


Software Architecture

<br />

### Medium-Large Projects

Characteristics

Software Architecture

<br />

## Logging

API layer logs:

request received
correlation ID / trace ID
authenticated user / tenant
response status
unhandled exception

Application layer logs:

use case started
important decisions or branches
use case completed
business failure that matters operationally

Domain layer logs:

generally no logging
maybe only in rare cases if your domain services are acting like transaction scripts and you really need observability
even then, keep it minimal

Infrastructure layer logs:

external calls failed
DB retries / timeouts
queue publish failures
HTTP client failures
adapter-specific technical details
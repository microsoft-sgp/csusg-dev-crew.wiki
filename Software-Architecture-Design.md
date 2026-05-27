
<br />

## Proposed patterns
* Composite root - wires up the dependency injection container at startup
* [Transaction Script](https://java-design-patterns.com/patterns/transaction-script/#programmatic-example-of-transaction-script-pattern-in-java) - Organizes business logic by procedures where each procedure handles a single request from the presentation layer
* [Domain Model](https://martinfowler.com/eaaCatalog/domainModel.html) - classes and structs interconnected to model the business domain and incorporates both behavior and data.
* [Table Data Gateway](http://thierryroussel.free.fr/java/books/martinfowler/www.martinfowler.com/isa/tableDataGateway.html) - An object that acts as a gateway to a database table. One instance handles all the rows in the table.
* [Row Data Gateway](http://thierryroussel.free.fr/java/books/martinfowler/www.martinfowler.com/isa/rowDataGateway.html) - An object that acts as a gateway to a single record in a data source. There is one instance per row.
* [Repository Pattern](https://learn.microsoft.com/en-us/aspnet/mvc/overview/older-versions/getting-started-with-ef-5-using-mvc-4/implementing-the-repository-and-unit-of-work-patterns-in-an-asp-net-mvc-application#creating-the-student-repository-class) - creates an abstraction layer between an application's business logic and its data storage. It provides a standardized, collection-like interface to query, add, and remove data, hiding the low-level database implementation details from the rest of the application.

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

### Layered Architecture for Small-Medium Projects

<br />

Characteristics
* simple business logic that does not grow complex. 
* You want fast development
* simple app, API, POC or MVP
* You are building:
>   * CRUD apps
>   * Internal enterprise systems
>   * Admin portals
 

#### Layered Architecture

Frontend

Presentation Layer - WebUI, Desktop App, Mobile App, CLI, Foundry Agent Service, more...

Backend
 * Application (API) Layer
 * Business Logic (Domain) Layer
   * Transaction Script pattern
 * Data Access Layer
   * Table Data Gateway
   * Row Data Gateway
   * Repository pattern


<br />

### Onion Architecture for Medium-Large Projects

<br />

Characteristics
* Complex business logic
* Need for long-term maintainability
* Multiple external dependencies (DB, APIs, queues)
* Requirement for easy testing
* Need to keep business rules independent from frameworks/technology
* You are building:
> * Enterprise systems
> * Banking/payment systems
> * Large AI or logistics platforms
> * Systems expected to evolve for years


<img width="3178" height="1214" alt="image" src="https://github.com/user-attachments/assets/f23ff9dd-1e48-472d-a462-414c2c4e2806" />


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
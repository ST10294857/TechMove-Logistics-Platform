# TechMove | Contract and service request management

**Abdul Rahman Metwali Ahmed · Application Development · 2026**

Can a client open a service request after a contract expires? TechMove uses the contract status to make that decision. Only active contracts qualify. The workflow tests also cover missing contracts, invalid statuses and contracts on hold.

## Architecture

The ASP.NET Core MVC website calls a C# Web API. Entity Framework Core connects the API to SQL Server. Docker Compose defines separate web, API and database services.

| API area | Endpoints | Responsibilities |
| --- | ---: | --- |
| Client accounts | 8 | Registration, login, client contracts, agreements and messages |
| Contracts | 7 | Create, retrieve, update and delete contracts, change status and update agreements |
| Service requests | 4 | List, retrieve, create and update the status of requests |

## A test I would demonstrate

I added PUT and DELETE operations for contracts. For the create-and-read workflow, I wrote an xUnit integration test that checks what a client can retrieve after a successful write.

1. Send a POST request to `/api/contracts` with a unique client name and Gold service level.
2. Expect HTTP 201, a positive contract ID and the original client and service level.
3. Request `/api/contracts/{id}` using that ID.
4. Expect HTTP 200 and check the ID, client name and service level again.

This catches a response that looks successful but returns the wrong client or service level.

## Test coverage

- **22 unit tests** cover contract eligibility (5), USD-to-ZAR conversion (5) and PDF filename validation (12).
- **9 API integration tests** cover contract retrieval, creation and status changes, service requests and an invalid login.

These counts refer to test definitions. Integration tests require a running API and a test database.

## Project access

This portfolio summary describes a private academic project. It excludes the classroom source code, configuration and credentials.

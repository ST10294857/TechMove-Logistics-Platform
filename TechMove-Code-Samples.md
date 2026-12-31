# TechMove | Two checks behind the contracts API

**Abdul Rahman Metwali Ahmed** · C# · ASP.NET Core · xUnit

A contract can exist without entitling a client to support. These excerpts from my academic project show how I checked eligibility and verified that the API returned the right contract after saving it.

## 1. Can this client open a service request?

Only an active contract qualifies. The service checks the stored status, so a missing contract or an unexpected value also blocks the request.

```csharp
public bool CanCreateServiceRequest(Contract? contract)
{
    if (contract == null)
    {
        return false;
    }

    if (contract.Status == ContractStatus.Active)
    {
        return true;
    }

    return false;
}
```

### An edge case worth testing

C# allows an integer to be cast to an enum even when the value has no defined name. I used 999 to check that an unknown status cannot grant access.

```csharp
[Fact]
public void CanCreateServiceRequest_ShouldReturnFalse_WhenContractStatusIsInvalid()
{
    var service = new ContractWorkflowService();

    var contract = new Contract
    {
        ContractId = 4,
        Status = (ContractStatus)999
    };

    bool result = service.CanCreateServiceRequest(contract);

    Assert.False(result);
}
```

The five eligibility tests cover active, expired, on-hold, missing and unknown contracts. A draft contract would be a useful sixth case.

## 2. Did the API save the right contract?

A successful POST could still return the wrong client. I give each test client a unique name, then use the new contract ID to retrieve the record and check the values again.

```mermaid
sequenceDiagram
    participant T as xUnit test
    participant A as TechMove API
    T->>A: POST /api/contracts
    A-->>T: 201 Created with contract ID
    T->>T: Check ID, client name and service level
    T->>A: GET /api/contracts/{id}
    A-->>T: 200 OK with saved contract
    T->>T: Compare all three values
```

```csharp
[Fact]
public async Task CreateContract_ShouldReturnCreated_ThenCreatedContractCanBeRead()
{
    var uniqueClientName = "IntegrationClient_" + Guid.NewGuid().ToString("N");

    var createRequest = new
    {
        clientName = uniqueClientName,
        startDate = DateTime.Today,
        endDate = DateTime.Today.AddYears(1),
        status = 1,
        serviceLevel = "Gold",
        signedAgreementFileName = (string?)null,
        signedAgreementFilePath = (string?)null
    };

    var createResponse = await _httpClient.PostAsJsonAsync("api/contracts", createRequest);

    Assert.Equal(HttpStatusCode.Created, createResponse.StatusCode);

    var createdContract = await createResponse.Content.ReadFromJsonAsync<ContractResponse>();

    Assert.NotNull(createdContract);
    Assert.True(createdContract!.ContractId > 0);
    Assert.Equal(uniqueClientName, createdContract.Client!.Name);
    Assert.Equal("Gold", createdContract.ServiceLevel);

    var readResponse = await _httpClient.GetAsync($"api/contracts/{createdContract.ContractId}");

    Assert.Equal(HttpStatusCode.OK, readResponse.StatusCode);

    var readContract = await readResponse.Content.ReadFromJsonAsync<ContractResponse>();

    Assert.NotNull(readContract);
    Assert.Equal(createdContract.ContractId, readContract!.ContractId);
    Assert.Equal(uniqueClientName, readContract.Client!.Name);
    Assert.Equal("Gold", readContract.ServiceLevel);
}
```

**Scope** — These are selected methods from the private project. Running the integration test requires the original test fixture, response models, a running API and a test database. The diagram shows the expected request sequence.

[Back to the project overview](README.md)

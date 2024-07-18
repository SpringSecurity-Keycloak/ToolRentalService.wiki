<h1 align="center"> Get All Available Tools </h1>

<table>
  <tbody>
    <tr>
      <th>Table of Contents</th>
    </tr>
    <tr>
      <td> 
        <ul>
          <li><a href="https://github.com/SpringSecurity-Keycloak/ToolRentalService/wiki/RentalTooService-%E2%80%90-Get-All-Available-tools#overview">Overview</a></li>
          <li><a href="https://github.com/SpringSecurity-Keycloak/ToolRentalService/wiki/RentalTooService-%E2%80%90-Get-All-Available-tools#sample-requestresponse">Sample Request/Response</a></li>
          <li><a href="https://github.com/SpringSecurity-Keycloak/ToolRentalService/wiki/RentalTooService-%E2%80%90-Get-All-Available-tools#sequence-diagram">Sequence Diagram</a></li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

## Overview
The Get All Available tools operation fetches all tools available for rent in the system. Currently:
- The valid tools available for rent is loaded in the database during service startup
- Later revisions would have a CRUD API to add/remove tools at runtime

## Sample Request/Response

<details>
<summary>Request to fetch all tools available for rent </summary>

<p>The below curl command can be used to fetch all available tools</p>

`curl --location 'http://localhost:3000/api/v1/tool' \
--header 'Accept: application/json'`

</details>
<details>
<summary>Fetch All Available tools Response</Summary>

<p> The service should respond back with the below json: </p>

```json
[
    {
        "code": "CHNS",
        "type": "Chainsaw",
        "brand": "Stihl"
    },
    {
        "code": "LADW",
        "type": "Ladder",
        "brand": "Werner"
    },
    {
        "code": "JAKD",
        "type": "Jackhammer",
        "brand": "DeWalt"
    },
    {
        "code": "JAKR",
        "type": "Jackhammer",
        "brand": "Ridgid"
    }
]
```

</details>

## Sequence diagram
```mermaid
sequenceDiagram
    AbstractController->>+RentalAgreementService: Fetch all available tools
    RentalAgreementService->>+ToolRepository: Fetch all available tools
    ToolRepository-->>-RentalAgreementService: List of all available tools
    RentalAgreementService-->>-AbstractController: List of all available tools
```

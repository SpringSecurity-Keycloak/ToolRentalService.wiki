<h1 align="center"> Get Pricing Details for tool </h1>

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
<summary>Request to fetch pricing details for a tool </summary>

<p>The below curl command can be used to fetch all available tools</p>

`curl --location --globoff '{{baseUrl}}/api/v1/tool/:CHNS/rentalprice' \
--header 'Accept: application/json'`

</details>
<details>
<summary>Response to fetch pricing details for a tool </summary>

```json
{
  "code": "CHNS",
  "daily_charge": "2.99",
  "holiday_charge": "true",
  "weekend_charge": "false"
}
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

<h1 align="center"> Get Pricing Details for tool </h1>

<table>
  <tbody>
    <tr>
      <th>Table of Contents</th>
    </tr>
    <tr>
      <td> 
        <ul>
          <li><a href="https://github.com/SpringSecurity-Keycloak/ToolRentalService/wiki/RentalTooService-%E2%80%90-Fetch-Pricing-Details-for-A-Tool#overview">Overview</a></li>
          <li><a href="https://github.com/SpringSecurity-Keycloak/ToolRentalService/wiki/RentalTooService-%E2%80%90-Fetch-Pricing-Details-for-A-Tool#sample-requestresponse">Sample Request/Response</a></li>
          <li><a href="https://github.com/SpringSecurity-Keycloak/ToolRentalService/wiki/RentalTooService-%E2%80%90-Fetch-Pricing-Details-for-A-Tool#sequence-diagram">Sequence Diagram</a></li>
          <li><a href="https://github.com/SpringSecurity-Keycloak/ToolRentalService/wiki/RentalTooService-%E2%80%90-Fetch-Pricing-Details-for-A-Tool#exception">Exception</a></li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

## Overview
The Get Pricing Details for tool operation fetches the pricing details for a particular tool, including:
- The daily rental price 
- Details on whether the rent is charged on weekdays, weekends and holidays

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
    AbstractController->>+RentalAgreementService: Fetch pricing details for tool code
    RentalAgreementService->>+ToolPriceRepository: Fetch pricing details for tool code
      
    ToolPriceRepository-->>-RentalAgreementService: pricing details
    alt invalid tool code
        RentalAgreementService->>ToolPriceRepository: Fetch pricing details for tool code
        ToolPriceRepository->>RentalAgreementService: Tool code not found
        RentalAgreementService ->> RentalAgreementService: Throw ValidationException
      end
    RentalAgreementService-->>-AbstractController: pricing details
```

## Exception
The operation throws a ValidationException if called with an invalid tool code
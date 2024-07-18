<h1 align="center"> Get All Available Tool </h1>

<table>
  <tbody>
    <tr>
      <th>Table of Contents</th>
    </tr>
    <tr>
      <td> 
        <ul>
          <li><a href="https://github.com/SpringSecurity-Keycloak/ToolRentalService/wiki#overview">Overview</a></li>
          <li><a href="https://github.com/SpringSecurity-Keycloak/ToolRentalService/wiki#high-level-design-and-solution">Design</a></li>
             <ul>
               <li><a href="https://github.com/SpringSecurity-Keycloak/ToolRentalService/wiki#class-diagram">Class Diagram</a></li>
               <li><a href="https://github.com/SpringSecurity-Keycloak/ToolRentalService/wiki#sequence-diagram--fetch-all-tools-available-for-rental">Sequence Diagram: Fetch all tools available for rent</a></li>
               <li><a href="https://github.com/SpringSecurity-Keycloak/ToolRentalService/wiki#sequence-diagram--fetch-pricing-details-for-each-tool">Sequence Diagram: Fetch pricing details for requested tool</a></li>
               <li><a href="https://github.com/SpringSecurity-Keycloak/ToolRentalService/wiki#sequence-diagram--checkout-a-tool-for-rental">Sequence Diagram: Checkout requested tool for rental</a></li>
             </ul>
          <li><a href="https://github.com/SpringSecurity-Keycloak/ToolRentalService/wiki#openapi-specification">OpenApi Specification</a>
             <ul>
                <li><a href="https://github.com/SpringSecurity-Keycloak/ToolRentalService/wiki#sample-openapi-specification">OpenAPI Specification</a></li>
                <li><a href="https://github.com/SpringSecurity-Keycloak/ToolRentalService/wiki#sample-requestresponse-to-fetch-all-available-tools">Request/Response for retrieving all tools available for rent</a></li>
                <li><a href="https://github.com/SpringSecurity-Keycloak/ToolRentalService/wiki#sample-requestresponse-to-fetch-pricing-details-for-a-tool-1">Request/Response for retrieving pricing details for a tool</a></li>
                <li><a href="https://github.com/SpringSecurity-Keycloak/ToolRentalService/wiki#sample-requestresponse-to-checkout-and-create-a-rental-agreement">Request/Response for creating a rental agreement</a></li>
             </ul>
          </li>
          <li><a href="https://github.com/SpringSecurity-Keycloak/ToolRentalService/wiki#error-handling">Error Handling</a></li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

## Overview
The Get All Available tools operation fetches all tools available for rent in the system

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

# ToolRentalService

| Table of Contents| 
| ----------- |
| - [Overview](https://github.com/SpringSecurity-Keycloak/ToolRentalService/wiki#overview)      |
| - (High Level Design)(https://github.com/SpringSecurity-Keycloak/ToolRentalService/wiki#high-level-design-and-solution)|

| Table of Contents |
---------------------
|- [Overview](https://github.com/SpringSecurity-Keycloak/ToolRentalService/wiki#overview)|
|- [Indent](#indent)|
|- [Center](#center)|
|- [Color](#color)|

## Overview
The Tool Rental Service is simple tool rental application.
* The application is a point-of-sale tool for a store, like Home Depot, that rents big tools.
* Customers rent a tool for a specified number of days.
* When a customer checks out a tool, a Rental Agreement is produced.
* The store charges a daily rental fee, whose amount is different for each tool type.
* Some tools are free of charge on weekends or holidays.
* Clerks may give customers a discount that is applied to the total daily charges to reduce the final
charge.

## High Level Design and Solution
### Class Diagram
The Class Diagram includes some classes auto-generated from the OpenApi specification for this service
* The OpenAPI specification for the Tool Rental Service is available here.
* Please use a API first approach to implement this service. Use an OpenAPI tool to generate the API related classes
* Create an RentalAgreementService service that implements the API functionality
* Create JPA repository classes to interface with the database
  * ToolRepository to fetch available tools from the database
  * ToolPriceRepository to fetch pricing details about a tool
  * RentalRequestRepository to persist each rental request in the database
  * RentalAgreementRepository to persist rental agreements in the database

![image](https://github.com/user-attachments/assets/0eb41cde-dd15-4774-a58c-5d7c6ec77238)








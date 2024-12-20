# Kheiron

Kheiron is a collaborative process for onboarding new OHDSI community members. 

## Kheiron 2025

Our 2025 Kheiron cohort is focused on Strategus implementation, testing, and development. 

## Overview

The following diagram depicts the logical architecture for the role WebAPI plays in the OHDSI tools ecosystem:

[[/images/WebAPI-Configuration.png|OHDSI WebAPI Logical Architecture Diagram]]

--------------

Starting from the top of the diagram:

#### Database Configuration

- Your environment should contain one or more databases with patient level data converted to the CDM v5. If you do not have this available, you won't be able to fully utilize WebAPI.

- The WebAPI database is established to hold JDBC connection information regarding for each CDM you would like to use via WebAPI. It also stores the design assets that are developed through [Atlas](https://github.com/OHDSI/Atlas).

**Note:** WebAPI's database can only be installed using PostgreSQL. WebAPI dropped support for SQL Server/Oracle with the 2.8 release ([2.8 release notes](https://github.com/OHDSI/WebAPI/releases/tag/v2.8.0)). The CDM database may exist on different database infrastructure (i.e. RedShift, SQL Server PDW, Google BigQuery, Impala, etc)

#### WebAPI Java Setup

- The WebAPI Java application is configured to connect to the WebAPI database to obtain information regarding the CDMs in the environment.

#### Client Connections to WebAPI

Client web applications (such as ATLAS) are configured to use WebAPI to design observational study assets.

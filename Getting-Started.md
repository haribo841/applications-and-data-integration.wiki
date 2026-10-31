# Getting started

[Home](Home) | [Getting started](Getting-Started) | [Project map](Project-Map) | [Sources and reuse](Sources-and-Reuse)

## Prerequisites

Visual Studio 2022 on Windows. The database-job utility uses .NET 9 for Windows; the email and Tree CRUD examples retain .NET Framework 4.8 requirements.

## First useful path

1. Open applications-and-data-integration.sln and choose one utility.
2. Read its dependencies in docs/PROJECTS.md before building or configuring it.
3. Evaluate only against an authorized disposable/test database or ERP environment; there is no environment-independent application start command.

[Read the complete source README](https://github.com/haribo841/applications-and-data-integration/blob/5e5df9e1541df464613c11de5711b85043fca190/README.md) before changing versions, configuration or input data.

## Before running anything

Database Overwrite Program can invoke a configured SQL Server Agent job. The email extension needs private ERP libraries. Never run either against production simply to test the README, and never publish connection strings or customer records.

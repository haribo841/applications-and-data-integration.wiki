# Project map and checks

[Home](Home) | [Getting started](Getting-Started) | [Project map](Project-Map) | [Sources and reuse](Sources-and-Reuse)

## Source layout

The following entries were present in the inspected source snapshot. Build caches, generated output and personal/private archive names are not advertised as product components.

| Location | Entry type |
| --- | --- |
| [.gitattributes](https://github.com/haribo841/applications-and-data-integration/blob/5e5df9e1541df464613c11de5711b85043fca190/.gitattributes) | Versioned file |
| [.gitignore](https://github.com/haribo841/applications-and-data-integration/blob/5e5df9e1541df464613c11de5711b85043fca190/.gitignore) | Versioned file |
| [Database Overwrite Program](https://github.com/haribo841/applications-and-data-integration/tree/5e5df9e1541df464613c11de5711b85043fca190/Database%20Overwrite%20Program) | Directory |
| [Program For Sending Documents By Email](https://github.com/haribo841/applications-and-data-integration/tree/5e5df9e1541df464613c11de5711b85043fca190/Program%20For%20Sending%20Documents%20By%20Email) | Directory |
| [README.md](https://github.com/haribo841/applications-and-data-integration/blob/5e5df9e1541df464613c11de5711b85043fca190/README.md) | Versioned file |
| [Tree CRUD](https://github.com/haribo841/applications-and-data-integration/tree/5e5df9e1541df464613c11de5711b85043fca190/Tree%20CRUD) | Directory |
| [applications-and-data-integration.sln](https://github.com/haribo841/applications-and-data-integration/blob/5e5df9e1541df464613c11de5711b85043fca190/applications-and-data-integration.sln) | Versioned file |
| [docs](https://github.com/haribo841/applications-and-data-integration/tree/5e5df9e1541df464613c11de5711b85043fca190/docs) | Directory |

## Checks and evidence

Review connection settings, schemas and effects before any integration run. Compilation alone does not verify SQL Agent configuration, private ERP libraries or email delivery.

This wiki publication verifies documentation structure and references. It does not rerun the entire application or claim that old source, installer packages, external datasets, model weights or credentials were validated.

## Boundaries

Database Overwrite Program can invoke a configured SQL Server Agent job. The email extension needs private ERP libraries. Never run either against production simply to test the README, and never publish connection strings or customer records.

# Task Categorisation

An application concept for organizing and planning tasks using four quadrants of importance and urgency:

| | Urgent | Not urgent |
| --- | --- | --- |
| **Important** | Do | Schedule |
| **Not important** | Delegate | Eliminate or defer |

The project is intended to support task planning across web, mobile app, and desktop clients, backed by a Web API and Azure infrastructure defined with Bicep.

## Project structure

- [frontend/web](frontend/web/README.md) - Blazor WebAssembly client
- [frontend/app](frontend/app/README.md) - MAUI Hybrid Android and Windows client
- [frontend/shared](frontend/shared/) - shared Razor components
- [frontend/desktop](frontend/desktop/README.md) - desktop client details
- [api](api/README.md) - Azure Functions CRUD API with Swagger, secured by Microsoft Entra ID
- [infrastructure](infrastructure/README.md) - Azure infrastructure using Bicep
- [database](database/README.md) - Azure SQL schema and migrations

The frontends sign users in with Microsoft Entra ID and show their tasks from the API; the API identifies the user from the access token. Task editing in the UI is not implemented yet.

## Repositories

This repository only links the projects as Git submodules, each with its own repository (	ask_categorisation_<folder>). Clone with git clone --recurse-submodules <url>, or run git submodule update --init --recursive in an existing clone. Commit and push inside a submodule first, then commit the updated submodule pointer here.

# Loan Management System

A web-based loan management application built with ASP.NET Core 5 and Entity Framework Core.

## Overview

This project provides a foundation for managing loan-related records through a browser-based application. The repository includes areas for controllers, data access, helpers, Razor views and static web assets.

## Technology stack

- ASP.NET Core 5
- C#
- Entity Framework Core 5
- Microsoft SQL Server
- LINQ
- Razor Views
- Bootstrap and jQuery

## Screenshots

The repository includes screenshots of the application, including the login, administrator, loan, customer and reporting screens.

## Prerequisites

- Visual Studio 2022 or compatible .NET 5 tooling
- .NET 5 SDK
- SQL Server
- SQL Server Management Studio (optional)

> **Note:** .NET 5 is out of support. Treat this as a legacy/demo project and consider upgrading it to a supported .NET release before production use.

## Run locally

1. Clone the repository:
   ```bash
   git clone https://github.com/SAISUDHEERREDDY/Loan-Management-System.git
   ```
2. Open `LoanManagementSystem.csproj` or the solution in Visual Studio.
3. Configure your SQL Server connection string in the local application settings. Do not commit passwords or production credentials.
4. Restore NuGet packages.
5. Apply the Entity Framework Core migrations if the project contains the required migrations:
   ```powershell
   Update-Database
   ```
6. Build and run the application from Visual Studio.

Database configuration and migration availability may need to be checked against your local environment.

## Repository structure

- `Controllers/` – MVC controllers
- `Data/` – data access and persistence
- `Helpers/` – application helper classes
- `Views/` – Razor views
- `wwwroot/` – static assets

## Maintainer

**Sudheer Reddy**  
[GitHub](https://github.com/SAISUDHEERREDDY) · [LinkedIn](https://www.linkedin.com/in/sai-sudheer-reddy-1153b4151/)

---

This repository is shared as a portfolio/demo project. Review configuration and update dependencies before using it in a production environment.

# UserManagementAPI (ASP.NET Core Web API)

This project is part of a Coursera assignment for the course **Back-End Development with .NET**. It demonstrates building a simple REST API using ASP.NET Core (C#) with the help of GitHub Copilot.

## Project Overview
This API allows basic user management operations such as creating, reading, updating, and deleting users. It is built to understand core backend concepts like routing, middleware, dependency injection, and API testing.

## Technologies Used
- C#
- ASP.NET Core Web API
- .NET 6/7+
- GitHub Copilot
- HTTP file testing (test-api.http)

## Features
- CRUD operations for users
- RESTful API endpoints
- Request handling using controllers
- Middleware for logging and error handling
- Environment-based configuration

## Project Files
- Program.cs → Application setup and middleware pipeline  
- appsettings.json → Configuration settings  
- Controllers → API endpoints logic  
- test-api.http → API testing file  
- UserManagementAPI.csproj → Project file  

## How to Run
```bash
dotnet restore
dotnet run
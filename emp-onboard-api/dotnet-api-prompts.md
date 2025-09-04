# Prompts for Generating .NET Core Web API from MuleSoft emp-onboard-api

## 1. Generate the Employee Onboarding API Controller

Generate a C# ASP.NET Core Web API controller named EmployeeOnboardController. The controller should expose endpoints for the following operations:
- AddEmployee (POST /api/employee)
- UpdateEmployee (PUT /api/employee/{id})
- DeleteEmployee (DELETE /api/employee/{id})
- FetchEmployee (GET /api/employee/{id})

Each endpoint should call a corresponding method in an injected IEmployeeOnboardProvider service using constructor dependency injection. The controller should return appropriate HTTP status codes and handle exceptions gracefully.

---

## 2. Generate the Employee Onboard Provider Interface and Implementation

Create an interface IEmployeeOnboardProvider with the following methods:
- Task<EmployeeDto> AddEmployeeAsync(EmployeeDto employee);
- Task<EmployeeDto> UpdateEmployeeAsync(int id, EmployeeDto employee);
- Task<bool> DeleteEmployeeAsync(int id);
- Task<EmployeeDto> FetchEmployeeAsync(int id);

Then, implement this interface in a class EmployeeOnboardProvider. The implementation should contain the business logic for each operation (for now, you can use in-memory storage or mock logic).

---

## 3. Generate the Employee DTO

Create a C# class EmployeeDto with properties that match the employee data structure used in the MuleSoft RAML and flows (e.g., Id, Name, Email, Department, etc.).

---

## 4. Register the Provider in Dependency Injection

Show how to register the IEmployeeOnboardProvider and its implementation EmployeeOnboardProvider in the ASP.NET Core DI container in Startup.cs or Program.cs.

---

## 5. Error Handling

Implement error handling in the controller so that any exceptions thrown by the provider are caught and an appropriate HTTP error response is returned.

---

These prompts will help you scaffold a .NET Core Web API that mirrors the endpoints and business logic of your MuleSoft emp-onboard-api project, using best practices like dependency injection and separation of concerns.

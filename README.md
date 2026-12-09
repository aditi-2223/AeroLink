# AeroLink

## Overview

AeroLink is a C#/.NET-based web application designed to support and streamline airline baggage handling operations. The system provides a centralised platform where airline employees can access flight information, manage baggage manifests, verify baggage details and report operational issues.

In traditional baggage handling workflows, employees may need to rely on multiple sources of information and manual processes to verify baggage details and monitor loading progress. This can make it difficult to keep track of baggage, identify errors and communicate issues efficiently.

AeroLink aims to address these challenges by bringing essential baggage management tasks together in one application. It helps employees access relevant flight and baggage information, perform verification checks and maintain more organised records of baggage handling activities.

The application also incorporates employee authentication and role-based access, ensuring that system functionality is available according to an employee's assigned responsibilities.

## Key Features

### 1. Employee Authentication
- Allows employees to securely log in and log out of the application.
- Uses employee credentials verified through the HR system.
- Ensures that only authorised employees can access the system.

### 2. Flight and Manifest Management
- Provides employees with access to available flight information.
- Displays baggage manifests associated with individual flights.
- Helps baggage handlers identify which bags need to be processed for each flight.

### 3. Baggage Verification and Tracking
- Allows employees to verify baggage tags against the relevant flight manifest.
- Supports the updating of baggage loading statuses.
- Helps maintain accurate baggage records and reduces the likelihood of handling errors.

### 4. Special Handling Instructions
- Displays additional handling requirements for baggage that needs special attention.
- Allows employees to acknowledge special handling instructions.
- Helps ensure that specific baggage requirements are recognised during the loading process.

### 5. Exception Reporting
- Allows employees to report baggage-related problems and discrepancies.
- Supports the tracking of unresolved exceptions.
- Helps supervisors identify issues that may require further investigation or action.

### 6. Role-Based Access Control
- Provides access to application features based on employee responsibilities.
- Supports different employee roles, including baggage handlers and supervisors.
- Helps ensure that users can only access functionality relevant to their assigned roles.

## How the System Works

A typical workflow within AeroLink involves the following steps:

1. **Employee Login:** An employee accesses the application and signs in using their employee credentials.
2. **Access Flight Information:** Once authenticated, the employee can view relevant flight details and associated baggage manifests.
3. **Verify Baggage:** Baggage handlers check baggage tags against the flight manifest to confirm that the baggage belongs to the correct flight.
4. **Update Loading Status:** Employees update baggage statuses as the handling and loading process progresses.
5. **Acknowledge Special Instructions:** Any additional handling requirements are displayed for employees to review and acknowledge.
6. **Report Exceptions:** If an issue or discrepancy is identified, employees can report it through the application for further attention.

This workflow provides a more structured approach to baggage handling and helps employees keep track of important operational information.

## Technologies Used

| Technology | Purpose |
|---|---|
| C# | Main programming language |
| ASP.NET Core (.NET 8) | Web application framework |
| SQLite | Database management |
| Entity Framework Core | Database interaction and data management |
| xUnit | Automated testing |
| ClosedXML | Excel file processing |

## Project Structure

```text
AeroLink/
├── AeroLink.Web/       # Main web application
├── AeroLink.Tests/     # Automated test project
├── AeroLink.sln        # Solution file
├── global.json         # .NET SDK configuration
└── Acceptance_Criteria.md
```

## Getting Started

### Prerequisites

Before running the application, ensure you have the following installed:

- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- [Git](https://git-scm.com/)

### Installation and Setup

1. Clone the repository:

   ```bash
   git clone https://github.com/aditi-2223/AeroLink.git
   ```

2. Navigate to the project directory:

   ```bash
   cd AeroLink
   ```

3. Restore the required dependencies:

   ```bash
   dotnet restore
   ```

4. Run the web application:

   ```bash
   dotnet run --project AeroLink.Web
   ```

5. Open the local URL displayed in the terminal to access AeroLink.

## Running Tests

AeroLink includes a separate test project using xUnit. To run the automated tests, execute:

```bash
dotnet test
```

This runs the available tests across the solution and helps verify that the application's functionality works as expected.

## Project Objectives

AeroLink was developed as part of a university software development project. Its main objective is to demonstrate how a centralised web application can support everyday airline baggage handling operations.

The project brings together concepts such as web application development, database integration, employee authentication, access control and automated testing. By combining these features, AeroLink aims to make baggage handling workflows more organised, improve information accessibility and support more efficient management of baggage-related issues.

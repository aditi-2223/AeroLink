# AeroLink

## Overview

AeroLink is a C#/.NET-based web application developed to streamline airline baggage handling operations. The system provides a centralised platform for airline employees to manage flight baggage manifests, verify baggage information, monitor loading progress and report baggage-related issues.

The project aims to improve the accuracy and efficiency of baggage handling by reducing manual processes and providing employees with access to the information they need through a single system. It also integrates employee authentication and role-based access to ensure that only authorised staff can access relevant features.

## Key Features

- **Employee Authentication:** Allows employees to log in and log out using their employee credentials, with authentication integrated with the HR system.
- **Flight Manifest Management:** Provides access to flight details and their associated baggage manifests.
- **Baggage Verification:** Allows baggage handlers to verify baggage tags against flight manifests and update baggage loading statuses.
- **Special Handling Instructions:** Displays handling requirements for special baggage and allows employees to acknowledge these instructions.
- **Exception Reporting:** Enables employees to report baggage-related issues and track unresolved exceptions.
- **Role-Based Access Control:** Provides appropriate access to system functionality based on employee roles, such as baggage handlers and supervisors.

## Technologies Used

- **Language:** C#
- **Framework:** ASP.NET Core (.NET 8)
- **Database:** SQLite
- **ORM:** Entity Framework Core
- **Testing:** xUnit
- **Excel Processing:** ClosedXML

## Project Structure

```text
AeroLink/
├── AeroLink.Web/       # Main web application
├── AeroLink.Tests/     # Automated tests
├── AeroLink.sln        # Solution file
├── global.json         # .NET SDK configuration
└── Acceptance_Criteria.md
```

## Getting Started

### Prerequisites

- .NET 8 SDK
- Git

### Installation and Setup

1. Clone the repository:

   ```bash
   git clone https://github.com/aditi-2223/AeroLink.git
   ```

2. Navigate to the project directory:

   ```bash
   cd AeroLink
   ```

3. Restore the project dependencies:

   ```bash
   dotnet restore
   ```

4. Run the web application:

   ```bash
   dotnet run --project AeroLink.Web
   ```

5. Open the local URL displayed in the terminal to access the application.

## Running Tests

To execute the automated tests, run:

```bash
dotnet test
```

## Project Purpose

AeroLink was developed as part of a university software development project. It demonstrates the application of web development, database management, authentication and software testing concepts to a practical airline operations scenario. The main focus is to make baggage handling more organised, accurate and manageable through a centralised digital system.

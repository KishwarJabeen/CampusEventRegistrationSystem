# Campus Event Registration System Asp .Net Core Mvc Project  

## Project Overview

The Campus Event Registration System is a web-based application developed using ASP.NET Core MVC, Entity Framework Core, and SQL Server. The system allows students to explore available campus events, register for events, and manage their registrations.

The project demonstrates practical implementation of MVC architecture, database integration, Object-Oriented Programming (OOP), server-side validation, CRUD operations, and file handling.

## Key Features

### Event Management

- View all available campus events.
- View detailed event information.
- Create new events.
- Edit existing events.
- Delete events with registration dependency handling.
- Manage event dates, venues, and available seats.

### Student Registration Management

- Register for available campus events.
- View all submitted registrations.
- View individual registration details.
- Edit existing registrations.
- Cancel registrations with confirmation.
- Select events dynamically from the database.
- Display success and error messages.

### Form Validation

- Required field validation.
- Student name validation with a minimum of three characters.
- Email address format validation.
- Participant limit validation between 1 and 5.
- Individual and group participation options.
- Field-level validation messages.
- Validation summary.
- Preservation of entered values when validation fails.

### Database Integration

- Entity Framework Core Code First approach.
- SQL Server database integration.
- DbContext and DbSet configuration.
- Dependency Injection.
- Database migrations.
- Persistent data storage.
- Primary and foreign key relationships.
- One-to-many relationship between Events and Registrations.
- Asynchronous database operations.
- LINQ-based data retrieval and filtering.

### Object-Oriented Programming (OOP)

The application applies OOP principles to maintain a modular, reusable, and maintainable code structure.

- Encapsulation
- Abstraction
- Polymorphism
- Interface-based programming
- Separation of concerns

The registration export functionality uses a common interface with multiple implementations:

- IRegistrationExporter
- CsvRegistrationExporter
- JsonRegistrationExporter
- XmlRegistrationExporter

### File Handling and Data Export

Users can export actual registration records from the SQL Server database in the following formats:

| Format | File Name | Implementation |
|---|---|---|
| CSV | Registrations.csv | StreamWriter |
| JSON | Registrations.json | System.Text.Json |
| XML | Registrations.xml | XmlSerializer |

The system supports browser-based file downloads, appropriate content types, and exception handling during file generation.

## Technologies Used

- ASP.NET Core MVC
- C#
- Entity Framework Core
- Microsoft SQL Server
- LINQ
- Razor Views
- HTML5
- CSS3
- JavaScript
- MVC Tag Helpers
- Data Annotations
- Git and GitHub

## Database Structure

### Event Entity

- EventId (Primary Key)
- EventName
- Description
- EventDate
- Venue
- AvailableSeats

### Registration Entity

- RegistrationId (Primary Key)
- StudentName
- Email
- ContactNumber
- RegistrationDate
- NumberOfParticipants
- ParticipationType
- Comments
- EventId (Foreign Key)

**Relationship:** One Event can have multiple Registrations, while each Registration belongs to one Event.

## Project Development Phases

### Phase 1 — ASP.NET Core MVC

- MVC architecture implementation.
- Strongly typed Models and Views.
- Registration forms using Tag Helpers.
- Model binding and routing.
- Data Annotations and server-side validation.
- Temporary in-memory data storage.

### Phase 2 — Entity Framework Core and SQL Server

- Replacement of in-memory storage with SQL Server.
- Entity and DbContext configuration.
- Database creation using EF Core migrations.
- Event and registration CRUD operations.
- Dynamic event dropdown.
- Entity relationship management.

### Phase 3 — OOP and File Handling

- Interface-based registration exporters.
- CSV, JSON, and XML file generation.
- Exporting actual database records.
- Exception handling.
- Improved application modularity and maintainability.

## Getting Started

1. Clone the GitHub repository.
2. Open the project in Visual Studio.
3. Configure the SQL Server connection string in appsettings.json.
4. Restore the required NuGet packages.
5. Apply Entity Framework Core migrations using the Update-Database command.
6. Build and run the application.

## Learning Outcomes

This project demonstrates hands-on experience with full-stack ASP.NET Core MVC development, relational database management, Entity Framework Core, OOP principles, form validation, file serialization, and structured application development.

## Conclusion

The Campus Event Registration System provides a centralized platform for managing campus events and student registrations while demonstrating modern .NET development practices, persistent database storage, and flexible data export capabilities.

**Project Type:** Academic / Learning Project

**Framework:** ASP.NET Core MVC

**Database:** Microsoft SQL Server

## Database Relationship (ER Diagram)

```mermaid
erDiagram
    EVENT ||--o{ REGISTRATION : has

    EVENT {
        int EventId PK
        string EventName
        string Description
        datetime EventDate
        string Venue
        int AvailableSeats
    }

    REGISTRATION {
        int RegistrationId PK
        string StudentName
        string Email
        string ContactNumber
        datetime RegistrationDate
        int NumberOfParticipants
        string ParticipationType
        string Comments
        int EventId FK
    }
```

**Relationship:** One-to-Many (1:N)

One Event can have multiple Registrations, but each
Registration belongs to only one Event.

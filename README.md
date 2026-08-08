# Help Desk Management System

A modern **Help Desk Management System** developed using **ASP.NET Core MVC**, **ASP.NET Core Web API**, **Entity Framework Core**, and **Microsoft SQL Server**. This application provides a centralized platform for managing support tickets, enabling users to create, assign, update, prioritize, and resolve issues efficiently through a responsive web interface backed by a RESTful API.

---

## 📖 Overview

The Help Desk Management System simplifies the support lifecycle by providing an integrated solution for ticket management. The application follows a clean layered architecture where the MVC application communicates with the RESTful Web API using **HttpClient**, while the API manages business logic, database operations, and data validation using **Entity Framework Core**.

---

## ✨ Features

- 🎫 Create Support Tickets
- 📋 View All Tickets
- ✏️ Update Existing Tickets
- 🗑️ Delete Tickets
- 🔍 View Ticket Details
- 📊 Filter Tickets by Status
- ⚡ Filter Tickets by Priority
- 📌 Ticket Assignment
- 🚦 Ticket Status Tracking
- 🔥 Priority Management
- 📂 Category Management
- 🌐 RESTful API
- 📖 Swagger API Documentation
- 🗄️ SQL Server Integration
- 💉 Dependency Injection
- 📦 Repository Pattern
- 📱 Responsive Bootstrap Interface

---

## 🛠 Technology Stack

### Backend

- ASP.NET Core 8 Web API
- C#
- Entity Framework Core 8
- SQL Server
- Repository Pattern
- Dependency Injection

### Frontend

- ASP.NET Core MVC
- Razor Views
- Bootstrap 5
- HttpClient

### Database

- Microsoft SQL Server
- Entity Framework Core Code First

### Development Tools

- Visual Studio 2022
- SQL Server Management Studio (SSMS)
- Swagger / OpenAPI
- Git
- GitHub

---

## 🏗 Architecture

```
                +-------------------------+
                |   ASP.NET Core MVC      |
                | Presentation Layer      |
                +-----------+-------------+
                            |
                        HttpClient
                            |
                            ▼
                +-------------------------+
                | ASP.NET Core Web API    |
                | Business Logic Layer    |
                +-----------+-------------+
                            |
                  Repository Pattern
                            |
                            ▼
                +-------------------------+
                | Entity Framework Core   |
                +-----------+-------------+
                            |
                            ▼
                +-------------------------+
                | Microsoft SQL Server    |
                +-------------------------+
```

---

## 📂 Project Structure

```
HelpDeskManagement
│
├── HelpDesk.Api
│   ├── Controllers
│   ├── Data
│   ├── DTOs
│   ├── Models
│   ├── Repositories
│   ├── Program.cs
│   └── appsettings.json
│
├── HelpDesk.Mvc
│   ├── Controllers
│   ├── Models
│   ├── Services
│   ├── Views
│   ├── wwwroot
│   ├── Program.cs
│   └── appsettings.json
│
├── HelpDesk.Tests
│
├── HelpDeskManagement.sln
│
└── README.md
```

---

## 📌 Ticket Workflow

```
Open
   │
   ▼
In Progress
   │
   ▼
Resolved
   │
   ▼
Closed
```

---

## 🚀 API Endpoints

| Method | Endpoint | Description |
|---------|----------|-------------|
| GET | `/api/Ticket` | Get all tickets |
| GET | `/api/Ticket/{id}` | Get ticket by ID |
| POST | `/api/Ticket` | Create a new ticket |
| PUT | `/api/Ticket/{id}` | Update an existing ticket |
| DELETE | `/api/Ticket/{id}` | Delete a ticket |
| GET | `/api/Ticket/Status/{status}` | Get tickets by status |

---

## 🗄 Database

### Ticket Entity

| Field | Description |
|-------|-------------|
| Id | Ticket ID |
| Title | Ticket title |
| Description | Issue description |
| Category | Ticket category |
| Priority | Low, Medium, High, Critical |
| Status | Open, In Progress, Resolved, Closed |
| CreatedBy | User who raised the ticket |
| AssignedTo | Assigned support staff |
| CreatedAt | Ticket creation date |
| UpdatedAt | Last updated date |

---

## ⚙ Prerequisites

- .NET 8 SDK
- Visual Studio 2022
- SQL Server 2022 / SQL Server Express
- Git

---

## 🔧 Installation

### Clone Repository

```bash
git clone https://github.com/your-username/HelpDesk-Management.git
```

### Navigate to Project

```bash
cd HelpDesk-Management
```

### Restore Packages

```bash
dotnet restore
```

### Configure Database

Update **appsettings.json**

```json
"ConnectionStrings": {
  "HelpDeskConnection": "Server=YOUR_SERVER_NAME;Database=HelpDeskDB;Trusted_Connection=True;TrustServerCertificate=True;"
}
```

### Apply Entity Framework Migration

```bash
dotnet ef database update
```

### Run Web API

```bash
dotnet run --project HelpDesk.Api
```

### Run MVC Application

```bash
dotnet run --project HelpDesk.Mvc
```

---

## 📖 Swagger Documentation

Once the API is running, open:

```
https://localhost:<PORT>/swagger
```

to explore and test the available API endpoints.

---

## 📈 Future Enhancements

- JWT Authentication
- Role-Based Authorization
- Email Notifications
- File Attachments
- Ticket Comments
- Search Functionality
- Pagination
- Dashboard Analytics
- Real-Time Notifications
- Docker Support
- Azure Deployment
- CI/CD Pipeline

---

## 🎯 Learning Outcomes

- ASP.NET Core MVC
- ASP.NET Core Web API
- Entity Framework Core
- SQL Server Integration
- CRUD Operations
- Repository Pattern
- Dependency Injection
- RESTful API Development
- Razor Views
- Bootstrap UI
- Swagger/OpenAPI
- Clean Layered Architecture
- Software Testing

---

## 🤝 Contributing

Contributions are welcome! Feel free to fork this repository, create a new branch, and submit a pull request with your improvements.

---

## 📄 License

This project is developed for educational and learning purposes.

---

## 👨‍💻 Author

**Abhiudaya Pratap Singh**  
**Registration Number:** **IN26010694**  
**Program:** B.Tech in Computer Science & Engineering (AI &ML)  
**University:** VIT Bhopal University  

- **GitHub:** https://github.com/Abhi2005-abhi
- **LinkedIn:** www.linkedin.com/in/abhiudayapratapsingh

---

⭐ If you found this project useful, consider giving it a **Star ⭐** on GitHub!

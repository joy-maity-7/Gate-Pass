# 🚪 Gate Pass Management System

A web-based Gate Pass Management System designed to streamline visitor entry management and employee Local OD (Official Duty) requests through a centralized digital platform.

![Project](https://img.shields.io/badge/Project-Gate%20Pass%20Management-blue)
![.NET](https://img.shields.io/badge/.NET-Core-purple)
![Database](https://img.shields.io/badge/Database-SQL%20Server-red)
![Status](https://img.shields.io/badge/Status-Developed-brightgreen)

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Features](#-features)
- [Technology Stack](#️-technology-stack)
- [System Modules](#-system-modules)
- [Workflow](#-workflow)
- [Installation](#-installation)
- [Usage](#-usage)
- [Screenshots](#-screenshots)
- [Project Structure](#-project-structure)
- [Future Enhancements](#-future-enhancements)
- [Acknowledgments](#-acknowledgments)
- [Contact](#-contact)

---

## 🌟 Overview

The **Gate Pass Management System** is a web-based application developed to simplify and digitize the process of managing visitor entries and employee movement within an organization.

The system replaces traditional manual record-keeping with a centralized platform that allows authorized personnel to manage visitor information, process Local OD requests, monitor entry and exit activities, and generate reports.

It aims to improve operational efficiency, maintain accurate records, and enhance organizational security.

### Why This System?

- ✅ **Digital Record Management** – Maintain visitor and employee movement records electronically.
- ✅ **Visitor Management** – Record visitor details, purpose of visit, and entry/exit information.
- ✅ **Local OD Management** – Allow employees to submit official duty requests.
- ✅ **Real-Time Monitoring** – Track visitor and employee movement status.
- ✅ **Excel Export** – Generate downloadable reports for record-keeping.
- ✅ **Centralized Platform** – Manage gate pass operations through one application.
- ✅ **User-Friendly Interface** – Simple navigation and responsive design.

---

## ✨ Features

### 1. Visitor Entry Management

- Record visitor information, including name and mobile number.
- Capture company and purpose of visit.
- Maintain visitor entry and exit times.
- Record vehicle-related information.
- Maintain organized visitor records.

### 2. Local OD (Official Duty) Management

- Allow employees to apply for Local OD passes.
- Enter visit location and purpose.
- Specify departure and expected return times.
- Maintain Local OD application records.
- Track employee movement information.

### 3. Data Export & Reporting

- Export visitor records to Excel.
- Export Local OD records for reporting.
- Maintain organized records for administrative use.
- Simplify data analysis and documentation.

### 4. Real-Time Monitoring

- Monitor visitor entry and exit information.
- Track employee movement records.
- Access updated information through the application.
- Improve visibility of organizational entry and exit activities.

### 5. User-Friendly Interface

- Clean and intuitive interface.
- Easy navigation between modules.
- Responsive Bootstrap-based design.
- Simplified data-entry experience.

---

## 🛠️ Technology Stack

### Backend
- ASP.NET Core MVC
- C#
- Entity Framework Core

### Frontend
- HTML5
- CSS3
- JavaScript
- Bootstrap

### Database
- Microsoft SQL Server

### Libraries & Tools
- EPPlus – Excel export functionality
- Visual Studio
- Entity Framework Core

---

## 👥 System Modules

### 🚶 Visitor Management

Handles visitor registration and movement tracking.

**Functionalities:**
- Register visitor details.
- Record company and visit purpose.
- Maintain entry and exit information.
- Record vehicle details.
- View visitor records.

### 🏢 Local OD Management

Manages employee official duty requests outside the organization.

**Functionalities:**
- Submit Local OD applications.
- Enter destination and purpose.
- Specify departure and return times.
- Maintain employee movement records.
- Track Local OD information.

### 📊 Reporting & Export

Provides data export functionality for administrative purposes.

**Functionalities:**
- Export visitor information to Excel.
- Export Local OD records.
- Generate reports for further analysis.

---

## 🔄 Workflow

### Visitor Entry Workflow

1. Navigate to the Visitor Entry section.
2. Enter visitor details, including name, mobile number, and company.
3. Specify the purpose of the visit.
4. Record entry and vehicle information.
5. Maintain the visitor's exit information.
6. Access the recorded information through the system.

### Local OD Workflow

1. Navigate to the Local OD section.
2. Enter the employee's visit location.
3. Specify the official purpose of the visit.
4. Provide departure and expected return times.
5. Submit the Local OD information.
6. Track employee movement records.

### Data Export Workflow

1. Open the relevant management section.
2. Access the available records.
3. Select the Excel export functionality.
4. Download the generated report.

---

## 📸 Screenshots

### 🏠 Application Dashboard

![Application Dashboard](https://github.com/user-attachments/assets/bc93cabf-88f5-4a8a-852a-b9eacaa20d94)

### 🚶 Visitor Entry Management

![Visitor Entry](https://github.com/user-attachments/assets/df93a96a-36ed-4f9d-a6f6-fe44644191c0)

![Visitor Management](https://github.com/user-attachments/assets/dcb02b8b-1a67-40aa-9281-3560628cda90)

![Visitor Records](https://github.com/user-attachments/assets/0926dce8-9893-426d-9453-8017bc05271d)

### 🏢 Local OD Management

![Local OD Management](https://github.com/user-attachments/assets/a68fde0d-4816-4e28-9c76-f55da27c08b4)

![Local OD Application](https://github.com/user-attachments/assets/7688c5dc-5a76-4e07-87d3-a887707bc8d9)

![Local OD Records](https://github.com/user-attachments/assets/2942917a-de9c-403a-a8ab-df761de7a30e)

---

## 🚀 Installation

Follow these steps to run the project locally.

### Prerequisites

Make sure you have installed:

- .NET Core SDK 5.0 or higher
- Microsoft SQL Server 2017 or higher
- Visual Studio 2019 or higher (or Visual Studio Code)
- Basic knowledge of C#, ASP.NET Core, and SQL

### Step 1: Clone the Repository

```bash
git clone https://github.com/sabitabrata-maity9/Gate-Pass.git
```

Navigate to the project directory:

```bash
cd Gate-Pass
```

### Step 2: Configure the Database

1. Open Microsoft SQL Server.
2. Create a new database.
3. Open `appsettings.json`.
4. Update the database connection string with your SQL Server credentials.

### Step 3: Restore Dependencies

Open the solution in Visual Studio and restore the required NuGet packages.

Alternatively, run:

```bash
dotnet restore
```

### Step 4: Apply Database Migrations

If migrations are configured in the project, run:

```bash
dotnet ef database update
```

### Step 5: Run the Application

Execute:

```bash
dotnet run
```

Alternatively, run the project directly through Visual Studio.

---

## 💻 Usage

### Visitor Entry

1. Navigate to the Visitor Entry module.
2. Enter visitor details.
3. Provide the purpose of the visit.
4. Record entry and exit information.
5. Save and manage visitor records.

### Local OD Management

1. Open the Local OD module.
2. Enter the destination and purpose.
3. Specify departure and return times.
4. Submit the information.
5. Access the recorded OD details.

### Exporting Data

1. Navigate to the Visitor Entry or Local OD section.
2. Access the available records.
3. Use the Export to Excel functionality.
4. Download the generated Excel file.

---

## 📁 Project Structure

```text
Gate-Pass/
│
├── .github/
├── Controllers/
├── Data/
├── Migrations/
├── Models/
├── Project Report/
├── Properties/
├── Screenshots/
├── Views/
├── wwwroot/
│
├── Gate Pass management.csproj
├── Gate Pass management.sln
├── Program.cs
├── Startup.cs
├── appsettings.json
├── appsettings.Development.json
├── .gitignore
├── .gitattributes
└── README.md
```

---

## 🔮 Future Enhancements

Potential improvements for future versions include:

- [ ] QR code-based visitor verification.
- [ ] Role-based authentication and authorization.
- [ ] Automated notifications for visitor approvals.
- [ ] Advanced analytics and reporting dashboard.
- [ ] Digital approval workflow for Local OD requests.
- [ ] Mobile-friendly application improvements.
- [ ] Enhanced search and filtering.
- [ ] Integration with organizational identity systems.

---

## 🤝 Contributing

Contributions and suggestions are welcome.

To contribute:

1. Fork the repository.
2. Create a new feature branch.
3. Implement your changes.
4. Commit and push your changes.
5. Submit a pull request.

For major changes, open an issue first to discuss the proposed modifications.

---

## 🙏 Acknowledgments

Special thanks to:

- **Guide:** Mr. Kiran Chougule, Assistant General Manager – IT, Ashoka Buildcon Limited.
- **Project Developer:** Joy Maity.
- **Ashoka Buildcon Limited:** For guidance and project-related learning opportunities.
- **Open Source Community:** For the frameworks, libraries, and tools used in development.

---
## 🎥 Project Demo

**Live Demo:** [https://hostel.gamer.gd/](https://hostel.gamer.gd/)

----

## 📬 Contact

**Joy Maity**

- 🐙 **GitHub:** [Joy Maity](https://github.com/joy-maity-7)
- 📂 **Project Repository:** [Gate Pass Management System](https://github.com/joy-maity-7/Gate-Pass)

---

## 📄 License

This project is available under the repository's applicable licensing terms.

---

**🙏🏻 Thanks for Visiting!**

⭐ If you find this project interesting, consider giving the repository a star.

---

*Developed by Joy Maity.*

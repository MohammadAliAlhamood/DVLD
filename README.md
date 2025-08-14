# DVLD - Driving License Management System

![.NET Framework](https://img.shields.io/badge/.NET%20Framework-4.8-blue)
![C%23](https://img.shields.io/badge/C%23-7.3-blueviolet)
![Platform](https://img.shields.io/badge/Platform-Windows%20Forms-lightgrey)
![SQL%20Server](https://img.shields.io/badge/Database-SQL%20Server-cc2927)

---

## 🚗 Project Overview

**DVLD** (Driving License Management System) is a comprehensive, enterprise-grade solution for managing all aspects of driving license operations. Built with C# and .NET Framework 4.8, DVLD automates the processes of issuing, renewing, and replacing driving licenses, as well as managing applicants, tests, and payments. The system is designed for flexibility, security, and scalability, making it ideal for government agencies and organizations seeking robust digital transformation.

---

## 🌟 Key Features

- **Robust Architecture**: Clear separation of Data Access, Business Logic, and UI layers for maintainability and scalability.
- **High Security**: Secure storage of user credentials with support for encrypted 'Remember Me' functionality.
- **Advanced File Management**: Image uploads are stored with unique GUID-based filenames to prevent conflicts and ensure organization.
- **Comprehensive Workflow**: Supports all core operations including first-time license issuance, renewals, replacements, test management, and application tracking.
- **Extensible Design**: Easily add new features or integrate with other systems.
- **Interactive UI**: Modern Windows Forms interface with full data validation and user-friendly error messages.
- **Professional Error Handling**: All errors are handled gracefully with clear user notifications and logging.

---

## 🛠️ Requirements

- **Operating System**: Windows 10 or later
- **Development Environment**: Visual Studio 2019 or newer
- **Framework**: .NET Framework 4.8
- **Database**: Microsoft SQL Server (can be adapted to other RDBMS)
- **Admin Privileges**: Required to create folders and store images at `C:\DVLD-People-Images\`

---

## 🚀 Getting Started

1. **Clone the repository**git clone https://github.com/your-username/DVLD.git2. **Open the solution**
   - Launch the solution file in Visual Studio.
3. **Configure the database**
   - Update the connection string in the configuration file to match your SQL Server settings.
4. **Initialize the database**
   - Run the table creation scripts located in the `DatabaseScripts` folder on your SQL Server instance.
5. **Run the application**
   - Set the `DVLD` project as the Startup Project.
   - Press F5 or click the Start button.

---

## 🏗️ Project Structure

- **DVLD_DataAccess**: Data Access Layer
- **DVLD_Buisness**: Business Logic Layer
- **DVLD**: User Interface Layer (Windows Forms)

---

## 💡 Usage Examples

- **First-Time License Issuance**: The system ensures all required tests are passed before allowing license issuance.
- **License Renewal**: Validates current license status and issues a new license while preserving history.
- **Test Management**: Records test results and automatically links them to applicants.

---

## 🤝 Contributing

We welcome all contributions! Please open an Issue or Pull Request for any improvements or bug fixes.

---

## 📬 Contact

For inquiries or collaboration, please contact: [MohammadAlhamood20031010@gmail.com](mailto:MohammadAlhamood20031010@gmail.com)

---

> **DVLD** - The ultimate solution for efficient and professional driving license management.
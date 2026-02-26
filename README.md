# OOBS - Object Oriented Bank System

**OOBS** is a robust C++ CLI application simulating a comprehensive Bank Management System. It features a tiered architecture and provides tools for managing clients, admins, transactions, and currencies with full data persistence.

![Project Cover](./doc/imgs/ProjectCover.png)

## 🚀 Key Features

### 1. 🔐 Secure Authentication
- **Login Screen**: Secure entry point for administrators.
- **Permissions System**: Fine-grained access control for different admin levels (e.g., Transactions only, Clients only, or Full Access).

### 2. 👥 Client Management
- **List Clients**: View all registered bank clients.
- **Add Client**: Register new clients with account details.
- **Update Client**: Modify existing client information.
- **Delete Client**: Remove client records.
- **Find Client**: Search for clients by account number.

### 3. 💸 Transaction System
- **Deposit**: Add funds to a client's account.
- **Withdraw**: Deduct funds from a client's account.
- **Transfer**: Securely move money between two client accounts.
- **Transaction History**: Track all financial movements.

### 4. 🛠️ Admin Operations
- **System Administration**: Manage the team of administrators.
- **Permission Management**: Set specific access levels for each admin.
- **Login Logs**: Track who accessed the system and when.

### 5. 💱 Currency Management
- **Real-time Rates**: View and update currency exchange rates.
- **Currency Converter**: Convert values between different global currencies.
- **Currency List**: Comprehensive list of supported currencies.

### 6. 📜 Logging & Auditing
- **Admin Logs**: Detailed records of admin login/logout activities.
- **Transaction Logs**: Audit trail for all financial operations.

---

## 🛠️ Installation & Setup

### Prerequisites
- **OS**: Windows
- **Compiler**: `g++` (MinGW or similar)

### Step-by-Step Guide

1. **Clone the Repository**
   ```bash
   git clone https://github.com/sudhanshu/OOBS-Object_Oriented_Bank_System.git
   cd OOBS-Object_Oriented_Bank_System
   ```

2. **Prepare the Database**
   The application expects a `DataBase` folder in the root directory.
   ```bash
   mkdir DataBase
   copy src/DataBase/* DataBase/
   ```

3. **Compile the Project**
   ```bash
   g++ src/main.cpp -o main.exe
   ```

4. **Run the Application**
   ```bash
   .\main.exe
   ```

---

## 🖥️ Usage & Exploration

### Default Credentials
- **Username**: `admin`
- **Password**: `1234`

### How to Explore
1. **Login**: Use the credentials above to enter the Dashboard.
2. **Dashboard**: This is your central hub. Select any option by typing its corresponding number.
3. **Clients**: Go to `Client Operations` to add or view sample clients.
4. **Transactions**: Use the `Transactions` menu to test depositing or transferring money.
5. **Currencies**: Explore `Currency Operations` to see how exchange rates are managed.
6. **Logs**: Check the `logs` section to see your own login activity recorded in real-time.

---

## 🏗️ Project Architecture
The project follows a clean, layered architecture:
- **Presentation Layer**: CLI Screens and UI Helpers.
- **Business Layer**: Core logic and object models (Admin, Client, Person).
- **Data Access Layer**: File handling and data persistence (CSV/Text-based).
- **Infrastructure**: Core utilities for input validation and formatting.

---
*Developed with ❤️ by Sudhanshu*

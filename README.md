# Banking Management System

This is a simple Banking Management System implemented in C using **file handling**, **socket programming**, **file locking** (`flock`), and **concurrency** (`pthread`). The system uses a client-server architecture to allow multiple users to perform various banking operations concurrently.

> **Note:** This project is based on the `Banking_Management_System_CSE-513-A_Project` codebase and was set up and studied as part of my systems-programming practice. Runtime data files (`*.txt`) and compiled binaries are intentionally not committed: create empty `Customer/customers.txt`, `Employee/employees.txt`, `Manager/managers.txt` and an `Admin/admin.txt` (format: `username password id`) before running.

The system supports four distinct user roles: **Admin**, **Manager**, **Employee**, and **Customer**, each with specific functionalities and permissions.

---

## 🚀 Features

The system includes the following roles:

### 🧑‍💼 Admin

- **Login:** Admin can log in using predefined credentials.
- **View All Customers:** Admin can view a list of all customers in the system along with their details.
- **Add New Customer:** Admin can add a new customer by providing a name, password, and initial balance.
- **Remove Customer:** Admin can remove a customer from the system by entering their ID.
- **Manage User Roles:** Add or remove Employees and Managers from the system.
- **Modify User Details:** Update credentials for Customers, Employees, and Managers.

### 👔 Manager

- **Login:** Manager can log in using predefined credentials.
- **Activate Customer Account:** Manager can activate a deactivated customer account.
- **Deactivate Customer Account:** Manager can deactivate an active customer account.
- **Assign Loan Applications:** Manager can assign customer loan applications to specific employees for processing.
- **Review Customer Feedback:** Manager can view all customer feedback and reset the feedback file after review.

### 👷 Employee

- **Login:** Employees can log in using their credentials to view assigned tasks.
- **Handle Loan Applications:** Employees can view loan applications assigned to them, process them (approve/reject), and update the customer's balance if approved.
- **Customer Handling:** Employees can view customer details, add new customers, remove customers, and view transaction histories.

### 👤 Customer

- **Login:** Customers can log in using their credentials to perform various banking operations.
- **View Account Balance:** Customers can view their current account balance.
- **Deposit Money:** Customers can deposit money into their accounts.
- **Withdraw Money:** Customers can withdraw money from their accounts.
- **Transfer Funds:** Customers can transfer money to other customers.
- **Apply for a Loan:** Customers can apply for loans by providing details such as loan amount, purpose, monthly income, and contact information.
- **Change Password:** Customers can change their account password.
- **Provide Feedback:** Customers can submit feedback about their banking experience.
- **View Transaction History:** Customers can view their past transactions.

---

## 📂 System Structure

```bash
banking-management-system/
├── Admin/        (admin.c, admin.h)
├── Customer/     (customer.c, customer.h)
├── Employee/     (employee.c, employee.h)
├── Loan/         (loan.h)
├── Manager/      (manager.c, manager.h)
├── Session/      (session.c, session.h)
├── client.c
└── server.c
```

### Setup

- **Compile the server**

```bash
  gcc server.c Admin/admin.c Customer/customer.c Employee/employee.c Manager/manager.c Session/session.c -o server -lpthread
```

- **Compile the client**

```bash
  gcc client.c Admin/admin.c Customer/customer.c Employee/employee.c Manager/manager.c Session/session.c -o client -lpthread
```

- **Run the server**

```bash
  ./server
```

- **Run the client**

```bash
  ./client
```

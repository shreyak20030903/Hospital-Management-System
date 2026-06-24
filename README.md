# Hospital Management System

A console-based Hospital Management System developed using **Core Java, JDBC, and MySQL**. This project helps manage hospital operations such as patient registration, doctor management, and appointment booking through a simple command-line interface.

## Features

* Add new patients
* View patient details
* Add doctors
* View doctor details
* Book appointments
* Check doctor availability
* Store and retrieve data from MySQL database
* Menu-driven console application

## Technologies Used

* Java
* JDBC
* MySQL
* Object-Oriented Programming (OOP)
* Git & GitHub

## Project Structure

```text
Hospital-Management-System
│
├── src
│   ├── Main.java
│   ├── Patient.java
│   ├── Doctor.java
│   ├── Appointment.java
│   └── HospitalManagementSystem.java
│
├── database
│   └── hospital.sql
│
└── README.md
```

## Database Setup

1. Install MySQL.
2. Create a database:

```sql
CREATE DATABASE hospital;
```

3. Create the required tables for:

   * Patients
   * Doctors
   * Appointments

4. Update database credentials in the project:

```java
String url = "jdbc:mysql://localhost:3306/hospital";
String username = "your_username";
String password = "your_password";
```

## How to Run

1. Clone the repository:

```bash
git clone https://github.com/your-username/Hospital-Management-System.git
```

2. Open the project in IntelliJ IDEA or Eclipse.

3. Configure MySQL database credentials.

4. Add MySQL JDBC Driver to the project.

5. Run:

```bash
HospitalManagementSystem.java
```

## Learning Outcomes

Through this project I gained hands-on experience with:

* Core Java programming
* JDBC connectivity
* MySQL database operations
* CRUD operations
* Constructors and Object-Oriented Programming
* Exception handling
* Git and GitHub

## Future Enhancements

* GUI using JavaFX or Swing
* Admin authentication
* Search and filter functionality
* Billing module
* Patient history tracking

## Author

**Shreya Kushwaha**

B.Tech CSE (Data Science)
IPS Academy, Indore

Aspiring Full Stack Java Developer

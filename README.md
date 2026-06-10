# Socket Based Email Management System

A client-server email communication platform built using **Java**, **TCP/IP Socket Programming**, **SQLite**, and **Python Machine Learning**. The application enables users to register, authenticate, send and receive messages, manage inbox and sent mail records, and generate email content using an AI-powered text generation module.

---

## Features

* User registration and authentication.
* Real-time email transmission using TCP/IP sockets.
* Inbox and sent mail management.
* Persistent data storage using SQLite.
* AI-assisted email body generation based on subject keywords.
* Modular architecture using Object-Oriented Programming principles.
* Dependency Injection for improved maintainability and scalability.
* Client-server communication through a custom socket-based protocol.

---

## Technology Stack

| Technology           | Purpose                              |
| -------------------- | ------------------------------------ |
| Java                 | Core application development         |
| TCP/IP Sockets       | Client-server communication          |
| SQLite               | Data storage and management          |
| Python               | Machine learning integration         |
| Scikit-Learn         | Email content generation model       |
| OOP                  | Modular and maintainable code design |
| Dependency Injection | Loose coupling between components    |

---

## Project Structure

```text
SmartMail/
│
├── Main.java
├── SmartMailServer.java
├── EmailReceiverServer.java
├── User.java
├── Database.java
├── DatabaseService.java
│
├── ml_models/
│   ├── predict_email.py
│   ├── train_email_model.py
│   ├── email_vectorizer.pkl
│   └── email_nn_model.pkl
│
├── users.db
└── README.md
```

---

## System Workflow

### 1. User Registration

* Users create accounts using their name, email address, and password.
* Credentials are stored securely in the SQLite database.

### 2. User Authentication

* Registered users can log in using their credentials.
* Authentication is validated against database records.

### 3. Email Composition

* Users provide recipient information and subject details.
* The integrated machine learning module can generate a suggested email body.
* Users may edit or replace the generated content before sending.

### 4. Email Delivery

* The client transmits email data to the server through TCP sockets.
* The server processes and stores the message in the database.
* Sent emails are recorded in the sender's Sent Mail folder.

### 5. Email Reception

* The server listens for incoming requests on a dedicated port.
* Received emails are stored in the recipient's Inbox.

---

## Machine Learning Integration

The application includes a Python-based machine learning model that assists users by generating email content based on subject keywords.

### Capabilities

* Subject-aware email generation
* Automated draft suggestions
* User approval before message delivery
* Integration between Java and Python components

---

## Getting Started

### Prerequisites

* Java JDK 8 or later
* Python 3.x
* SQLite
* Scikit-Learn
* Any Java IDE (VS Code, IntelliJ IDEA, Eclipse)

### Compile the Application

```bash
javac src/*.java
```

### Start the Server

```bash
java EmailReceiverServer
```

### Run the Client

```bash
java Main
```

---

## Sample Inbox Records

| Sender                                                      | Recipient                                               | Subject              | Delivery Status |
| ----------------------------------------------------------- | ------------------------------------------------------- | -------------------- | --------------- |
| [admin@smartmail.com](mailto:admin@smartmail.com)           | [user@smartmail.com](mailto:user@smartmail.com)         | Welcome to SmartMail | Delivered       |
| [notifications@system.com](mailto:notifications@system.com) | [member@smartmail.com](mailto:member@smartmail.com)     | Account Verification | Delivered       |
| [team@company.com](mailto:team@company.com)                 | [employee@smartmail.com](mailto:employee@smartmail.com) | Weekly Update        | Delivered       |

---

## Key Learning Outcomes

* TCP/IP Socket Programming
* Client-Server Architecture
* Database Design and Management
* Object-Oriented Programming
* Dependency Injection
* Java-Python Integration
* Machine Learning Integration
* Software System Design

---

## Notes

* This project simulates email communication in a controlled environment.
* Messages are stored locally using SQLite.
* The system is designed for educational and learning purposes.
* No external SMTP or public email services are used.

---

## Future Enhancements

* Web-based user interface.
* Email encryption and security features.
* Docker containerization.
* Cloud deployment support.
* Multi-client concurrent processing.
* Advanced AI-powered email generation.

---

## Author

Developed as a learning project to explore networking, databases, software architecture, and machine learning integration within a client-server application.

# Secure File Transfer System Using Java

## Overview

A Java-based Secure File Transfer System that enables file transmission between a client and server using AES encryption. The project focuses on protecting file data during transfer and maintaining transfer records using an SQLite database.

## Features

- AES-based file encryption and decryption
- Client-server communication using Java Socket Programming
- File selection and transfer
- SQLite database integration
- File transfer logging and tracking
- Graphical User Interface using Java Swing
- SHA-256 hash generation for file records

## Technologies Used

- **Programming Language:** Java
- **GUI:** Java Swing
- **Encryption:** AES Cryptography
- **Networking:** Java Socket Programming
- **Database:** SQLite
- **Database Connectivity:** JDBC
- **Hashing:** SHA-256

## Project Structure

```text
Secure-File-Transfer-System/
│
├── AESUtil.java
├── SecureClient.java
├── SecureServer.java
├── SecretDataPacket.java
├── DatabaseManager.java
│
├── sqlite-jdbc-3.51.0.0.jar
├── transfer_logs.db
├── README.md
└── .gitignore
```

## How It Works

1. The server application is started.
2. The client connects to the server.
3. The sender selects a file for transfer.
4. The selected file is encrypted using AES.
5. Encrypted data is transmitted through socket communication.
6. The server receives and decrypts the file.
7. File transfer information is recorded in the SQLite database.

## Requirements

- Java Development Kit (JDK)
- Java Swing
- SQLite Database
- SQLite JDBC Driver
- Windows, Linux or another Java-supported operating system

## How to Run

1. Install the JDK on your system.
2. Download or clone this repository.
3. Make sure the SQLite JDBC driver is available in the Java classpath.
4. Compile the Java source files.
5. Start the server application.
6. Run the client application.
7. Select a file and initiate the transfer.

## Future Improvements

- Improved user interface
- Enhanced encryption and security
- Better error handling
- Improved file validation
- Additional file transfer management features

## Project Purpose

The purpose of this project is to understand Java application development, socket programming, file handling, database connectivity and cryptography through a practical secure file transfer application.

## Author

**Akshay Kumar**

Java Developer | Computer Applications Student

## License

This project is developed for educational and learning purposes.

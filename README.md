# Mini_Project
# Secure File Storage and Sharing System with Key-Based Access Control

## Project Overview

This project is a Java-based file storage and sharing application developed to demonstrate secure file handling through encryption and access control mechanisms.

The application allows Data Owners to upload files, encrypts the file contents using Jasypt, and stores file information in a MySQL database. Registered users can search for uploaded files and access them through a key-based authorization process.

## Technologies Used

- **Programming Language:** Java
- **Frontend:** JSP, HTML, CSS
- **Backend:** Java Servlets
- **Database:** MySQL
- **Database Connectivity:** JDBC
- **Encryption Library:** Jasypt
- **Server:** Apache Tomcat

## Key Features

- **User Registration and Login:** Separate registration and authentication functionality for Data Owners and Users.
- **File Upload:** Allows Data Owners to upload files through the web application.
- **File Encryption:** Uses Jasypt's `BasicTextEncryptor` to encrypt file contents with a generated key.
- **File Information Management:** Stores file details, encrypted content and associated key information in MySQL.
- **File Search:** Allows users to search for uploaded files using their filenames.
- **Access Control:** Checks user credentials, secret keys and authorization status before providing the file encryption key.
- **File Retrieval:** Supports retrieval of the original file through a key-validation process.

## Application Workflow

1. The Data Owner registers and logs into the application.
2. The Data Owner uploads a file through the upload interface.
3. The application reads the file contents and generates an encryption key.
4. Jasypt encrypts the file contents.
5. The original and encrypted file copies are stored in their respective application directories, while file information is saved in MySQL.
6. Registered users search for uploaded files and provide their authorization details.
7. The application verifies the user's credentials and authorization status before providing the stored encryption key.
8. The user submits the key to retrieve the original file.

## Project Structure

- `WebContent/` – Contains JSP pages and application resources.
- `src/servlet/` – Contains Servlets responsible for registration, login, file upload, access verification and retrieval.
- `src/bean/` – Contains JavaBeans for storing application data.
- `src/implementation/` – Contains database implementation logic.
- `src/interfaces/` – Contains application interfaces.
- `src/dbconnection/` – Contains database connectivity code.
- `DATABASE/` – Contains the MySQL database script.

## Learning Outcomes

Through this project, we explored:

- Java Servlets and JSP-based web application development.
- Handling HTTP requests and responses.
- File handling using Java I/O classes.
- Text encryption and decryption using Jasypt.
- JDBC connectivity and SQL operations.
- User authentication and key-based access control.
- Integration of frontend, backend and database components.

## Conclusion

This project provided practical exposure to Java web application development, file processing, encryption concepts and database integration. It demonstrates how file encryption and user authorization can be combined to build a basic controlled file-sharing application.

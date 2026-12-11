# Folio — Online Bookstore

### A Full-Stack E-Commerce Application Built with Java, Spring Boot, React.js & MySQL

Folio is a full-stack online bookstore application designed to provide a smooth and user-friendly book shopping experience. The application allows users to explore a collection of books, search by title or author, filter by category, manage a shopping cart, and place orders.

Built using **Java, Spring Boot, React.js, and MySQL**, this project demonstrates the integration of modern frontend and backend technologies to develop a functional e-commerce application.

---

## Tech Stack

![Java](https://img.shields.io/badge/Java-21-orange?style=for-the-badge&logo=openjdk)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.1-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![MySQL](https://img.shields.io/badge/MySQL-8.4-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white)

| Technology | Usage |
|---|---|
| Java | Backend development |
| Spring Boot | Backend framework and REST APIs |
| Spring Data JPA | Database interaction |
| React.js | Frontend development |
| JavaScript | Frontend functionality |
| HTML5 & CSS3 | Structure and styling |
| MySQL | Relational database |
| Docker | Database containerization |
| Maven | Dependency management |
| Vite | Frontend development and build tool |

---

## Key Features

### Book Browsing
- Browse a collection of books.
- View book titles, authors, descriptions, prices, and availability.
- Explore books by category.

### Search & Filter
- Search books by title or author.
- Filter books based on categories.
- Easily discover books from the available collection.

### Shopping Cart
- Add books to the shopping cart.
- Increase or decrease book quantities.
- Remove unwanted items.
- Maintain cart contents using browser local storage.

### Order Management
- Place orders using customer details and shipping information.
- Validate customer information.
- Check available stock before placing orders.
- Automatically update inventory after successful orders.
- Store order details in the MySQL database.

### Responsive Design
- User-friendly interface.
- Responsive layout for desktop and mobile devices.

---

## Application Architecture

The application follows a frontend-backend-database architecture.

```text
             USER
               |
               v
       REACT.JS FRONTEND
        HTML | CSS | JS
               |
               | REST API
               v
       SPRING BOOT BACKEND
               |
       +-------+-------+
       |       |       |
       v       v       v
   CONTROLLERS SERVICES DTOs
               |
               v
         SPRING DATA JPA
               |
               v
           MYSQL DB
```

**Application workflow:**

1. Users interact with the React frontend.
2. React sends HTTP requests to the Spring Boot REST API.
3. Spring Boot processes requests and applies business logic.
4. Spring Data JPA communicates with the MySQL database.
5. The backend returns responses to the frontend.
6. The frontend updates the user interface accordingly.

---

## Project Structure

```text
online-bookstore/
│
├── backend/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/
│   │   │   │   └── bookstore/
│   │   │   └── resources/
│   │   └── test/
│   │
│   └── pom.xml
│
├── frontend/
│   ├── src/
│   │   ├── App.jsx
│   │   ├── main.jsx
│   │   └── styles.css
│   │
│   ├── index.html
│   └── package.json
│
├── database/
│   └── schema.sql
│
├── .github/
│   └── workflows/
│
├── docker-compose.yml
├── .gitignore
└── README.md
```

---


### Prerequisites

Ensure that the following tools are installed:

- Java JDK 17 or newer
- Apache Maven
- Node.js 22.12 or newer
- npm
- MySQL 8.4 (provided through Docker in this project)
- Docker Desktop
- Git

## Future Enhancements

The following features can be added to extend the application:

- [ ] User registration and login.
- [ ] Spring Security and role-based authentication.
- [ ] Admin dashboard for book management.
- [ ] Add, update, and delete book functionality.
- [ ] Customer order history.
- [ ] Order tracking and status management.
- [ ] Wishlist functionality.
- [ ] Payment gateway integration.
- [ ] Cloud deployment.

---

## Project Objectives

This project was developed to gain practical experience in full-stack application development and understand how frontend, backend, and database technologies work together.

Through this project, the following concepts are demonstrated:

- Building RESTful APIs using Java and Spring Boot.
- Developing reusable frontend components using React.js.
- Connecting a frontend application with a backend API.
- Performing database operations using Spring Data JPA and MySQL.
- Implementing shopping cart and order management functionality.
- Using Docker Compose for local database setup.
- Managing project dependencies using Maven and npm.

---


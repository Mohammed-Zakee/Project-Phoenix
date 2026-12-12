# Project Phoenix — Car Rental Web App

A car rental web application built with **Java Servlets, JSP and Apache Tomcat** for the Year 1 Semester 2 *Data Structures & Algorithms × Object-Oriented Programming* project at SLIIT. It is a team project.

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Jakarta EE](https://img.shields.io/badge/Jakarta_Servlet_5-1F2937?style=flat-square)
![JSP](https://img.shields.io/badge/JSP_%2B_JSTL-1F2937?style=flat-square)
![Maven](https://img.shields.io/badge/Maven-C71A36?style=flat-square&logo=apachemaven&logoColor=white)
![Tomcat](https://img.shields.io/badge/Tomcat_10.1-F8DC75?style=flat-square&logo=apachetomcat&logoColor=black)

## Features

- **Accounts:** registration and login, with separate admin and customer roles.
- **Vehicle catalogue:** browse vehicles; admins can add and edit them.
- **Add-ons:** optional extras that can be attached to a rental.
- **Rentals:** create and view rental records, with a payment method.
- **Reviews:** customers can leave reviews on their rentals.

## How it's built

| Concept | Where it shows up |
| :--- | :--- |
| **Inheritance and abstraction** | An abstract `User` class with `Admin` and `RegularUser` subclasses |
| **Encapsulation** | Model classes `Vehicle`, `RentalRecord`, `Addon`, `Review` and `Payment` |
| **Data structures** | `LinkedList` collections in the data managers that load and update records |
| **File-based persistence** | Records stored as plain-text files in `src/main/resources/`, with no database |
| **MVC-style flow** | A `VehicleServlet` controller handles every form and forwards to JSP views |

```mermaid
flowchart LR
    A[JSP views] -->|form posts| B[VehicleServlet]
    B --> C[Data managers<br/>LinkedList]
    C --> D[(Text files)]
    C --> B --> A
```

## Project structure

```
Project-Phoenix-main/
├── pom.xml                    # Maven build (WAR packaging)
└── src/main/
    ├── java/                  # Models, data managers, VehicleServlet
    ├── resources/             # users, vehicles, rentals, add-ons, reviews (.txt)
    └── webapp/                # JSP pages and WEB-INF/web.xml
```

## Run locally

Prerequisites: JDK 17+, Maven, and Apache Tomcat 10.1.

```sh
cd Project-Phoenix-main
mvn clean package
```

Copy the generated `target/*.war` into Tomcat's `webapps/` folder, start Tomcat, and open `http://localhost:8080/<war-name>/`.

## Limitations

This is a university learning project, not a production system:

- Passwords are stored in plain text in `users.txt`, and the sample accounts are for demo use only.
- Text-file storage has no concurrency control.
- Payments are recorded but not processed.

## Team

Built as a team for the SLIIT Y1S2 DSA × OOP module. [Mohammed Zakee](https://github.com/Mohammed-Zakee) was a contributor.

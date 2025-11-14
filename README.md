# 🍽️ Restaurant Management System (RMS) 

## Project Overview

The **Restaurant Management System (RMS)** is a comprehensive, modular application designed to digitalize and streamline the core operations of a restaurant, cafe, or food service establishment. Built with **Java** and the **Spring Boot** framework, the system aims to improve efficiency in order processing, inventory management, billing, and reporting.

## ✨ Core Features

  * **Order Management:**
      * Table assignment and status tracking.
      * Digital menu for staff to take orders.
      * Kitchen Display System (KDS) integration (via API) to manage preparation queues.
  * **Menu Management:**
      * CRUD operations for dishes, categories, pricing, and availability.
      * Support for modifiers (e.g., extra cheese, well-done).
  * **Billing & Payments:**
      * Generate itemized bills.
      * Support for multiple payment methods (Cash, Card, Digital Wallets).
      * Split bill functionality.
  * **Inventory Control:**
      * Track raw material stock levels.
      * Automated alerts for low stock.
      * Recipe-based consumption tracking (optional advanced feature).
  * **Reporting:**
      * Generate daily, weekly, and monthly sales reports.
      * Track busiest hours and best-selling items.
  * **User Management:**
      * Role-based access control for different staff (e.g., Manager, Waiter, Chef).

## 🛠️ Technology Stack

This system is built using robust, industry-standard Java technologies.

### Backend (Server Side)

| Component | Description |
| :--- | :--- |
| **Language** | Java [Specify Version, e.g., 21] |
| **Framework** | **Spring Boot** (Main framework for running the application) |
| **Persistence** | **Spring Data JPA** / **Hibernate** (Object-Relational Mapping) |
| **API** | **RESTful Web Services** (JSON data exchange) |
| **Security** | **Spring Security** (Authentication and role management) |
| **Build Tool** | **Maven** or **Gradle** |
| **Testing** | **JUnit 5** and **Mockito** |

### Database

| Component | Description |
| :--- | :--- |
| **Database Type** | [e.g., **PostgreSQL** or **MySQL**] |
| **Caching** | [e.g., Redis (Optional for performance)] |

## 🚀 Getting Started

Follow these steps to set up and run the Java Restaurant Management System locally.

### Prerequisites

  * **Java Development Kit (JDK)** [Specify Version, e.g., 17 or higher]
  * **Maven** or **Gradle**
  * **A running instance of your chosen database** (e.g., PostgreSQL or MySQL).

### 1\. Clone the Repository

```bash
git clone https://github.com/your-username/restaurant-management-system-java.git
cd restaurant-management-system-java
```

### 2\. Database Configuration

1.  **Create Database:** Create a new database named `rms_db` (or your preferred name) on your server.

2.  **Update Configuration:**

      * Open the configuration file: `src/main/resources/application.properties` (or `application.yml`).
      * Modify the properties to reflect your database connection details:

    <!-- end list -->

    ```properties
    # Example for MySQL connection
    spring.datasource.url=jdbc:mysql://localhost:3306/rms_db
    spring.datasource.username=your_db_user
    spring.datasource.password=your_db_password

    # Hibernate settings
    spring.jpa.hibernate.ddl-auto=update # Use 'update' for development
    ```

### 3\. Build and Run the Server

#### Using Maven

1.  Build the project:
    ```bash
    mvn clean install
    ```
2.  Run the application using the Spring Boot Maven plugin:
    ```bash
    mvn spring-boot:run
    ```

#### Using IDE (IntelliJ IDEA / Eclipse)

1.  Import the project as a **Maven** or **Gradle** project.
2.  Locate the main application class (e.g., `com.example.rms.RestaurantManagementSystemApplication.java`).
3.  Right-click the main class and select **Run**.

The application server should start on the default port, usually `http://localhost:8080`.

## 🔌 Core API Endpoints

The backend exposes a set of RESTful APIs for managing restaurant operations.

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `POST` | `/api/auth/login` | Authenticate and obtain a session/JWT token. |
| `GET` | `/api/v1/menu` | Retrieve the complete menu. |
| `POST` | `/api/v1/orders` | Create a new customer order. |
| `PUT` | `/api/v1/orders/{id}/status` | Update the status of an order (e.g., `PREPARING`, `READY`, `SERVED`). |
| `GET` | `/api/v1/inventory/low-stock` | Get a list of items running low (Requires MANAGER role). |
| `GET` | `/api/v1/reports/sales/daily` | Generate daily sales reports. |



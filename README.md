# 🏦 Bank API

A RESTful Banking API built using **Spring Boot** that provides secure and efficient banking operations such as account management, deposits, withdrawals, fund transfers, and transaction history.

## 🚀 Features

* 👤 Create and manage bank accounts
* 💰 Deposit money into an account
* 💸 Withdraw money from an account
* 🔄 Transfer funds between accounts
* 📜 View transaction history
* 🔍 Fetch account details
* ❌ Delete accounts
* ✅ Input validation and exception handling
* 🗄️ Database integration using Spring Data JPA

## 🛠️ Tech Stack

* Java 17+
* Spring Boot
* Spring Data JPA
* Hibernate
* MySQL
* Maven
* REST APIs
* Lombok

## 📂 Project Structure

```
src
├── main
│   ├── java
│   │   ├── controller
│   │   ├── service
│   │   ├── repository
│   │   ├── entity
│   │   ├── dto
│   │   ├── exception
│   │   └── BankApiApplication.java
│   └── resources
│       ├── application.properties
│       └── data.sql
```

## ⚙️ Getting Started

### Prerequisites

* Java 17 or later
* Maven
* MySQL

### Clone the Repository

```bash
git clone https://github.com/your-username/bank-api.git
cd bank-api
```

### Configure Database

Update the `application.properties` file:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/bankdb
spring.datasource.username=root
spring.datasource.password=your_password

spring.jpa.hibernate.ddl-auto=update
```

### Run the Application

```bash
mvn spring-boot:run
```

The API will be available at:

```
http://localhost:8080
```

## 📌 API Endpoints

| Method | Endpoint                  | Description          |
| ------ | ------------------------- | -------------------- |
| POST   | `/accounts`               | Create a new account |
| GET    | `/accounts/{id}`          | Get account details  |
| GET    | `/accounts`               | Get all accounts     |
| PUT    | `/accounts/{id}/deposit`  | Deposit money        |
| PUT    | `/accounts/{id}/withdraw` | Withdraw money       |
| POST   | `/accounts/transfer`      | Transfer funds       |
| DELETE | `/accounts/{id}`          | Delete an account    |

## 📷 Sample Request

### Create Account

```http
POST /accounts
```

```json
{
  "accountHolderName": "John Doe",
  "accountType": "Savings",
  "balance": 1000
}
```

### Response

```json
{
  "id": 1,
  "accountHolderName": "John Doe",
  "accountType": "Savings",
  "balance": 1000
}
```

## 📖 Future Improvements

* JWT Authentication
* Role-Based Authorization
* Email Notifications
* Transaction Statements
* Swagger/OpenAPI Documentation
* Docker Support
* Unit & Integration Testing

## 🤝 Contributing

Contributions are welcome! Feel free to fork the repository, create a new branch, and submit a pull request.

## 📄 License

This project is licensed under the MIT License.

---

⭐ If you found this project helpful, consider giving it a star on GitHub!

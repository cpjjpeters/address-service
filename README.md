# Address Service

A Spring Boot microservice that provides address information for employees using native SQL queries and REST API endpoints.

## Overview

The Address Service is a microservice built with Spring Boot 3.1.5 that retrieves address information based on employee IDs. It demonstrates the use of native SQL queries with JPA, ModelMapper for object mapping, and RESTful API design patterns.

## Architecture

### Technology Stack
- **Java 17**
- **Spring Boot 3.1.5**
- **Spring Data JPA**
- **MySQL Database**
- **ModelMapper 3.1.1**
- **Maven** (Build tool)

### Project Structure
```
src/
├── main/
│   ├── java/com/gfg/addressapp/
│   │   ├── AddressServiceApplication.java    # Main Spring Boot application class
│   │   ├── configuration/
│   │   │   └── AddressConfig.java            # Configuration for ModelMapper bean
│   │   ├── controller/
│   │   │   └── AddressController.java        # REST API controller
│   │   ├── entity/
│   │   │   └── Address.java                  # JPA entity class
│   │   ├── repository/
│   │   │   └── AddressRepo.java             # JPA repository with native queries
│   │   ├── response/
│   │   │   └── AddressResponse.java         # DTO for API responses
│   │   └── service/
│   │       └── AddressService.java          # Business logic layer
│   └── resources/
│       └── application.properties           # Application configuration
└── test/java/                              # Test classes (to be implemented)
```

## Database Schema

The service expects a MySQL database with the following structure:

### Database: `gfgmicroservicesdemo`

**Table: `address`**
```sql
CREATE TABLE address (
    id INT AUTO_INCREMENT PRIMARY KEY,
    city VARCHAR(255) NOT NULL,
    state VARCHAR(255) NOT NULL,
    employee_id INT NOT NULL,
    FOREIGN KEY (employee_id) REFERENCES employee(id)
);
```

**Table: `employee`** (referenced table)
```sql
CREATE TABLE employee (
    id INT AUTO_INCREMENT PRIMARY KEY,
    -- other employee fields
);
```

**Sample Data:**
```sql
INSERT INTO address (city, state, employee_id) VALUES 
('New York', 'NY', 1),
('Los Angeles', 'CA', 2),
('Chicago', 'IL', 3),
('Houston', 'TX', 4);
```

## API Endpoints

### Get Address by Employee ID
- **URL:** `/address-service/address/{employeeId}`
- **Method:** `GET`
- **Parameters:** 
  - `employeeId` (path parameter) - The ID of the employee
- **Response:** JSON object containing address information

**Example Request:**
```http
GET http://localhost:8081/address-service/address/1
```

**Example Response:**
```json
{
    "id": 1,
    "city": "New York",
    "state": "NY"
}
```

## Configuration

### Application Properties
```properties
spring.datasource.url=jdbc:mysql://localhost:3306/gfgmicroservicesdemo
spring.datasource.username=your_username
spring.datasource.password=your_password
spring.application.name=address-service
server.port=8081
server.servlet.context-path=/address-service
```

## Setup Instructions

### Prerequisites
- Java 17 or higher
- Maven 3.6 or higher
- MySQL 8.0 or higher
- IntelliJ IDEA (recommended)

### Database Setup
1. **Install and start MySQL server**
2. **Create the database:**
   ```sql
   CREATE DATABASE gfgmicroservicesdemo;
   ```
3. **Create the required tables** (see Database Schema section above)
4. **Insert sample data** for testing

### Project Setup
1. **Clone or download the project**
2. **Update database credentials:**
   - Edit `src/main/resources/application.properties`
   - Replace `your_username` and `your_password` with your MySQL credentials

3. **Import project in IntelliJ IDEA:**
   - Open IntelliJ IDEA
   - File → Open → Select the project directory
   - IntelliJ will automatically detect it as a Maven project

4. **Build the project:**
   ```bash
   mvn clean compile
   ```

5. **Run the application:**
   ```bash
   mvn spring-boot:run
   ```
   
   Or run the `AddressServiceApplication` class directly from IntelliJ IDEA.

### Verification
Once the application starts successfully:
- The service will be available at `http://localhost:8081`
- Test the API endpoint: `http://localhost:8081/address-service/address/1`

## Key Features

### Native SQL Queries
The application uses native SQL queries to perform JOIN operations between the `address` and `employee` tables:

```sql
SELECT ea.id, ea.city, ea.state 
FROM gfgmicroservicesdemo.address ea 
JOIN gfgmicroservicesdemo.employee e ON e.id = ea.employee_id 
WHERE ea.employee_id = :employeeId
```

### Object Mapping
Uses ModelMapper to automatically convert between:
- `Address` entity ↔ `AddressResponse` DTO

### Error Handling
The application includes basic error handling for:
- Database connectivity issues
- Invalid employee IDs
- Missing address records

## Development

### Adding New Features
1. **New endpoints:** Add methods to `AddressController`
2. **New queries:** Add methods to `AddressRepo`
3. **Business logic:** Add methods to `AddressService`
4. **New DTOs:** Create classes in the `response` package

### Testing
Run unit tests:
```bash
mvn test
```

### Building for Production
Create a JAR file:
```bash
mvn clean package
```

The JAR file will be created in the `target/` directory.

## Troubleshooting

### Common Issues

1. **Database Connection Failed**
   - Verify MySQL is running
   - Check database credentials in `application.properties`
   - Ensure the database `gfgmicroservicesdemo` exists

2. **Port Already in Use**
   - Change the port in `application.properties`: `server.port=8082`
   - Or stop the process using port 8081

3. **Table Not Found**
   - Ensure the `address` and `employee` tables exist
   - Check table names and column names match the entity definitions

4. **No Address Found**
   - Verify sample data exists in the database
   - Check that `employee_id` values match existing employee records

## Contributing

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to the branch
5. Create a Pull Request

## License

This project is part of a microservices learning tutorial and is intended for educational purposes.

---

For more information about Spring Boot and microservices architecture, refer to the [official Spring Boot documentation](https://spring.io/projects/spring-boot).
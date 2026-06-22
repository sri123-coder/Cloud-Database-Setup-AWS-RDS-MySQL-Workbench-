# Cloud Database Setup using AWS RDS and MySQL Workbench

## Project Overview

This project demonstrates how to create, configure, and connect to a cloud-hosted MySQL database using Amazon Relational Database Service (RDS). It covers database provisioning, network configuration, remote connectivity, and basic SQL operations using MySQL Workbench.

## Objective

* Create a managed MySQL database instance on AWS RDS.
* Configure secure remote access using Security Groups.
* Connect to the database using MySQL Workbench.
* Perform database creation, table creation, and data insertion.
* Execute SQL queries and retrieve records.

---

## Technologies Used

| Service                 | Description                         |
| ----------------------- | ----------------------------------- |
| AWS RDS                 | Managed Relational Database Service |
| MySQL Community Edition | Database Engine                     |
| MySQL Workbench         | Database Client Tool                |
| Windows 11              | Local Operating System              |

---

## AWS RDS Configuration

| Parameter             | Value                    |
| --------------------- | ------------------------ |
| Database Engine       | MySQL Community          |
| Instance Identifier   | database-1               |
| Instance Class        | db.t4g.micro             |
| Region                | Asia Pacific (Hyderabad) |
| Availability Zone     | ap-south-2a              |
| Port                  | 3306                     |
| Public Accessibility  | Enabled                  |
| Security Group        | mysql-sg                 |
| Certificate Authority | rds-ca-rsa2048-g1        |

---

## Architecture

```text
+---------------------+
|   MySQL Workbench   |
|    (Local PC)       |
+----------+----------+
           |
           | Port 3306
           |
+----------v----------+
|     AWS RDS MySQL   |
|     database-1      |
+---------------------+
```

---

## Implementation Steps

### Step 1: Create an RDS Instance

* Open AWS Management Console.
* Navigate to Amazon RDS.
* Click Create Database.
* Select MySQL as the database engine.
* Choose Free Tier.
* Configure instance details and credentials.
* Launch the database instance.

---

### Step 2: Configure Connectivity

* Enable Public Accessibility.
* Create or modify a Security Group.
* Allow inbound traffic on port 3306.
* Add your local machine IP address.
* Save changes and copy the RDS Endpoint.

---

### Step 3: Connect Using MySQL Workbench

Connection Details:

```text
Hostname : <RDS Endpoint>
Port     : 3306
Username : admin
Password : ********
```

* Open MySQL Workbench.
* Create a new connection.
* Enter the connection details.
* Test and establish the connection successfully.

---

## SQL Operations Performed

### Create Database

```sql
CREATE DATABASE intern_demo;
```

### Use Database

```sql
USE intern_demo;
```

### Create Table

```sql
CREATE TABLE students (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(50),
    domain VARCHAR(30),
    score INT
);
```

### Insert Records

```sql
INSERT INTO students (name, domain, score)
VALUES
('Aarav', 'Cloud', 95),
('Diya', 'DevOps', 89);
```

### Retrieve Data

```sql
SELECT * FROM students;
```

---

## Sample Output

| ID | Name  | Domain | Score |
| -- | ----- | ------ | ----- |
| 1  | Aarav | Cloud  | 95    |
| 2  | Diya  | DevOps | 89    |

---

## Security Configuration

* Public access enabled for external connectivity.
* Security Group configured to allow MySQL traffic on port 3306.
* Access restricted to authorized IP addresses.
* Database credentials secured through AWS RDS authentication.

---

## Project Outcome

* Successfully deployed a managed MySQL database on AWS RDS.
* Connected remotely using MySQL Workbench.
* Created databases and tables.
* Inserted and queried data successfully.
* Demonstrated cloud database management using Database-as-a-Service (DBaaS).

---

## Key Learnings

* AWS RDS provisioning and configuration.
* Security Group and network access management.
* Remote database connectivity.
* SQL database creation and management.
* Benefits of managed cloud databases.
* Understanding Database-as-a-Service (DBaaS).

---

## Screenshots

Add the following screenshots:

1. RDS Instance Dashboard
2. Security Group Configuration
3. RDS Endpoint Details
4. MySQL Workbench Connection
5. Database Creation
6. Table Creation
7. SQL Query Results

---

## Author

Srikanth Bandi

Cloud & DevOps Engineer | AWS | Docker | Kubernetes | Terraform | Jenkins | Linux

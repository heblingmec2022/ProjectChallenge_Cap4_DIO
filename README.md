# ProjectChallenge_Cap4_DIO

Power BI and MySQL project developed as part of the DIO Data Analytics program. This project covers database modeling, data transformation, ETL processes, Power Query, DAX measures, relationship management, and business intelligence dashboard development using the classic Company database.

Skills demonstrated:

• Data Cleaning
• Data Transformation
• Data Modeling
• SQL Querying
• Database Design
• Power BI
• Power Query
• DAX
• Business Intelligence
• Relational Modeling
• ETL Processes

# Company Database Analytics | MySQL + Power BI

## Overview

This project was developed as part of the DIO Data Analytics program and demonstrates the complete Business Intelligence workflow, from relational database modeling to analytical dashboard creation.

The dataset represents a company's organizational structure, including employees, departments, projects, dependents, and work allocations.

The project covers data preparation, transformation, relationship modeling, DAX calculations, and dashboard development using MySQL and Power BI.

---

## Project Objectives

- Create and populate a relational database using MySQL.
- Connect MySQL to Power BI.
- Perform data cleaning and transformation.
- Identify employees without supervisors.
- Identify departments without managers.
- Analyze project allocations and worked hours.
- Build organizational hierarchy views.
- Develop analytical dashboards following BI best practices.

---

## Technologies Used

- MySQL
- MySQL Workbench
- SQL
- Power BI
- Power Query
- DAX
- Git
- GitHub

---

## Data Transformation Process

The following transformations were performed:

### Data Quality

- Header and data type validation
- Currency conversion to monetary data types
- Null value verification
- Supervisor validation
- Department manager validation

### Data Preparation

- Employee full name creation
- Address column split
- Employee and department merge
- Employee and manager merge
- Department and location merge

### Data Modeling

- Active relationships
- Inactive relationships
- One-to-many relationships
- Organizational hierarchy modeling

---

## Dashboard Pages

### Executive Overview

Business overview dashboard including:

- Total employees
- Total managers
- Total departments
- Total projects
- Total work hours
- Employee distribution by department
- Salary analysis
- Project workload analysis
- Department location distribution

---

### Organizational Analysis

Organizational structure dashboard including:

- Employees without supervisors
- Departments without managers
- Employees per manager
- Manager hierarchy
- Department leadership

---

### Project Allocation Analysis

Project management dashboard including:

- Total projects
- Total work hours
- Average hours per project
- Employee allocation analysis
- Hours worked by project
- Employee × Project × Hours matrix

---

## Data Model

The solution was built using a relational model composed of:

- Employee
- Department
- Project
- Works_On
- Dependent
- Dept_Locations

The Power BI semantic model includes active and inactive relationships to support different analytical scenarios.

---

## Key Skills Demonstrated

- Data Cleaning
- Data Transformation
- ETL Processes
- SQL Querying
- Database Modeling
- Power Query
- DAX
- Business Intelligence
- Dashboard Design
- Relational Modeling
- Data Visualization

---

## Repository Structure

```text
sql/
powerbi/
images/
README.md
```

---

## Links


📌 LinkedIn Post: www.linkedin.com/in/pablo-hebling

---

## Author

Developed by Pablo Hebling Guimarães as part of the DIO Data Analytics Program.

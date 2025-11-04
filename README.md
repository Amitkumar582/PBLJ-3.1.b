## 🧩 Part B — Display Employee Records (Servlet + JDBC)

**Objective:** Integrate Servlets with a database to display and search employee data.

**Database Table:**
CREATE TABLE Employee (
EmpID INT PRIMARY KEY,
Name VARCHAR(50),
Salary DECIMAL(10,2)
);

**Features:**

* View all employee records
* Search employee by ID
* Results displayed in an HTML table

**How to Run:**

1. Run `create_employee_table.sql` in MySQL to create and populate the Employee table.
2. Update the database username and password in `EmployeeServlet.java`.
3. Copy the `PartB_EmployeeRecords` folder into Tomcat’s `webapps` directory.
4. Start Tomcat and open `http://localhost:8080/PartB_EmployeeRecords/employees.html`.

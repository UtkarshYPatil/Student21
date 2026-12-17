# Student 21 - FSD-II Practical Exam

## Program 1 (E04): Student Marks and Grade Calculator Using JSP

Folder: `Student21_P1`

Create a JSP application that accepts a student's name, roll number and marks in five subjects. Calculate total marks, percentage and grade using a clearly stated grading scale. Display the subject-wise marks and result in a formatted page. Validate missing, non-numeric and out-of-range marks, and show a useful error message instead of a server error.

Web app: open the folder in IntelliJ as a Maven project and deploy it to Tomcat 10/11 (e.g. SmartTomcat).

## Program 2 (H09): JSTL-Based Student Course Management Using MVC and MySQL

Folder: `Student21_P2`

Develop a Student Course Management application using Java, JDBC, MySQL, Servlet, JSP and the MVC pattern. Create suitable student/course tables and retrieve records through a DAO. A servlet acts as controller and passes the result collection to a JSP. Use JSTL c:forEach, c:if, c:choose/c:when/c:otherwise and c:out to render the records, show course/status categories and handle empty results. Include a course filter or search option and avoid scriptlets and SQL code in JSP.

Web app: open the folder in IntelliJ as a Maven project and deploy it to Tomcat 10/11 (e.g. SmartTomcat).

Database: MySQL `fsd2` (user `root`, password `root@123`, change in `DBConnection.java`). Create the tables with `src/main/resources/schema.sql` if present, otherwise the program creates them.

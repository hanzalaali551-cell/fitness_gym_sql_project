FITNESS_GYM SQL PROJECT
Project Overview
<img width="1350" height="755" alt="image" src="https://github.com/user-attachments/assets/07964c52-ec92-419e-af1d-70a4412dc069" />

This project is a Gym Management and Workout Analytics Database System developed using SQL and MySQL Workbench. The main objective is to design a scalable relational database that tracks gym members, daily workouts, attendance, and performance analytics.

The system helps gym trainers and management monitor workout consistency, attendance, training volume, and overall athlete performance using advanced SQL queries and relational database concepts.



Objectives
Create a centralized relational database for gym management.
Track workout sessions and attendance records.
Analyze member performance using SQL queries.
Generate leaderboards and workout statistics.
Improve data management compared to manual gym logs.
Tools & Technologies Used
SQL
MySQL Workbench 8.0
EER Modeling
Relational Database Management System (RDBMS)
Database Schema

The project contains the following main tables:

1. Members

Stores member details such as:

Member ID
Name
Age
Gender
Membership Type
2. Exercises

Stores exercise-related information:

Exercise ID
Exercise Name
Muscle Group
Exercise Type
3. Workouts

Tracks workout sessions:

Workout ID
Member ID
Exercise ID
Sets
Reps
Weight
Workout Date
4. Attendance

Tracks gym attendance:

Attendance ID
Member ID
Arrival Time
Attendance Date
Key Features
Automated Attendance Tracking

Maintains attendance logs automatically for members.

Workout Performance Analytics

Calculates:

Total Training Volume
Average Intensity
Personal Best Records
Gym Leaderboards

Uses:

RANK()
DENSE_RANK()

to create exercise-wise performance rankings.

Multi-table SQL Joins

Implements:

INNER JOIN
LEFT JOIN
Aggregate Functions
Window Functions

for advanced analytics and reporting.

SQL Concepts Used
SELECT Statements
WHERE Clause
GROUP BY
HAVING
ORDER BY
INNER JOIN
LEFT JOIN
Aggregate Functions
COUNT()
SUM()
AVG()
MAX()
Window Functions
RANK()
DENSE_RANK()
Example Analytics

The project provides insights such as:

Most active gym members
Highest training volume
Personal best lifts
Attendance tracking
Exercise-based rankings
EER Diagram

The database includes an Enhanced Entity Relationship (EER) Diagram to visualize:

Table relationships
Primary Keys
Foreign Keys
Database normalization structure
Project Benefits
For Trainers
Better workout monitoring
Performance-based program adjustments
For Management
Attendance analysis
Operational insights
Equipment usage tracking
Future Enhancements
Mobile App Integration
Wearable Device Support
AI-based Fitness Prediction
Nutritional Tracking System
Real-time Dashboard Analytics
Conclusion

This project demonstrates how SQL and relational databases can transform traditional gym management into a data-driven system. By using advanced SQL techniques and structured database design, the project improves workout tracking, attendance monitoring, and athlete performance analysis.

Author

Hanzala Ali

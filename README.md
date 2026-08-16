# EXP1

CREATE DATABASE dbms_p1;
USE dbms_p1;
CREATE TABLE student (
    student_id INT PRIMARY KEY,
    name VARCHAR(20),
    marks INT
);
INSERT INTO student (student_id, name, marks)
VALUES
(1, 'rahul', 60),
(2, 'manthan', 80);
SELECT * FROM student;

# SQL Projesi 

```sql
CREATE TABLE Students (
    StudentID INT IDENTITY(1,1) PRIMARY KEY,
    FirstName VARCHAR(50),
    LastName VARCHAR(50),
    BirthDate DATE
);

CREATE TABLE Courses (
    CourseID INT IDENTITY(1,1) PRIMARY KEY,
    CourseName VARCHAR(100),
    Credit INT
);

CREATE TABLE Instructors (
    InstructorID INT IDENTITY(1,1) PRIMARY KEY,
    FirstName VARCHAR(50),
    LastName VARCHAR(50)
);

CREATE TABLE Enrollments (
    EnrollmentID INT IDENTITY(1,1) PRIMARY KEY,
    StudentID INT NOT NULL,
    CourseID INT NOT NULL,
    Grade DECIMAL(5,2),
    FOREIGN KEY (StudentID) REFERENCES Students(StudentID),
    FOREIGN KEY (CourseID) REFERENCES Courses(CourseID)
);

CREATE TABLE CourseInstructors (
    ID INT IDENTITY(1,1) PRIMARY KEY,
    CourseID INT NOT NULL,
    InstructorID INT NOT NULL,
    FOREIGN KEY (CourseID) REFERENCES Courses(CourseID),
    FOREIGN KEY (InstructorID) REFERENCES Instructors(InstructorID)
);

INSERT INTO Students (FirstName, LastName, BirthDate) VALUES
('Ahmet', 'Yılmaz', '2002-04-12'),
('Ayşe', 'Demir', '2001-09-22'),
('Mehmet', 'Kara', '2000-01-15'),
('Burak', 'Aslan', '2003-06-10'),
('Melisa', 'Kurt', '2002-11-05');

INSERT INTO Instructors (FirstName, LastName) VALUES
('Fatma', 'Koç'),
('Cem', 'Aydın'),
('Okan', 'Şahin');

INSERT INTO Courses (CourseName, Credit) VALUES
('Matematik', 5),
('Fizik', 4),
('Programlama', 6),
('Veritabanı', 5);

INSERT INTO CourseInstructors (CourseID, InstructorID) VALUES
(1, 1),
(2, 2),
(3, 1),
(4, 3);

INSERT INTO Enrollments (StudentID, CourseID, Grade) VALUES
(1, 1, 88.5),
(1, 3, 92.0),
(2, 1, 75.0),
(2, 2, 80.0),
(3, 3, 95.0),
(4, 4, 85.0),
(5, 1, 90.0),
(5, 4, 93.5);

ALTER TABLE Instructors
ADD Salary DECIMAL(10,2);

UPDATE Instructors
SET Salary = CASE
    WHEN FirstName='Fatma' THEN 8000
    WHEN FirstName='Cem' THEN 7500
    WHEN FirstName='Okan' THEN 9000
END;

SELECT COUNT(*) AS TOPLAM_OGRENCI FROM Students;
SELECT FirstName, LastName FROM Students;
SELECT TOP 10 FirstName, LastName, Salary FROM Instructors ORDER BY Salary DESC;
SELECT FirstName + ' ' + LastName AS TAM_AD FROM Instructors;
SELECT FirstName, LastName, Salary,
       CASE 
           WHEN Salary = (SELECT MAX(Salary) FROM Instructors) THEN 'EN YÜKSEK'
           WHEN Salary = (SELECT MIN(Salary) FROM Instructors) THEN 'EN DÜŞÜK'
       END AS MAAS_DURUMU
FROM Instructors
WHERE Salary = (SELECT MAX(Salary) FROM Instructors)
   OR Salary = (SELECT MIN(Salary) FROM Instructors);

SELECT FirstName, LastName, Salary
FROM Instructors
WHERE Salary >= 8000
ORDER BY Salary DESC;

SELECT * FROM Instructors WHERE LastName LIKE 'A%';
SELECT FirstName, LastName, Salary FROM Instructors WHERE Salary BETWEEN 5000 AND 10000 ORDER BY Salary;
SELECT FirstName, LastName, Salary FROM Instructors WHERE FirstName LIKE 'O%' AND Salary > 7000 ORDER BY Salary DESC;
SELECT UPPER(FirstName + ' ' + LastName) AS FULL_NAME FROM Students;
SELECT FirstName, UPPER(SUBSTRING(FirstName, 1, 3)) AS FIRST_3_LETTERS FROM Students;
SELECT FirstName, LastName, Salary, ROUND(Salary / 12, 2) AS MONTHLY_SALARY FROM Instructors;
SELECT FirstName, LEN(FirstName) - LEN(REPLACE(REPLACE(REPLACE(REPLACE(REPLACE(
UPPER(FirstName), 'A', ''), 'E', ''), 'I', ''), 'O', ''), 'U', '')) AS VOWEL_COUNT FROM Instructors ORDER BY VOWEL_COUNT DESC;

SELECT I.FirstName, I.LastName, C.CourseName
FROM Instructors I
JOIN CourseInstructors CI ON I.InstructorID = CI.InstructorID
JOIN Courses C ON CI.CourseID = C.CourseID
ORDER BY I.LastName, C.CourseName;

SELECT C.CourseName,
       COUNT(DISTINCT CI.InstructorID) AS INSTRUCTOR_COUNT,
       COUNT(CI.InstructorID) AS TOTAL_INSTRUCTORS
FROM Courses C
LEFT JOIN CourseInstructors CI ON C.CourseID = CI.CourseID
GROUP BY C.CourseName
ORDER BY INSTRUCTOR_COUNT DESC;

SELECT I.FirstName, I.LastName, I.Salary,
       (SELECT ROUND(AVG(Salary), 2) FROM Instructors) AS AVG_INSTRUCTOR_SALARY,
       STRING_AGG(C.CourseName, ', ') AS COURSES_TAUGHT
FROM Instructors I
LEFT JOIN CourseInstructors CI ON I.InstructorID = CI.InstructorID
LEFT JOIN Courses C ON CI.CourseID = C.CourseID
GROUP BY I.FirstName, I.LastName, I.Salary
ORDER BY I.LastName;

SELECT S.StudentID, S.FirstName + ' ' + S.LastName AS StudentName, COUNT(DISTINCT E.CourseID) AS CourseCount,
       STRING_AGG(C.CourseName, ', ') AS Courses
FROM Students S
JOIN Enrollments E ON S.StudentID = E.StudentID
JOIN Courses C ON E.CourseID = C.CourseID
GROUP BY S.StudentID, S.FirstName, S.LastName
HAVING COUNT(DISTINCT E.CourseID) >= 2
ORDER BY CourseCount DESC;

WITH GRADE_PERCENTILES AS (
    SELECT S.StudentID, S.FirstName, S.LastName, E.Grade,
           PERCENT_RANK() OVER (ORDER BY E.Grade DESC) AS GRADE_PERCENTILE
    FROM Students S
    JOIN Enrollments E ON S.StudentID = E.StudentID
),
TOP_10_PERCENT AS (
    SELECT * FROM GRADE_PERCENTILES
    WHERE GRADE_PERCENTILE <= 0.1
)
SELECT T.StudentID, T.FirstName + ' ' + T.LastName AS StudentName, T.Grade,
       STRING_AGG(C.CourseName, ', ') AS COURSES
FROM TOP_10_PERCENT T
JOIN Enrollments E ON T.StudentID = E.StudentID
JOIN Courses C ON E.CourseID = C.CourseID
GROUP BY T.StudentID, T.FirstName, T.LastName, T.Grade
ORDER BY T.Grade DESC;

SELECT FirstName, LastName, Salary,
       ROW_NUMBER() OVER (ORDER BY Salary DESC) AS Salary_Rank
FROM Instructors
ORDER BY Salary_Rank;

SELECT FirstName, LastName, Salary, 'HIGH EARNER' AS CATEGORY
FROM Instructors
WHERE Salary > 8500
UNION
SELECT FirstName, LastName, Salary, 'LOW EARNER' AS CATEGORY
FROM Instructors
WHERE Salary < 8000
ORDER BY Salary DESC;

SELECT S.FirstName, S.LastName, E.Grade, C.CourseName,
       MAX(E.Grade) OVER (PARTITION BY E.CourseID) AS MAX_COURSE_GRADE,
       MIN(E.Grade) OVER (PARTITION BY E.CourseID) AS MIN_COURSE_GRADE,
       ROUND(AVG(E.Grade) OVER (PARTITION BY E.CourseID), 2) AS AVG_COURSE_GRADE,
       E.Grade - AVG(E.Grade) OVER (PARTITION BY E.CourseID) AS DIFF_FROM_AVG
FROM Students S
JOIN Enrollments E ON S.StudentID = E.StudentID
JOIN Courses C ON E.CourseID = C.CourseID
WHERE E.Grade IS NOT NULL
ORDER BY C.CourseName, E.Grade DESC;

SELECT (SELECT COUNT(*) FROM Instructors) AS TOTAL_INSTRUCTORS,
       (SELECT COUNT(DISTINCT CI.InstructorID) FROM CourseInstructors CI) AS ACTIVE_INSTRUCTORS,
       (SELECT COUNT(*) FROM Courses) AS TOTAL_COURSES,
       FORMAT((SELECT SUM(Salary) FROM Instructors), 'N0') AS TOTAL_SALARY_COST,
       FORMAT((SELECT AVG(Salary) FROM Instructors), 'N2') AS AVERAGE_SALARY;

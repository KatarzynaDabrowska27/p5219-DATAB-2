# p5219-DATAB-2
**Schema (MySQL v5.7)**

    CREATE TABLE patients (
        patient_id INT PRIMARY KEY,
        name VARCHAR(255),
        age INT,
        gender CHAR(1)
    );
    INSERT INTO patients (patient_id, name, age, gender) VALUES
    (1, 'John Doe', 30, 'M'),
    (2, 'Jane Smith', 25, 'F'),
    (3, 'James Brown', 45, 'M'),
    (4, 'Emily Davis', 35, 'F'),
    (5, 'Michael Wilson', 28, 'M');
    CREATE TABLE tests (
        test_id INT PRIMARY KEY,
        patient_id INT,
        test_name VARCHAR(100),
        result DECIMAL(5, 2),
        test_date DATE,
        FOREIGN KEY (patient_id) REFERENCES patients(patient_id)
    );
    INSERT INTO tests (test_id, patient_id, test_name, result, test_date) VALUES
    (1, 1, 'Blood Sugar', 85.50, '2023-10-01'),
    (2, 2, 'Blood Sugar', 110.00, '2023-10-02'),
    (3, 3, 'Cholesterol', 190.00, '2023-10-03'),
    (4, 4, 'Blood Sugar', 95.00, '2023-10-04'),
    (5, 5, 'Cholesterol', 210.00, '2023-10-05'),
    (6, 1, 'Cholesterol', 180.00, '2023-10-06'),
    (7, 2, 'Vitamin D', 30.00, '2023-10-07'),
    (8, 3, 'Blood Sugar', 105.00, '2023-10-08'),
    (9, 4, 'Vitamin D', 25.00, '2023-10-09'),
    (10, 5, 'Blood Sugar', 92.00, '2023-10-10');
    

---

**Query #1**

    SELECT patients.name, tests.result, tests.test_date
    FROM patients
    INNER JOIN tests ON patients.patient_id = tests.patient_id
    WHERE tests.test_name = 'Blood Sugar'
    ORDER BY patients.name ASC;

| name           | result | test_date  |
| -------------- | ------ | ---------- |
| Emily Davis    | 95.0   | 2023-10-04 |
| James Brown    | 105.0  | 2023-10-08 |
| Jane Smith     | 110.0  | 2023-10-02 |
| John Doe       | 85.5   | 2023-10-01 |
| Michael Wilson | 92.0   | 2023-10-10 |

---
**Query #2**

    
    SELECT AVG(result) AS avg_blood_sugar
    FROM tests
    WHERE test_name = 'Blood Sugar';

| avg_blood_sugar |
| --------------- |
| 97.5            |

---
**Query #3**

    
    SELECT patients.name, tests.test_date
    FROM patients
    INNER JOIN tests ON patients.patient_id = tests.patient_id
    WHERE tests.test_name = 'Cholesterol'
    AND tests.result = (SELECT MAX(result) FROM tests WHERE test_name = 'Cholesterol');

| name           | test_date  |
| -------------- | ---------- |
| Michael Wilson | 2023-10-05 |

---
**Query #4**

    
    SELECT patients.name, COUNT(tests.test_id) AS total_tests
    FROM patients
    INNER JOIN tests ON patients.patient_id = tests.patient_id
    GROUP BY patients.patient_id, patients.name;

| name           | total_tests |
| -------------- | ----------- |
| John Doe       | 2           |
| Jane Smith     | 2           |
| James Brown    | 2           |
| Emily Davis    | 2           |
| Michael Wilson | 2           |

---
**Query #5**

    
    SELECT
        patients.name,
        tests.test_name,
        CASE
            WHEN tests.test_name = 'Blood Sugar' AND tests.result < 100 THEN 'Normalny'
            WHEN tests.test_name = 'Blood Sugar' AND tests.result >= 100 THEN 'Wysoki'
            WHEN tests.test_name = 'Cholesterol' AND tests.result < 200 THEN 'Normalny'
            WHEN tests.test_name = 'Cholesterol' AND tests.result >= 200 THEN 'Wysoki'
            ELSE 'Brak danych dla tego testu'
        END AS result_category
    FROM patients
    INNER JOIN tests ON patients.patient_id = tests.patient_id;

| name           | test_name   | result_category            |
| -------------- | ----------- | -------------------------- |
| John Doe       | Blood Sugar | Normalny                   |
| Jane Smith     | Blood Sugar | Wysoki                     |
| James Brown    | Cholesterol | Normalny                   |
| Emily Davis    | Blood Sugar | Normalny                   |
| Michael Wilson | Cholesterol | Wysoki                     |
| John Doe       | Cholesterol | Normalny                   |
| Jane Smith     | Vitamin D   | Brak danych dla tego testu |
| James Brown    | Blood Sugar | Wysoki                     |
| Emily Davis    | Vitamin D   | Brak danych dla tego testu |
| Michael Wilson | Blood Sugar | Normalny                   |

---
**Query #6**

    
    SELECT patients.name
    FROM patients
    INNER JOIN tests ON patients.patient_id = tests.patient_id
    WHERE tests.test_name IN ('Blood Sugar', 'Vitamin D')
    GROUP BY patients.patient_id, patients.name
    HAVING COUNT(DISTINCT tests.test_name) = 2;

| name        |
| ----------- |
| Jane Smith  |
| Emily Davis |

---

[View on DB Fiddle](https://www.db-fiddle.com/f/xh6cAsAd3uT8pt6vN6iaEi/0)

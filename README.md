# pd5417-DATAB-2

## Opis projektu

Celem zadania było praktyczne wykorzystanie zaawansowanych zapytań SQL, relacji między tabelami oraz operacji agregujących. W ramach projektu utworzono dwie powiązane tabele (`patients` oraz `tests`), zaimportowano dane testowe, a następnie wykonano zapytania wykorzystujące JOIN, funkcje agregujące, podzapytania, grupowanie danych oraz instrukcję CASE.

---

# Definicja tabel i dane testowe

## Tabela patients

```sql
CREATE TABLE patients (
    patient_id INT PRIMARY KEY,
    name VARCHAR(255),
    age INT,
    gender CHAR(1)
);

INSERT INTO patients (patient_id, name, age, gender)
VALUES
(1, 'John Doe', 30, 'M'),
(2, 'Jane Smith', 28, 'F'),
(3, 'Michael Brown', 45, 'M'),
(4, 'Emily Davis', 35, 'F'),
(5, 'David Wilson', 50, 'M'),
(6, 'Sarah Johnson', 40, 'F'),
(7, 'Robert Miller', 60, 'M');
```

## Tabela tests

```sql
CREATE TABLE tests (
    test_id INT PRIMARY KEY,
    patient_id INT,
    test_name VARCHAR(100),
    result DECIMAL(10,2),
    test_date DATE,
    FOREIGN KEY (patient_id) REFERENCES patients(patient_id)
);

INSERT INTO tests (test_id, patient_id, test_name, result, test_date)
VALUES
(1, 1, 'Blood Sugar', 85.50, '2023-10-01'),
(2, 1, 'Cholesterol', 200.00, '2023-10-03'),
(3, 2, 'Blood Sugar', 95.00, '2023-10-02'),
(4, 3, 'Cholesterol', 180.00, '2023-10-04'),
(5, 4, 'Blood Sugar', 120.00, '2023-10-05'),
(6, 5, 'Cholesterol', 210.00, '2023-10-06'),
(7, 5, 'Blood Sugar', 98.00, '2023-10-07'),
(8, 6, 'Cholesterol', 190.00, '2023-10-08'),
(9, 6, 'Blood Sugar', 110.00, '2023-10-09'),
(10, 7, 'Blood Sugar', 92.00, '2023-10-10'),
(11, 7, 'Cholesterol', 170.00, '2023-10-11'),
(12, 1, 'Vitamin D', 30.00, '2023-10-12'),
(13, 3, 'Vitamin D', 28.00, '2023-10-13'),
(14, 5, 'Blood Sugar', 105.00, '2023-10-14'),
(15, 2, 'Cholesterol', 190.00, '2023-10-15');
```

---

# Wyniki zapytań SQL

## 1. Wyniki badań Blood Sugar wraz z nazwą pacjenta i datą badania

```sql
SELECT p.name, t.result, t.test_date
FROM patients p
INNER JOIN tests t ON p.patient_id = t.patient_id
WHERE t.test_name = 'Blood Sugar'
ORDER BY p.name;
```

| name          | result | test_date  |
| ------------- | ------ | ---------- |
| David Wilson  | 105.0  | 2023-10-14 |
| David Wilson  | 98.0   | 2023-10-07 |
| Emily Davis   | 120.0  | 2023-10-05 |
| Jane Smith    | 95.0   | 2023-10-02 |
| John Doe      | 85.5   | 2023-10-01 |
| Robert Miller | 92.0   | 2023-10-10 |
| Sarah Johnson | 110.0  | 2023-10-09 |

---

## 2. Średni wynik badania Blood Sugar

```sql
SELECT AVG(result) AS avg_blood_sugar
FROM tests
WHERE test_name = 'Blood Sugar';
```

| avg_blood_sugar |
| --------------- |
| 100.785714      |

---

## 3. Pacjent z najwyższym wynikiem badania Cholesterol

```sql
SELECT p.name, t.test_date, t.result
FROM patients p
INNER JOIN tests t ON p.patient_id = t.patient_id
WHERE t.test_name = 'Cholesterol'
AND t.result = (
    SELECT MAX(result)
    FROM tests
    WHERE test_name = 'Cholesterol'
);
```

| name         | test_date  | result |
| ------------ | ---------- | ------ |
| David Wilson | 2023-10-06 | 210.0  |

---

## 4. Liczba wykonanych badań dla każdego typu testu

```sql
SELECT test_name, COUNT(*) AS number_of_tests
FROM tests
GROUP BY test_name;
```

| test_name   | number_of_tests |
| ----------- | --------------- |
| Blood Sugar | 7               |
| Cholesterol | 6               |
| Vitamin D   | 2               |

---

## 5. Pacjenci posiadający więcej niż dwa badania

```sql
SELECT p.name, COUNT(t.test_id) AS number_of_tests
FROM patients p
INNER JOIN tests t ON p.patient_id = t.patient_id
GROUP BY p.patient_id, p.name
HAVING COUNT(t.test_id) > 2;
```

| name         | number_of_tests |
| ------------ | --------------- |
| John Doe     | 3               |
| David Wilson | 3               |

---

## 6. Klasyfikacja wyników badań przy użyciu instrukcji CASE

```sql
SELECT
    p.name,
    t.test_name,
    t.result,
    CASE
        WHEN t.test_name = 'Blood Sugar' AND t.result > 100 THEN 'High'
        WHEN t.test_name = 'Blood Sugar' AND t.result <= 100 THEN 'Normal'
        WHEN t.test_name = 'Cholesterol' AND t.result > 200 THEN 'High'
        WHEN t.test_name = 'Cholesterol' AND t.result <= 200 THEN 'Normal'
        ELSE 'Not Evaluated'
    END AS status
FROM patients p
INNER JOIN tests t ON p.patient_id = t.patient_id
ORDER BY p.name;
```

| name          | test_name   | result | status        |
| ------------- | ----------- | ------ | ------------- |
| David Wilson  | Cholesterol | 210.0  | High          |
| David Wilson  | Blood Sugar | 98.0   | Normal        |
| David Wilson  | Blood Sugar | 105.0  | High          |
| Emily Davis   | Blood Sugar | 120.0  | High          |
| Jane Smith    | Blood Sugar | 95.0   | Normal        |
| Jane Smith    | Cholesterol | 190.0  | Normal        |
| John Doe      | Blood Sugar | 85.5   | Normal        |
| John Doe      | Cholesterol | 200.0  | Normal        |
| John Doe      | Vitamin D   | 30.0   | Not Evaluated |
| Michael Brown | Cholesterol | 180.0  | Normal        |
| Michael Brown | Vitamin D   | 28.0   | Not Evaluated |
| Robert Miller | Blood Sugar | 92.0   | Normal        |
| Robert Miller | Cholesterol | 170.0  | Normal        |
| Sarah Johnson | Cholesterol | 190.0  | Normal        |
| Sarah Johnson | Blood Sugar | 110.0  | High          |

---

Autor: Zbigniew Lazar

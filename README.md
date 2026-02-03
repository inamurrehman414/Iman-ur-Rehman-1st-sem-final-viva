# Biomedical Data Management using SQLite in Python

## Project Overview

This project is developed for the **Final Viva Voce -- Applications of
ICT**.\
It demonstrates the design and implementation of a simple relational
database for a small-scale biomedical research study using **SQLite**
and **Python**.

The database manages patient information, clinical visits, and
biological samples while applying **data security techniques** such as
hashing and encryption.

------------------------------------------------------------------------

## Objectives

-   Design a relational database using SQLite
-   Implement CRUD (Create, Read, Update, Delete) operations
-   Apply data integrity using primary keys, foreign keys, and
    constraints
-   Protect sensitive data using hashing and encryption
-   Demonstrate JOIN queries and cascading delete

------------------------------------------------------------------------

## Database Structure

### 1. Patients Table

Stores basic patient information.

-   patient_id (Primary Key)
-   full_name_hash (Hashed for privacy)
-   age (18--90)
-   gender (Male, Female, Other)
-   enrollment_date

### 2. Clinical_Visits Table

Stores follow-up clinical visit data.

-   visit_id (Primary Key)
-   patient_id (Foreign Key)
-   visit_date
-   systolic_bp
-   diastolic_bp
-   blood_glucose_mmol_L
-   notes (Encrypted)
-   ON DELETE CASCADE applied

### 3. Samples Table

Tracks biological samples.

-   sample_id (Primary Key)
-   patient_id (Foreign Key)
-   collection_date
-   sample_type (Blood, Serum, Plasma, Urine)
-   storage_location
-   ON DELETE CASCADE applied

------------------------------------------------------------------------

## Security Measures

-   **Hashing (SHA-256):**\
    Used to protect sensitive patient identity data. Hashing is
    irreversible.

-   **Encryption (Fernet -- AES based):**\
    Used for clinical notes to allow secure but reversible access.

------------------------------------------------------------------------

## Technologies Used

-   Python 3
-   SQLite (sqlite3 module)
-   hashlib (for hashing)
-   cryptography (for encryption)

------------------------------------------------------------------------

## How to Run the Project

1.  Install required library:

    ``` bash
    pip install cryptography
    ```

2.  Run the Python script:

    ``` bash
    python main.py
    ```

3.  The database file `biomed_study.db` will be created automatically.

------------------------------------------------------------------------

## Features Demonstrated

-   Database creation
-   Insert sample data
-   SELECT queries (simple & JOIN)
-   UPDATE operation
-   DELETE operation with cascading effect
-   Secure handling of sensitive data

------------------------------------------------------------------------

## Author

Final Viva Submission -- Biomedical SQLite Database

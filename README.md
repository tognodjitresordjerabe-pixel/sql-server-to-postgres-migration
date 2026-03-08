# Preface 

This project is about migrating entreprise from server into postres. 

we'll be using 
- SQL
- Python 
- Jupyter  noteboot


# pseudocode

# High-level

1. Audit the data in SQL server (before migration)
2. Extract data from SQL server (SSMS)
3. Transform the data
4. Load the data in postgres
5. validate the data (after migration)
6. Generate a validation report


# low-level
- create a .env file
- load env variables
- connect to SQL server (pyodbc)
- connect to postgres (psycopg2)
- Audit the data
- For each table
- Get row count
- Extract all rows
- Transform the columns name to lowercasae
- convert the data types
- Creat tables into postgres
- Run post-data migration checks
- Generate validation report



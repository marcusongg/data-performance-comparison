## Project overview
This repository contains the scripts for an experimental comparison of Oracle Database and MongoDB using the UCI *Predict Students' Dropout and Academic Success* dataset.

The experiment compares four data operations: insertion, retrieval, updating and deletion. Each scenario was repeated five times and average execution time was used for comparison.

## Dataset
- Dataset: Predict students' dropout and academic success
- Records: 4,424
- Dataset source: https://archive.ics.uci.edu/dataset/697/predict+students+dropout+and+academic+success

## Repository contents
- `oracle_script/`: Oracle SQL setup and CRUD examples.
- `mongodb_script/`: MongoDB shell setup and CRUD examples.

## Important setup notes
1. Import the same 4,424-row CSV dataset into Oracle APEX and MongoDB Compass.
2. The example scripts assume the table and collection are named `STUDENTS_TEST`.
3. The scripts use the dataset field names `Target` and `Scholarship holder`. If your imported Oracle column names or MongoDB field names differ, update the identifiers to match your actual import.
4. Create a backup before running insertion, update or deletion tests. These operations change data.
5. The Oracle and MongoDB scripts are reference scripts for documenting/repeating the experiment. The timing method used in your report may differ from the simple execution commands shown here.

## Database environments
- Oracle Database accessed through Oracle APEX SQL Commands.
- MongoDB Community Edition accessed through MongoDB Compass / MongoDB Shell.

## Reproducibility note
The two systems were tested in different environments (Oracle APEX and a local MongoDB installation). Therefore, the measured times should be interpreted as results from this experiment.
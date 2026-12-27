# Task 2: Data File Parser Package and CLI

## Tea Leaf Analyzer

A Python-based data file parser developed to process KL-3 tea leaf export files for the Devamalai Small Tea Growers' Co-operative.

## 1. Project Overview

The Tea Leaf Analyzer reads tea leaf delivery records from multiple KL-3 export files. It processes the files, counts their lines, checks records against selected validation rules, and separates valid records from broken records. The results are saved in two CSV files for easy review.

## 2. Technologies Used

- Python 3
- CSV module
- File handling
- Loops and conditional statements

## 3. Project Files

- `Exports/` – Contains the 32 KL-3 export files.
- `read_one.py` – Reads and displays the contents of one export file and splits a record into fields.
- `read_all.py` – Reads all 32 export files and counts their lines.
- `find_broken.py` – Checks records against the selected validation rules and generates the CSV results.
- `good_lines.csv` – Contains accepted records.
- `broken_lines.csv` – Contains rejected records with their reasons.

## 4. How to Run the Project

1. Install Python 3.
2. Open the project folder in Visual Studio Code.
3. Open the integrated terminal.
4. Run the following commands:

```bash
python read_one.py
```

To read all export files:

```bash
python read_all.py
```

To validate records and generate the CSV files:

```bash
python find_broken.py
```

## 5. Validation Rules

The program checks the following three selected rules:

1. **Field Count:** A valid record must contain exactly 9 fields.
2. **Checksum:** The checksum must match the calculated checksum of the record.
3. **Quantity Format:** The quantity must be a valid decimal number.

Broken records are identified with their corresponding rejection reasons.

## 6. Project Results

- Total export files processed: 32
- Total records checked: 1,799
- Good records: 1,784
- Broken records: 15

## 7. Output Files

The program generates two CSV files:

- `good_lines.csv` – Stores valid records with their filenames and line numbers.
- `broken_lines.csv` – Stores invalid records with filenames, line numbers, original text and rejection reasons.

## 8. Program Explanation

The Tea Leaf Analyzer is a Python-based data file parser designed to process KL-3 tea leaf export files. It reads multiple export files from the Exports folder using a loop. The program counts the lines in each file and checks records against three selected validation rules. It identifies broken records and records the corresponding rejection reasons. Valid and rejected records are stored separately in two CSV files. The program can be started from the terminal using Python commands. This helps reduce manual checking and makes the tea leaf delivery data easier to review.

## 9. Conclusion

The project demonstrates Python file handling, loops, string processing, validation, exception handling and CSV generation. It provides a simple way to identify valid and invalid tea leaf delivery records.

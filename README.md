# Marksheet1 (`Marksheet1.xlsx`)

A lightweight Excel workbook for tracking student exam scores across core subjects and automatically calculating total marks.

## Overview

This workbook contains a single worksheet (`Sheet1`) structured to record individual student grades for **English**, **Math**, and **Science**, along with an automated **Total** column.

## File Structure

### Worksheet: `Sheet1`

| Column | Header | Data Type | Description |
| :--- | :--- | :--- | :--- |
| **A** | `Roll No` | Integer | Unique student roll number |
| **B** | `Student Name` | Text | Name of the student |
| **C** | `English` | Number | Marks obtained in English |
| **D** | `Math` | Number | Marks obtained in Math |
| **E** | `Science` | Number | Marks obtained in Science |
| **F** | `Total` | Formula | Sum of subject marks (`=C{row}+D{row}+E{row}`) |

## Sample Data

| Roll No | Student Name | English | Math | Science | Total |
| :---: | :--- | :---: | :---: | :---: | :---: |
| 1 | Ajith | 88 | 92 | 85 | 265 |
| 2 | Ramya | 64 | 58 | 71 | 193 |
| 3 | Saranya | 42 | 35 | 49 | 126 |
| 4 | Vishnu | 95 | 90 | 94 | 279 |
| 5 | Sarath | 73 | 78 | 66 | 217 |

## Usage

1. **Open the Workbook:** Open `Marksheet.xlsx` in Microsoft Excel, LibreOffice Calc, or Google Sheets.
2. **Add or Edit Records:** Enter student details and subject marks in columns `A` through `E`.
3. **Auto-Calculate Totals:** Drag the formula in column `F` (`=C2+D2+E2`) down to automatically compute totals for newly added rows.

## Requirements

* Microsoft Excel (`.xlsx` compatible), LibreOffice Calc, or Google Sheets.
* For programmatic access in Python: `openpyxl` or `pandas`.

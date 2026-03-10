# Madhyamik-result-tracker

# Madhyamik Result Tracker

An Excel workbook I built to store and look up Madhyamik (WBBSE Class 10) 
exam results for 200 students across multiple schools.

## What it does

**Sheet2** is the main database. Each row is one student — their index 
number, roll, name, guardian's name, school, marks in every subject 
(plus practicals), and a calculated total.

**Sheet1** is a lookup sheet. You type an index number, and it pulls 
up that student's record using VLOOKUP and INDEX. No scrolling through 200 rows.

## Subjects in the data

First Language, Second Language, Mathematics, Physical Science, 
Life Science, History, Geography, and one Optional subject — 
theory and practical marks both recorded separately.

## Columns in Sheet2

Index No | Roll No | Name | Guardian | School | FL | SL | MATH | 
Phy Sc | Li Sc | History | GEO | Opt | (practicals for each) | Total

Totals auto-calculate using SUM across all subject and practical columns.

## Tools used

Microsoft Excel — structured tables, VLOOKUP, INDEX, SUM.

## About

Built by Protyush, BSc Economics Honours student at Serampore College, 
as part of learning data management and Excel.

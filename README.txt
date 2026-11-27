EDUCATION AND STUDENT ANALYTICS SYSTEM — POWER BI PROJECT PACKAGE
====================================================================

This package was prepared from the supplied Excel workbook:
Original_Excel_Workbook.xlsx

SOURCE DATA ROW COUNTS
----------------------
- Students: 240
- Attendance: 240
- Faculty: 30
- Placements: 150
- Courses: 25

WHAT IS INCLUDED
----------------
01_Data/
  - students.csv
  - attendance.csv
  - faculty.csv
  - placements.csv
  - courses.csv

02_PowerBI_Assets/
  - Education_Analytics_Theme.json
  - Measures.dax
  - Power_Query_Queries.txt

03_Documentation/
  - PowerBI_Setup_and_Layout_Guide.txt

Original_Excel_Workbook.xlsx
  - Unmodified copy of the supplied workbook for reference.

IMPORTANT ACCURACY NOTES
------------------------
1. These are demonstration/sample records from the source workbook, not verified
   institutional records.
2. The source Placements table contains PlacementID and Student Name but no
   StudentID. Do not create a relationship to Students by guessing names.
3. Attendance is a single summary row per student in the source file.
4. Percent columns are stored as decimal fractions (e.g. 0.82 = 82%).
5. The source file has data for all five data areas. The empty MySQL tables are
   not used by this Power BI package.
6. This is a Power BI-ready source package, not a native PBIX file. Power BI
   Desktop must create/save the PBIX on your computer; this environment cannot
   execute Power BI Desktop or certify a PBIX render.

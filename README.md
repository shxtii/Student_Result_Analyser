Student Result Analyzer

A simple command-line tool to store student marks, calculate totals and percentages, assign grades, and generate class-level summaries using pure Python.

---

1. Overview

This project records multiple students’ marks for multiple subjects and automatically computes:

Total marks

Maximum marks

Percentage

Grades

Class topper & average


Data is saved in JSON and can be exported to CSV.


---

2. Features

Add student with unlimited subjects

Auto calculation of percentage & grade

View all students

View specific student by ID

Class summary (topper + average)

CSV export

JSON-based offline storage



---

3. Tech Stack

Python 3.x

JSON

CSV

CLI (no external libraries)



---

4. Folder Structure

student_result_analyzer/
│── main.py
│── add_student.py
│── view_results.py
│── analyzer.py
│── storage.py
│── utils.py
│── students.json
│── sample_data.json
│── README.md


---

5. How to Run

git clone <your-repo-url>
cd student_result_analyzer
python main.py


---

6. How to Use

1 → Add Student
Enter name → subjects → marks → max marks

2 → View All Students
Shows full results with percentages

3 → View Student by ID

4 → Class Summary
Topper + average

5 → Export to CSV


---

7. Functional Requirements

Add & store student data

Multi-subject support

Generate percentage & grade

Search by ID

CSV export



---

8. Future Enhancements

Edit/delete student

Search by name

GUI version

Graphs & charts


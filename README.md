# 🎓 Student Management System

A simple student management system with a browser-based dashboard and a Java console version. Add, search, edit, and delete students, track marks, and see grade distribution at a glance.

![Dashboard](docs/screenshot-dashboard.png)

> Add a screenshot to a `docs/` folder and update the link above, or delete this line.

## ✨ Features

- **Dashboard** with total students, average marks, top performer, and recent students
- **Student list** with search and course filter
- **Add, edit, and delete** students
- **Validation** for ID, name, email, phone (10 digits), course, and marks (0–100)
- **Automatic grades**: A (90+), B (75–89), C (60–74), D (40–59), F (below 40)
- **Grades page** showing how many students fall into each grade
- **Data saved** automatically (browser storage for the web version, CSV file for the Java version)

## 📁 Project structure

```
student-management-system/
├── StudentManagementSystem.html   # Web app (open in a browser)
├── StudentManagementSystem.java   # Java console app (single file)
└── README.md
```

## 🌐 Run the web app

No installation needed.

1. Download or clone this repository.
2. Open `StudentManagementSystem.html` in Chrome, Edge, or Firefox.

Data is stored in your browser's local storage, so it stays on that browser and computer. Clearing browser data will erase it.

## ☕ Run the Java app

Requirements: **Java 11 or later**

```bash
java StudentManagementSystem.java
```

Data is saved to `students.csv` in the folder where you run the command.

**Menu options:**

| Option | Action |
|--------|--------|
| 1 | Add student |
| 2 | Update student |
| 3 | Delete student |
| 4 | View student |
| 5 | List all students |
| 6 | Search by name |
| 0 | Exit |

## 🧮 Grading scale

| Marks  | Grade |
|--------|-------|
| 90–100 | A     |
| 75–89  | B     |
| 60–74  | C     |
| 40–59  | D     |
| 0–39   | F     |

## 🛣️ Roadmap

- [ ] Connect the Java app to MySQL using JDBC
- [ ] Add JUnit tests for the service layer
- [ ] Add login for admins
- [ ] Track attendance
- [ ] Export data to Excel or PDF

## 🧰 Built with

- HTML, CSS, and JavaScript (web app)
- Java (console app)

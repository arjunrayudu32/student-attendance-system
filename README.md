# student-attendance-system
my first mini project
**
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Student Attendance System</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <header>
        <h1>Student Attendance System</h1>
        <p>Manage student attendance easily</p>
    </header>

    <main class="container">

        <section class="summary">
            <div class="card">
                <h3>Total Students</h3>
                <p id="totalStudents">0</p>
            </div>
            <div class="card">
                <h3>Present Today</h3>
                <p id="presentCount">0</p>
            </div>
            <div class="card">
                <h3>Absent Today</h3>
                <p id="absentCount">0</p>
            </div>
        </section>

        <section class="panel">
            <h2>Add New Student</h2>

            <div class="add-form">
                <input type="text" id="studentName"
                    placeholder="Enter student name">
                <input type="text" id="rollNumber"
                    placeholder="Enter roll number">
                <button onclick="addStudent()">Add Student</button>
            </div>
        </section>

        <section class="panel">
            <div class="attendance-heading">
                <h2>Attendance Records</h2>
                <input type="date" id="attendanceDate">
            </div>

            <div class="table-wrapper">
                <table>
                    <thead>
                        <tr>
                            <th>Roll No.</th>
                            <th>Student Name</th>
                            <th>Status</th>
                            <th>Attendance %</th>
                            <th>Action</th>
                        </tr>
                    </thead>
                    <tbody id="studentTable">
                    </tbody>
                </table>
            </div>
        </section>

    </main>

    <footer>
        <p>Student Attendance Management System | Mini Project</p>
    </footer>

    <script src="script.js"></script>
</body>
</html>
**

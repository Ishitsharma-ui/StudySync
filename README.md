<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>FocusFlow - Student Productivity Tracker</title>
    <link rel="stylesheet" href="style.css">
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
</head>
<body>

    <div class="container">

        <header>
            <h1>StudySync</h1>
            <button id="themeToggle">🌙</button>
        </header>

        <section class="greeting-card">
            <h2 id="greeting">Welcome Back!</h2>
            <p id="date"></p>
        </section>

        <section class="card timer-card">
            <h2>Productivity Timer</h2>
            <div class="timer" id="timer">00:00</div>

            <div class="timer-buttons">
                <button id="startBtn">Start</button>
                <button id="pauseBtn">Pause</button>
                <button id="resetBtn">Reset</button>
            </div>
        </section>

        <section class="card">
            <h2>Daily Goals</h2>
            <input type="number" id="goalInput" placeholder="Study goal in hours">
            <button id="saveGoal">Save Goal</button>

            <div class="progress-container">
                <div class="progress-bar" id="progressBar"></div>
            </div>

            <p id="goalText">0 / 0 Hours Completed</p>
        </section>

        <section class="card">
            <h2>To-Do List</h2>

            <div class="todo-input">
                <input type="text" id="taskInput" placeholder="Enter a task">
                <button id="addTask">Add</button>
            </div>

            <ul id="taskList"></ul>
        </section>

        <section class="card analytics-card">
            <h2>Study Analytics</h2>
            <canvas id="studyChart"></canvas>
        </section>

        <section class="card quote-card">
            <h2>Motivation</h2>
            <p id="quote">Late nights build future wins.</p>
        </section>

    </div>

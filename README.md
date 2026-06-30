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


Style.css


* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: Arial, sans-serif;
}

body {
    background: #000103;
    color: white;
    min-height: 100vh;
    transition: 0.3s;
}

.container {
    width: 90%;
    max-width: 1000px;
    margin: auto;
    padding: 20px 0;
}

header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 20px;
}

header h1 {
    color: #6366f1;
}

header button {
    padding: 10px 15px;
    border: none;
    border-radius: 10px;
    cursor: pointer;
    background: #6366f1;
    color: white;
}

.card {
    background: #1e293b;
    padding: 20px;
    border-radius: 20px;
    margin-bottom: 20px;
}

.greeting-card {
    margin-bottom: 20px;
}

.timer {
    font-size: 4rem;
    text-align: center;
    margin: 20px 0;
}

.timer-buttons {
    display: flex;
    justify-content: center;
    gap: 10px;
}

.timer-buttons button,
#addTask,
#saveGoal {
    padding: 10px 20px;
    border: none;
    border-radius: 10px;
    cursor: pointer;
    background: #6366f1;
    color: white;
}

.todo-input {
    display: flex;
    gap: 10px;
    margin: 15px 0;
}

.todo-input input,
#goalInput {
    flex: 1;
    padding: 10px;
    border-radius: 10px;
    border: none;
}

ul {
    list-style: none;
}

li {
    background: #334155;
    margin-bottom: 10px;
    padding: 10px;
    border-radius: 10px;
    display: flex;
    justify-content: space-between;
    align-items: center;
}

.completed {
    text-decoration: line-through;
    opacity: 0.6;
}

.delete-btn {
    background: crimson;
    border: none;
    color: white;
    padding: 6px 10px;
    border-radius: 8px;
    cursor: pointer;
}

.progress-container {
    width: 100%;
    background: #334155;
    border-radius: 20px;
    margin-top: 15px;
    overflow: hidden;
}

.progress-bar {
    height: 20px;
    width: 0%;
    background: #6366f1;
}

.light-mode {
    background: #f1f5f9;
    color: black;
}

.light-mode .card {
    background: white;
    color: black;
}

.light-mode li {
    background: #e2e8f0;
}

@media (max-width: 768px) {
    .timer {
        font-size: 3rem;
    }

}


Script.js

// Greeting and Date
const greeting = document.getElementById("greeting");
const dateElement = document.getElementById("date");

const today = new Date();

dateElement.innerText = today.toDateString();

const hour = today.getHours();

if (hour < 12) {
    greeting.innerText = "Good Morning ☀️";
} else if (hour < 18) {
    greeting.innerText = "Good Afternoon 🌤️";
} else {
    greeting.innerText = "Good Evening 🌙";
}

// Pomodoro Timer
let timer;
let timeLeft = 1500;
let isRunning = false;

const timerDisplay = document.getElementById("timer");
const startBtn = document.getElementById("startBtn");
const pauseBtn = document.getElementById("pauseBtn");
const resetBtn = document.getElementById("resetBtn");

function updateTimer() {
    const minutes = Math.floor(timeLeft / 60);
    const seconds = timeLeft % 60;

    timerDisplay.innerText = `${String(minutes).padStart(2, "0")}:${String(seconds).padStart(2, "0")}`;
}

startBtn.addEventListener("click", () => {
    if (!isRunning) {
        isRunning = true;

        timer = setInterval(() => {
            if (timeLeft > 0) {
                timeLeft--;
                updateTimer();
            } else {
                clearInterval(timer);
                alert("Pomodoro Session Complete!");
                isRunning = false;
            }
        }, 1000);
    }
});

pauseBtn.addEventListener("click", () => {
    clearInterval(timer);
    isRunning = false;
});

resetBtn.addEventListener("click", () => {
    clearInterval(timer);
    isRunning = false;
    timeLeft = 1500;
    updateTimer();
});

updateTimer();

// To-Do List
const taskInput = document.getElementById("taskInput");
const addTaskBtn = document.getElementById("addTask");
const taskList = document.getElementById("taskList");

let tasks = JSON.parse(localStorage.getItem("tasks")) || [];

function saveTasks() {
    localStorage.setItem("tasks", JSON.stringify(tasks));
}

function renderTasks() {
    taskList.innerHTML = "";

    tasks.forEach((task, index) => {
        const li = document.createElement("li");

        li.innerHTML = `
            <span class="${task.completed ? "completed" : ""}">
                ${task.text}
            </span>
            <div>
                <button onclick="toggleTask(${index})">✔</button>
                <button class="delete-btn" onclick="deleteTask(${index})">X</button>
            </div>
        `;

        taskList.appendChild(li);
    });
}

function toggleTask(index) {
    tasks[index].completed = !tasks[index].completed;
    saveTasks();
    renderTasks();
}

function deleteTask(index) {
    tasks.splice(index, 1);
    saveTasks();
    renderTasks();
}

addTaskBtn.addEventListener("click", () => {
    const taskText = taskInput.value.trim();

    if (taskText !== "") {
        tasks.push({
            text: taskText,
            completed: false
        });

        saveTasks();
        renderTasks();
        taskInput.value = "";
    }
});

renderTasks();

// Dark Mode
const themeToggle = document.getElementById("themeToggle");

themeToggle.addEventListener("click", () => {
    document.body.classList.toggle("light-mode");
});

// Daily Goals
const goalInput = document.getElementById("goalInput");
const saveGoalBtn = document.getElementById("saveGoal");
const progressBar = document.getElementById("progressBar");
const goalText = document.getElementById("goalText");

let studyGoal = localStorage.getItem("studyGoal") || 5;
let completedHours = localStorage.getItem("completedHours") || 2;

function updateGoalUI() {
    const percentage = (completedHours / studyGoal) * 100;

    progressBar.style.width = `${percentage}%`;
    goalText.innerText = `${completedHours} / ${studyGoal} Hours Completed`;
}

saveGoalBtn.addEventListener("click", () => {
    studyGoal = goalInput.value;

    localStorage.setItem("studyGoal", studyGoal);

    updateGoalUI();
});

updateGoalUI();

// Analytics Chart
const ctx = document.getElementById('studyChart');

new Chart(ctx, {
    type: 'bar',
    data: {
        labels: ['Mon', 'Tue', 'Wed', 'Thu', 'Fri', 'Sat', 'Sun'],
        datasets: [{
            label: 'Study Hours',
            data: [2, 4, 3, 5, 6, 4, 7],
            borderWidth: 1
        }]
    },
    options: {
        responsive: true,
        scales: {
            y: {
                beginAtZero: true
            }
        }
    }
});


if you need the code file i can even give you 
```













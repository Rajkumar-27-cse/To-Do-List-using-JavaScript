# Ex03 To-Do List using JavaScript
## Date: 11.8.26

## AIM
To create a Portfolio using HTML and CSS.

## ALGORITHM
### STEP 1
Create an HTML file (index.html)

### STEP 2
Create a CSS file (style.css)

### STEP 3
Include a navigation bar with links to different sections.

### STEP 4
Add structured sections for introduction, about, projects, and contact details.

### STEP 5
Define global styles for fonts, colors, and layout.

### STEP 6
Style the header, navigation bar, and sections.

### STEP 7
Use Flexbox or CSS Grid for layout design.

### STEP 8
Add hover effects and transitions for interactivity.

### STEP 9
Add Images and Media.

### STEP 10
Use optimized images for a professional look.

### STEP 11
Open the HTML file in a browser to check layout and functionality.

### STEP 12
Fix styling issues and refine content placement.

### STEP 13
Deploy the Portfolio.

### STEP 14
Upload to GitHub Pages for free hosting.

## PROGRAM
index.html

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Todo Application</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

<div class="container">
    <h1>📝 Todo Application</h1>

    <div class="input-box">
        <input type="text" id="taskInput" placeholder="Enter a task">
        <button onclick="addTask()">Add</button>
    </div>

    <input type="text" id="search" placeholder="Search task..." onkeyup="displayTasks()">

    <div class="filters">
        <button onclick="filter='all';displayTasks()">All</button>
        <button onclick="filter='active';displayTasks()">Active</button>
        <button onclick="filter='completed';displayTasks()">Completed</button>
    </div>

    <ul id="taskList"></ul>

    <div class="bottom">
        <span id="count">0 Tasks</span>
        <button onclick="clearCompleted()">Clear Completed</button>
    </div>

</div>

<script src="script.js"></script>

</body>
</html>
```
stlye.css

```
body{
    margin:0;
    font-family:Arial,Helvetica,sans-serif;
    background:#74ebd5;
    background:linear-gradient(to right,#74ebd5,#ACB6E5);
}

.container{
    width:450px;
    margin:40px auto;
    background:white;
    padding:20px;
    border-radius:10px;
    box-shadow:0 0 10px gray;
}

h1{
    text-align:center;
}

.input-box{
    display:flex;
    gap:10px;
}

input{
    flex:1;
    padding:10px;
    font-size:16px;
}

button{
    padding:10px 15px;
    cursor:pointer;
    border:none;
    background:#007bff;
    color:white;
    border-radius:5px;
}

button:hover{
    background:#0056b3;
}

.filters{
    display:flex;
    justify-content:space-between;
    margin:15px 0;
}

ul{
    list-style:none;
    padding:0;
}

li{
    display:flex;
    justify-content:space-between;
    align-items:center;
    padding:10px;
    margin:8px 0;
    background:#f3f3f3;
    border-radius:5px;
}

.completed{
    text-decoration:line-through;
    color:gray;
}

.actions button{
    margin-left:5px;
}

.bottom{
    display:flex;
    justify-content:space-between;
    margin-top:15px;
}
```
script.js
```
let tasks = [];
let filter = "all";

function addTask() {
    let input = document.getElementById("taskInput");
    let text = input.value.trim();

    if (text === "") {
        alert("Enter a task");
        return;
    }

    tasks.push({
        text: text,
        completed: false
    });

    input.value = "";
    displayTasks();
}

function displayTasks() {

    let list = document.getElementById("taskList");
    let search = document.getElementById("search").value.toLowerCase();

    list.innerHTML = "";

    tasks.forEach((task, index) => {

        if (filter === "active" && task.completed) return;
        if (filter === "completed" && !task.completed) return;

        if (!task.text.toLowerCase().includes(search)) return;

        let li = document.createElement("li");

        if (task.completed)
            li.classList.add("completed");

        li.innerHTML = `
        <span onclick="toggleTask(${index})">${task.text}</span>

        <div class="actions">
            <button onclick="editTask(${index})">Edit</button>
            <button onclick="deleteTask(${index})">Delete</button>
        </div>
        `;

        list.appendChild(li);

    });

    updateCount();
}

function toggleTask(index) {
    tasks[index].completed = !tasks[index].completed;
    displayTasks();
}

function deleteTask(index) {
    tasks.splice(index,1);
    displayTasks();
}

function editTask(index) {

    let newTask = prompt("Edit Task", tasks[index].text);

    if(newTask!=null && newTask.trim()!="")
    {
        tasks[index].text = newTask;
        displayTasks();
    }
}

function clearCompleted() {

    tasks = tasks.filter(task => !task.completed);

    displayTasks();
}

function updateCount() {

    document.getElementById("count").innerHTML =
    tasks.length + " Tasks";
}
```


## OUTPUT

<img width="1037" height="395" alt="image" src="https://github.com/user-attachments/assets/70976cec-58e1-447a-a2ae-7477e1e60bd5" />



## RESULT
The program for creating Portfolio using HTML and CSS is executed successfully.

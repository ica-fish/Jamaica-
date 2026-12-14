
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>QuizMaster</title>

<style>
* { box-sizing: border-box; }

body {
    margin: 0;
    font-family: Arial, sans-serif;
    background: #f4f6fb;
    color: #30364b;
}

header {
    background: #5146c8;
    color: white;
    text-align: center;
    padding: 22px;
}

nav {
    background: white;
    padding: 13px;
    display: flex;
    justify-content: center;
    flex-wrap: wrap;
    gap: 10px;
}

nav button {
    border: none;
    padding: 11px 17px;
    background: #eeedff;
    color: #5146c8;
    border-radius: 7px;
    cursor: pointer;
    font-weight: bold;
}

main {
    max-width: 850px;
    margin: auto;
    padding: 20px;
}

.page { display: none; }
.page.active { display: block; }

.card {
    background: white;
    padding: 20px;
    margin: 15px 0;
    border-radius: 12px;
    box-shadow: 0 2px 7px #ddd;
}

input, select {
    width: 100%;
    padding: 12px;
    margin: 7px 0;
    border: 1px solid #ccc;
    border-radius: 7px;
}

button.action {
    background: #5146c8;
    color: white;
    border: none;
    padding: 12px 18px;
    border-radius: 7px;
    cursor: pointer;
    margin-top: 10px;
}

button.delete {
    background: #e74c3c;
    color: white;
    border: none;
    padding: 8px;
    border-radius: 5px;
    cursor: pointer;
}

.question {
    background: #f7f7ff;
    padding: 15px;
    border-radius: 8px;
    margin: 12px 0;
}

.choice {
    display: block;
    padding: 8px;
}

.choice input {
    width: auto;
}

.result {
    background: #e8f8ef;
    padding: 15px;
    border-radius: 8px;
    margin-top: 15px;
}

footer {
    text-align: center;
    padding: 20px;
    color: #777;
}
</style>
</head>

<body>

<header>
    <h1>QuizMaster</h1>
    <p>Create Quizzes. Test Knowledge. See Results.</p>
</header>

<nav>
    <button onclick="showPage('home')">Home</button>
    <button onclick="showPage('teacher')">Teacher</button>
    <button onclick="showPage('student')">Student</button>
    <button onclick="showPage('results')">Results</button>
</nav>

<main>

<!-- HOME -->
<section id="home" class="page active">

    <div class="card">
        <h2>Welcome to QuizMaster!</h2>
        <p>A simple quiz-making application for teachers and students.</p>
        <button class="action" onclick="showPage('teacher')">
            Create a Quiz
        </button>
        <button class="action" onclick="showPage('student')">
            Take a Quiz
        </button>
    </div>

    <div class="card">
        <h3>Application Overview</h3>
        <p>Total Quizzes: <b id="totalQuizzes">0</b></p>
        <p>Total Submissions: <b id="totalSubmissions">0</b></p>
    </div>

</section>

<!-- TEACHER -->
<section id="teacher" class="page">

    <h2>Teacher Dashboard</h2>

    <div class="card">
        <h3>Create New Quiz</h3>

        <input id="quizTitle" placeholder="Enter quiz title">

        <input id="quizSubject" placeholder="Enter subject">

        <button class="action" onclick="createQuiz()">
            Create Quiz
        </button>
    </div>

    <div id="editor" class="card" style="display:none">

        <h3>Add Questions</h3>

        <input id="questionText"
        placeholder="Enter your question">

        <input id="optionA" placeholder="Choice A">
        <input id="optionB" placeholder="Choice B">
        <input id="optionC" placeholder="Choice C">
        <input id="optionD" placeholder="Choice D">

        <label>Correct Answer</label>

        <select id="correctAnswer">
            <option value="0">Choice A</option>
            <option value="1">Choice B</option>
            <option value="2">Choice C</option>
            <option value="3">Choice D</option>
        </select>

        <button class="action" onclick="addQuestion()">
            Add Question
        </button>

        <div id="questionPreview"></div>

        <button class="action" onclick="publishQuiz()">
            Publish Quiz
        </button>

    </div>

    <h3>My Quizzes</h3>
    <div id="quizList"></div>

</section>

<!-- STUDENT -->
<section id="student" class="page">

    <h2>Student Dashboard</h2>

    <div class="card">
        <h3>Join a Quiz</h3>

        <input id="studentName" placeholder="Enter your name">

        <input id="quizCode" placeholder="Enter quiz code">

        <button class="action" onclick="startQuiz()">
            Start Quiz
        </button>
    </div>

    <div id="quizArea" class="card" style="display:none">
        <h3 id="takingTitle"></h3>
        <div id="takingQuestions"></div>

        <button class="action" onclick="submitQuiz()">
            Submit Answers
        </button>

        <div id="studentResult"></div>
    </div>

</section>

<!-- RESULTS -->
<section id="results" class="page">

    <h2>Quiz Results</h2>

    <div class="card">
        <div id="resultsList">
            No submissions yet.
        </div>
    </div>

</section>

</main>

<footer>
    <p>QuizMaster © 2026</p>
</footer>

<script>

let quizzes = [];
let submissions = [];
let currentQuiz = null;
let currentName = "";

function showPage(id) {
    document.querySelectorAll(".page").forEach(page => {
        page.classList.remove("active");
    });

    document.getElementById(id).classList.add("active");
}

function createQuiz() {
    let title = document.getElementById("quizTitle").value.trim();
    let subject = document.getElementById("quizSubject").value.trim();

    if (!title || !subject) {
        alert("Enter the quiz title and subject.");
        return;
    }

    currentQuiz = {
        title: title,
        subject: subject,
        code: Math.random().toString(36).substring(2, 8).toUpperCase(),
        questions: [],
        published: false
    };

    document.getElementById("editor").style.display = "block";
    document.getElementById("questionPreview").innerHTML = "";
    document.getElementById("quizTitle").value = "";
    document.getElementById("quizSubject").value = "";
}

function addQuestion() {
    if (!currentQuiz) return;

    let question = document.getElementById("questionText").value.trim();

    let options = [
        document.getElementById("optionA").value.trim(),
        document.getElementById("optionB").value.trim(),
        document.getElementById("optionC").value.trim(),
        document.getElementById("optionD").value.trim()
    ];

    let correct = Number(document.getElementById("correctAnswer").value);

    if (!question || options.some(option => !option)) {
        alert("Complete the question and all four choices.");
        return;
    }

    currentQuiz.questions.push({
        question: question,
        options: options,
        correct: correct
    });

    document.getElementById("questionText").value = "";

    ["optionA", "optionB", "optionC", "optionD"].forEach(id => {
        document.getElementById(id).value = "";
    });

    document.getElementById("questionPreview").textContent =
        currentQuiz.questions.length + " question(s) added.";

}

function publishQuiz() {
    if (!currentQuiz || currentQuiz.questions.length === 0) {
        alert("Add at least one question.");
        return;
    }

    currentQuiz.published = true;
    quizzes.push(currentQuiz);

    alert("Quiz published! Quiz Code: " + currentQuiz.code);

    currentQuiz = null;
    document.getElementById("editor").style.display = "none";

    displayQuizzes();
}

function displayQuizzes() {
    let list = document.getElementById("quizList");
    list.innerHTML = "";

    quizzes.forEach(quiz => {
        let div = document.createElement("div");
        div.className = "card";

        let title = document.createElement("h3");
        title.textContent = quiz.title;

        let subject = document.createElement("p");
        subject.textContent = "Subject: " + quiz.subject;

        let code = document.createElement("p");
        code.textContent = "Quiz Code: " + quiz.code;

        let count = document.createElement("p");
        count.textContent = "Questions: " + quiz.questions.length;

        div.append(title, subject, code, count);
        list.appendChild(div);
    });

    document.getElementById("totalQuizzes").textContent = quizzes.length;
}

function startQuiz() {
    let name = document.getElementById("studentName").value.trim();
    let code = document.getElementById("quizCode").value.trim().toUpperCase();

    if (!name || !code) {
        alert("Enter your name and quiz code.");
        return;
    }

    let quiz = quizzes.find(item => item.code === code && item.published);

    if (!quiz) {
        alert("Quiz not found. Check the code.");
        return;
    }

    currentQuiz = quiz;
    currentName = name;

    document.getElementById("quizArea").style.display = "block";
    document.getElementById("takingTitle").textContent = quiz.title;

    let container = document.getElementById("takingQuestions");
    container.innerHTML = "";

    quiz.questions.forEach((question, index) => {
        let div = document.createElement("div");
        div.className = "question";

        let heading = document.createElement("h4");
        heading.textContent = (index + 1) + ". " + question.question;
        div.appendChild(heading);

        question.options.forEach((option, optionIndex) => {
            let label = document.createElement("label");
            label.className = "choice";

            let radio = document.createElement("input");
            radio.type = "radio";
            radio.name = "question" + index;
            radio.value = optionIndex;

            label.append(radio, document.createTextNode(" " + option));
            div.appendChild(label);
        });

        container.appendChild(div);
    });

    document.getElementById("studentResult").textContent = "";
}

function submitQuiz() {
    if (!currentQuiz) return;

    let score = 0;

    for (let i = 0; i < currentQuiz.questions.length; i++) {
        let answer = document.querySelector(
            'input[name="question' + i + '"]:checked'
        );

        if (answer && Number(answer.value) === currentQuiz.questions[i].correct) {
            score++;
        }
    }

    let total = currentQuiz.questions.length;
    let percentage = Math.round(score / total * 100);

    submissions.push({
        name: currentName,
        quiz: currentQuiz.title,
        score: score,
        total: total,
        percentage: percentage
    });

    document.getElementById("studentResult").innerHTML =
        '<div class="result"><h3>Quiz Completed!</h3>' +
        '<p>Student: ' + escapeHTML(currentName) + '</p>' +
        '<p>Score: ' + score + ' / ' + total + '</p>' +
        '<p>Percentage: ' + percentage + '%</p></div>';

    document.querySelectorAll('#takingQuestions input').forEach(input => {
        input.disabled = true;
    });

    document.querySelector('#quizArea button').disabled = true;

    updateResults();
}

function escapeHTML(value) {
    return String(value).replace(/[&<>"']/g, char => ({
        '&': '&amp;',
        '<': '&lt;',
        '>': '&gt;',
        '"': '&quot;',
        "'": '&#39;'
    })[char]);
}

function updateResults() {
    let list = document.getElementById("resultsList");
    list.innerHTML = "";

    if (submissions.length === 0) {
        list.textContent = "No submissions yet.";
        return;
    }

    submissions.forEach(item => {
        let div = document.createElement("div");
        div.className = "card";

        let heading = document.createElement("h3");
        heading.textContent = item.name;

        let quiz = document.createElement("p");
        quiz.textContent = "Quiz: " + item.quiz;

        let score = document.createElement("p");
        score.textContent = "Score: " + item.score + "/" + item.total;

        let percentage = document.createElement("p");
        percentage.textContent = "Result: " + item.percentage + "%";

        div.append(heading, quiz, score, percentage);
        list.appendChild(div);
    });

    document.getElementById("totalSubmissions").textContent =
        submissions.length;
}

</script>

</body>
</html>

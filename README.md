<!DOCTYPE html>
<html lang="th">
<head>
  <meta charset="UTF-8">
  <title>เกมคิดเลข 🧮</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      text-align: center;
      margin-top: 50px;
    }
    #question {
      font-size: 24px;
      margin: 20px;
    }
    input {
      padding: 10px;
      font-size: 18px;
    }
    button {
      padding: 10px 20px;
      font-size: 18px;
      margin-top: 10px;
    }
  </style>
</head>
<body>
  <h1>🎮 เกมคิดเลข 🧮</h1>
  <p id="question">เริ่มเกมกดปุ่มด้านล่าง</p>
  <input type="number" id="answer" placeholder="พิมพ์คำตอบ">
  <button onclick="checkAnswer()">ตอบ</button>
  <button onclick="newQuestion()">เริ่มโจทย์ใหม่</button>
  <p id="result"></p>
  <p id="score">คะแนน: 0</p>

  <script>
    let num1, num2, operator, correctAnswer;
    let score = 0;

    function newQuestion() {
      num1 = Math.floor(Math.random() * 10) + 1;
      num2 = Math.floor(Math.random() * 10) + 1;
      let operators = ["+", "-", "*"];
      operator = operators[Math.floor(Math.random() * operators.length)];

      if (operator === "+") correctAnswer = num1 + num2;
      if (operator === "-") correctAnswer = num1 - num2;
      if (operator === "*") correctAnswer = num1 * num2;

      document.getElementById("question").innerText = `โจทย์: ${num1} ${operator} ${num2} = ?`;
      document.getElementById("result").innerText = "";
      document.getElementById("answer").value = "";
    }

    function checkAnswer() {
      let userAnswer = parseInt(document.getElementById("answer").value);
      if (userAnswer === correctAnswer) {
        score++;
        document.getElementById("result").innerText = "✅ ถูกต้อง!";
      } else {
        document.getElementById("result").innerText = `❌ ผิด! คำตอบคือ ${correctAnswer}`;
      }
      document.getElementById("score").innerText = "คะแนน: " + score;
    }
  </script>
</body>
</html>

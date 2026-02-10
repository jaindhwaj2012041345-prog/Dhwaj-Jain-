<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Smart Student Tool</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background: #0f172a;
      color: white;
      display: flex;
      justify-content: center;
      align-items: center;
      height: 100vh;
    }
    .box {
      background: #1e293b;
      padding: 20px;
      border-radius: 12px;
      width: 300px;
    }
    input, textarea, button {
      width: 100%;
      margin: 6px 0;
      padding: 8px;
      border-radius: 6px;
      border: none;
    }
    button {
      background: #22c55e;
      color: black;
      font-weight: bold;
      cursor: pointer;
    }
    h2 {
      text-align: center;
    }
  </style>
</head>
<body>

<div class="box">
  <h2>Smart Student Tool</h2>

  <input id="a" type="number" placeholder="Enter number 1">
  <input id="b" type="number" placeholder="Enter number 2">
  <button onclick="add()">Add</button>
  <p id="result"></p>

  <h3>Quick Notes</h3>
  <textarea id="notes" placeholder="Write notes here..."></textarea>
  <button onclick="saveNote()">Save Note</button>
</div>

<script>
  function add() {
    let x = Number(document.getElementById("a").value);
    let y = Number(document.getElementById("b").value);
    document.getElementById("result").innerText = "Result: " + (x + y);
  }

  function saveNote() {
    let note = document.getElementById("notes").value;
    localStorage.setItem("studentNote", note);
    alert("Note Saved!");
  }

  document.getElementById("notes").value =
    localStorage.getItem("studentNote") || "";
</script>

</body>
</html>

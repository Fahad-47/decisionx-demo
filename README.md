# decisionx-demo

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>DecisionX AI Platform</title>

<style>

body{
font-family:Arial;
background:#0b1020;
color:white;
text-align:center;
padding:40px;
}

.container{
max-width:900px;
margin:auto;
}

.card{
background:#141a35;
padding:30px;
border-radius:10px;
margin-top:30px;
}

button{
padding:12px 25px;
background:#4f7cff;
border:none;
color:white;
border-radius:6px;
cursor:pointer;
}

input{
padding:10px;
margin-top:10px;
}

</style>

</head>

<body>

<div class="container">

<h1>DecisionX</h1>
<p>AI Decision Intelligence Platform</p>

<div class="card">

<h2>Try Demo</h2>

<input type="file" id="datafile">

<br><br>

<button onclick="runAI()">Analyze Data</button>

<p id="result"></p>

</div>

</div>

<script>

function runAI(){

document.getElementById("result").innerHTML =
"AI Insight: Revenue trend indicates a potential 15% growth opportunity.";

}

</script>

</body>

</html>

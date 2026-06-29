# tagernas-art.github.io
My site
<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Мой день рождения</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:Arial, sans-serif;
}

body{
    background:linear-gradient(135deg,#ff9a9e,#fad0c4);
    min-height:100vh;
    text-align:center;
    padding:20px;
}

h1{
    margin-bottom:20px;
    color:#fff;
    text-shadow:2px 2px 5px rgba(0,0,0,0.3);
}

.pilots{
    display:flex;
    justify-content:center;
    gap:20px;
    flex-wrap:wrap;
    margin-bottom:30px;
}

.pilot{
    background:white;
    padding:10px;
    border-radius:15px;
    cursor:pointer;
    transition:0.3s;
    width:220px;
}

.pilot:hover{
    transform:scale(1.05);
}

.pilot.selected{
    border:5px solid gold;
}

.pilot img{
    width:100%;
    height:250px;
    object-fit:cover;
    border-radius:10px;
}

.question{
    display:none;
    margin-top:30px;
}

.question.active{
    display:block;
}

button{
    padding:12px 25px;
    border:none;
    border-radius:10px;
    margin:10px;
    font-size:18px;
    cursor:pointer;
}

.yes{
    background:#4CAF50;
    color:white;
}

.no{
    background:#f44336;
    color:white;
    position:relative;
}

.result{
    display:none;
    margin-top:30px;
}

.result img{
    width:300px;
    max-width:90%;
    border-radius:15px;
    margin-top:20px;
}

.result h2{
    color:white;
    margin-bottom:15px;
}
</style>
</head>
<body>

<h1>🎉 Добро пожаловать на мой День Рождения! 🎉</h1>

<h2>Выберите своего пилота Формулы-1</h2>

<div class="pilots">
    <div class="pilot" onclick="selectPilot('Кими Антонелли', 'https://cdn-3.motorsport.com/images/amp/6O79lra6/s6/andrea-kimi-antonelli-mercedes.jpg')">
        <img src="PUT_IMAGE_URL_HERE">
        <h3>Кими Антонелли</h3>
    </div>

    <div class="pilot" onclick="selectPilot('Шарль Леклер', 'https://www.sports.ru/dynamic_images/news/111/699/408/9/share/754913_no_logo_no_text.jpg')">
        <img src="PUT_IMAGE_URL_HERE">
        <h3>Шарль Леклер</h3>
    </div>

    <div class="pilot" onclick="selectPilot('Ландо Норрис', 'https://s.yimg.com/os/en/motorsport_articles_445/86c9ddb0f7b75d191abd05e06b4046ea')">
        <img src="PUT_IMAGE_URL_HERE">
        <h3>Ландо Норрис</h3>
    </div>
</div>

<div id="q1" class="question">
    <h2>Едете на мой ДР? 🎂</h2>
    <button class="yes" onclick="nextQuestion(2)">Да</button>
    <button class="no" id="no1">Нет</button>
</div>

<div id="q2" class="question">
    <h2>Возьмёте подарки? 🎁</h2>
    <button class="yes" onclick="nextQuestion(3)">Да</button>
    <button class="no" id="no2">Нет</button>
</div>

<div id="q3" class="question">
    <h2>Вы пилот Формулы-1? 🏎️</h2>
    <button class="yes" onclick="showResult(true)">Да</button>
    <button class="no" onclick="showResult(false)">Нет</button>
</div>

<div class="result" id="result">
    <h2 id="resultText"></h2>
    <img id="pilotImage" src="">
</div>

<script>
let selectedPilot = "";
let selectedImage = "";

function selectPilot(name, image){
    selectedPilot = name;
    selectedImage = image;

    document.querySelectorAll(".pilot").forEach(p=>{
        p.classList.remove("selected");
    });

    event.currentTarget.classList.add("selected");

    document.getElementById("q1").classList.add("active");
}

function nextQuestion(num){
    document.querySelectorAll(".question").forEach(q=>{
        q.classList.remove("active");
    });

    document.getElementById("q"+num).classList.add("active");
}

function showResult(isPilot){
    document.querySelectorAll(".question").forEach(q=>{
        q.style.display="none";
    });

    const result = document.getElementById("result");
    const text = document.getElementById("resultText");
    const img = document.getElementById("pilotImage");

    if(isPilot){
        text.innerText =
        "Зачем ты наврал? Ты же просто мой друг. Ладно, жду тебя!";
    }else{
        text.innerText =
        "Ну чего ты? Я верю в тебя! Жду!";
    }

    img.src = selectedImage;
    result.style.display = "block";
}

function makeRunAway(buttonId){
    const btn = document.getElementById(buttonId);

    btn.addEventListener("mouseover", () => {
        const x = Math.random() * (window.innerWidth - 150);
        const y = Math.random() * (window.innerHeight - 80);

        btn.style.position = "fixed";
        btn.style.left = x + "px";
        btn.style.top = y + "px";
    });
}

makeRunAway("no1");
makeRunAway("no2");
</script>

</body>
</html>

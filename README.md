# Birthday-Story
Join me in my journey of retrospect as I flip through the pages of my life
<!DOCTYPE html>
<html>

<head>

<title>A Birthday Story</title>

<meta name="viewport" content="width=device-width, initial-scale=1">

<style>

body{
margin:0;
font-family: Georgia, serif;
background:black;
color:white;
overflow:hidden;
}

.scene{
height:100vh;
display:flex;
flex-direction:column;
justify-content:center;
align-items:center;
text-align:center;
padding:30px;
opacity:0;
transition:2s;
}

.show{
opacity:1;
}

button{
margin-top:40px;
padding:15px 30px;
font-size:18px;
border:none;
border-radius:8px;
background:#ff2e88;
color:white;
}

h1{
font-size:40px;
}

p{
font-size:20px;
max-width:500px;
}

</style>

</head>

<body>

<!-- SCENE 1 -->

<div class="scene show" id="scene0">

<h1>Tonight Is Special</h1>

<p id="text1"></p>

<button onclick="nextScene()">Begin Story</button>

</div>

<!-- SCENE 2 -->

<div class="scene" id="scene1">

<h1>Once Upon A Time</h1>

<p id="text2"></p>

<button onclick="nextScene()">Continue</button>

</div>

<!-- SCENE 3 -->

<div class="scene" id="scene2">

<h1>The Journey</h1>

<p id="text3"></p>

<button onclick="nextScene()">Continue</button>

</div>

<!-- FINAL SCENE -->

<div class="scene" id="scene3">

<h1>Happy Birthday 🎉</h1>

<p id="text4"></p>

</div>

<audio autoplay loop>

<source src="https://cdn.pixabay.com/audio/2022/03/15/audio_4e9c5d4e63.mp3">

</audio>

<script src="https://cdn.jsdelivr.net/npm/canvas-confetti@1.6.0/dist/confetti.browser.min.js"></script>

<script>

let scene = 0

function nextScene(){

document.getElementById("scene"+scene).classList.remove("show")

scene++

document.getElementById("scene"+scene).classList.add("show")

if(scene==3){

confetti({

particleCount:200,

spread:120

})

}

}

function typeWriter(text,element,speed){

let i=0

function typing(){

if(i<text.length){

element.innerHTML += text.charAt(i)

i++

setTimeout(typing,speed)

}

}

typing()

}

/* EDIT THESE 4 LINES ONLY */

typeWriter("A story is about to be told...",document.getElementById("text1"),40)

typeWriter("Years ago, someone extraordinary was born.",document.getElementById("text2"),40)

typeWriter("A life of faith, ideas, growth and purpose.",document.getElementById("text3"),40)

typeWriter("May your next chapters be greater than the last.",document.getElementById("text4"),40)

</script>

</body>

</html>

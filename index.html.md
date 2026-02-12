<!DOCTYPE html>  
<html>  
<head>  
<title>For My Valentine ❤️</title>  
<meta name="viewport" content="width=device-width, initial-scale=1.0">  
<style>  
body {  
    margin:0;  
    font-family: -apple-system, BlinkMacSystemFont;  
    text-align:center;  
    background: linear-gradient(135deg,#ff4e8d,#ff9ac6);  
    color:white;  
    padding:50px 20px;  
}  
  
.box {  
    background: rgba(255,255,255,0.2);  
    padding:30px;  
    border-radius:25px;  
}  
  
button {  
    padding:15px 25px;  
    margin:15px;  
    font-size:18px;  
    border:none;  
    border-radius:30px;  
}  
  
.yes {  
    background:#ff0066;  
    color:white;  
}  
  
.no {  
    background:black;  
    color:white;  
}  
  
#result {  
    margin-top:25px;  
    font-size:20px;  
    font-weight:bold;  
}  
</style>  
</head>  
  
<body>  
  
<div class="box">  
<h1>Happy Valentine’s Day Soniya ❤️</h1>  
<h2>Will you be mine forever? 💍</h2>  
  
<button class="yes" onclick="yesAnswer()">Yes 😍</button>  
<button class="no" onclick="noAnswer()">No 😢</button>  
  
<div id="result"></div>  
</div>  
  
<script>  
function yesAnswer() {  
document.getElementById("result").innerHTML =  
"I love you forever and always ❤️ Yours, Pranay 💕";  
}  
  
function noAnswer() {  
document.getElementById("result").innerHTML =  
"No matter what, I will always love you 😢❤️";  
}  
</script>  
  
</body>  
</html>  

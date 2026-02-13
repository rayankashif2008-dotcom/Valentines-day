<!DOCTYPE html>  
<html>  
<head>  
    <title>For Someone Special ❤️</title>  
    <style>  
        body {  
            margin: 0;  
            padding: 0;  
            height: 100vh;  
            background: linear-gradient(135deg, #ff4e8a, #ff9ecf);  
            display: flex;  
            justify-content: center;  
            align-items: center;  
            font-family: Arial, sans-serif;  
            text-align: center;  
            overflow: hidden;  
            color: white;  
        }  
  
        .box {  
            background: rgba(255,255,255,0.15);  
            padding: 40px;  
            border-radius: 20px;  
            backdrop-filter: blur(10px);  
            box-shadow: 0 0 25px rgba(0,0,0,0.2);  
            position: relative;  
        }  
  
        button {  
            padding: 12px 25px;  
            border: none;  
            border-radius: 25px;  
            font-size: 16px;  
            cursor: pointer;  
            margin: 10px;  
            transition: 0.3s;  
        }  
  
        #yesBtn {  
            background: white;  
            color: #ff4e8a;  
        }  
  
        #noBtn {  
            background: #ff1e56;  
            color: white;  
            position: absolute;  
        }  
  
        .heart {  
            position: fixed;  
            top: -10px;  
            font-size: 20px;  
            animation: fall 4s linear infinite;  
        }  
  
        @keyframes fall {  
            0% { transform: translateY(0); opacity: 1; }  
            100% { transform: translateY(100vh); opacity: 0; }  
        }  
    </style>  
</head>  
<body>  
  
<div class="box">  
    <h1>HER_NAME 💖</h1>  
    <h2>Will you be my Valentine? 🌹</h2>  
    <button id="yesBtn" onclick="yesClicked()">Yes 💘</button>  
    <button id="noBtn" onmouseover="moveButton()">No 😜</button>  
</div>  
  
<script>  
    const noBtn = document.getElementById("noBtn");  
  
    function moveButton() {  
        const x = Math.random() * (window.innerWidth - 100);  
        const y = Math.random() * (window.innerHeight - 50);  
        noBtn.style.left = x + "px";  
        noBtn.style.top = y + "px";  
    }  
  
    function yesClicked() {  
        document.body.innerHTML = "<h1 style='color:white;'>Yayyy 💖 I Love You HER_NAME 😍</h1>";  
        startHearts();  
    }  
  
    function startHearts() {  
        setInterval(() => {  
            const heart = document.createElement("div");  
            heart.classList.add("heart");  
            heart.innerHTML = "💖";  
            heart.style.left = Math.random() * 100 + "vw";  
            heart.style.fontSize = Math.random() * 20 + 20 + "px";  
            document.body.appendChild(heart);  
  
            setTimeout(() => {  
                heart.remove();  
            }, 4000);  
        }, 300);  
    }  
</script>  
  
</body>  
</html>  

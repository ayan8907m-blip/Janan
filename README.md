<!DOCTYPE html>
<html>
<head>
    <title>Love Website</title>
    <style>
        body {
            margin: 0;
            font-family: Arial, sans-serif;
            overflow: hidden;
        }

        .fade {
            animation: fadeIn 1s ease forwards;
        }

        @keyframes fadeIn {
            from { opacity: 0; }
            to { opacity: 1; }
        }

        /* ===== LOGIN PAGE ===== */
        #loginPage {
            position: fixed;
            width: 100%;
            height: 100vh;
            background: linear-gradient(to bottom, #0d6efd, #4da3ff);
            overflow: hidden;
        }

        .heart {
            position: absolute;
            width: 20px;
            height: 20px;
            background: red;
            transform: rotate(45deg);
            animation: floatUp linear infinite;
        }

        .heart::before,
        .heart::after {
            content: "";
            position: absolute;
            width: 20px;
            height: 20px;
            background: red;
            border-radius: 50%;
        }

        .heart::before { top: -10px; left: 0; }
        .heart::after { left: -10px; top: 0; }

        @keyframes floatUp {
            0% { transform: translateY(0) rotate(45deg); opacity: 1; }
            100% { transform: translateY(-100vh) rotate(45deg); opacity: 0; }
        }

        .login-box {
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            background: white;
            padding: 40px;
            border-radius: 20px;
            text-align: center;
            box-shadow: 0 0 30px rgba(0,0,0,0.3);
        }

        .shake {
            animation: shake 0.3s;
        }

        @keyframes shake {
            0% { transform: translate(-50%, -50%) translateX(0); }
            25% { transform: translate(-50%, -50%) translateX(-10px); }
            50% { transform: translate(-50%, -50%) translateX(10px); }
            75% { transform: translate(-50%, -50%) translateX(-10px); }
            100% { transform: translate(-50%, -50%) translateX(0); }
        }

        input {
            display: block;
            width: 220px;
            margin: 15px auto;
            padding: 10px;
            border-radius: 10px;
            border: 1px solid #ccc;
        }

        button {
            padding: 10px 25px;
            border: none;
            border-radius: 10px;
            background: #0d6efd;
            color: white;
            cursor: pointer;
            font-size: 16px;
        }

        /* ===== MAIN PAGE ===== */
        #mainPage {
            display: none;
            width: 100%;
            height: 100vh;
            background: linear-gradient(to bottom, #ff9ecf, #ff66b2);
            text-align: center;
            padding-top: 80px;
            overflow: hidden;
        }

        #mainPage h1 {
            color: white;
            font-size: 40px;
        }

        .box {
            margin: 60px auto;
            padding: 40px;
            width: 420px;
            background: white;
            border-radius: 25px;
            box-shadow: 0 0 25px rgba(0,0,0,0.3);
            font-size: 24px;
            font-weight: bold;
            color: #ff1493;
            min-height: 70px;
        }

        .popup {
            position: fixed;
            top: 20px;
            left: 50%;
            transform: translateX(-50%);
            background: white;
            padding: 15px 30px;
            border-radius: 15px;
            box-shadow: 0 0 15px rgba(0,0,0,0.3);
            display: none;
            font-weight: bold;
            color: #ff1493;
        }
    </style>
</head>
<body>

<audio autoplay loop>
    <source src="https://www.bensound.com/bensound-music/bensound-romantic.mp3" type="audio/mpeg">
</audio>

<div class="popup" id="popup">💖 Welcome My Love 💖</div>

<!-- LOGIN PAGE -->
<div id="loginPage">
    <div class="login-box" id="loginBox">
        <h2>Login</h2>
        <input type="text" id="username" placeholder="Username">
        <input type="password" id="password" placeholder="Password">
        <button onclick="login()">Login</button>
    </div>
</div>

<!-- MAIN PAGE -->
<div id="mainPage">
    <h1>MADE BY MUNI</h1>
    <div class="box" id="typingText"></div>
</div>

<script>
    function createHeart(containerId) {
        const heart = document.createElement("div");
        heart.classList.add("heart");
        heart.style.left = Math.random() * 100 + "vw";
        heart.style.bottom = "-20px";
        heart.style.animationDuration = (Math.random() * 3 + 3) + "s";
        document.getElementById(containerId).appendChild(heart);
        setTimeout(() => heart.remove(), 6000);
    }

    setInterval(() => {
        createHeart("loginPage");
        if (document.getElementById("mainPage").style.display === "block") {
            createHeart("mainPage");
        }
    }, 400);

    function login() {
        var user = document.getElementById("username").value;
        var pass = document.getElementById("password").value;
        var box = document.getElementById("loginBox");

        if (user === "janan" && pass === "muni") {
            document.getElementById("loginPage").style.display = "none";
            document.getElementById("mainPage").style.display = "block";
            document.getElementById("mainPage").classList.add("fade");
            showPopup();
            startTyping();
        } else {
            box.classList.add("shake");
            setTimeout(() => box.classList.remove("shake"), 300);
        }
    }

    function showPopup() {
        var popup = document.getElementById("popup");
        popup.style.display = "block";
        setTimeout(() => popup.style.display = "none", 3000);
    }

    function startTyping() {
        const text = "THANKS JANIEE FOR HAPPY MEMORIES 💖";
        const typingBox = document.getElementById("typingText");
        let i = 0;

        function type() {
            if (i < text.length) {
                typingBox.innerHTML += text.charAt(i);
                i++;
                setTimeout(type, 80);
            }
        }
        type();
    }
</script>

</body>
</html>

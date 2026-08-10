<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>For Areza ❤️</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Arial, sans-serif;
        }

        body {
            background: linear-gradient(135deg, #ff9a9e 0%, #fad0c4 100%);
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            padding: 20px;
        }

        .container {
            background: white;
            padding: 40px 30px;
            border-radius: 20px;
            box-shadow: 0 8px 32px rgba(0,0,0,0.15);
            width: 100%;
            max-width: 450px;
            text-align: center;
        }

        .hidden {
            display: none !important;
        }

        h1 {
            color: #d63384;
            margin-bottom: 25px;
            font-size: 24px;
        }

        .note {
            background: #fff3cd;
            color: #856404;
            padding: 12px;
            border-radius: 10px;
            margin-bottom: 25px;
            font-weight: 500;
        }

        input {
            width: 100%;
            padding: 14px;
            margin: 10px 0;
            border: 2px solid #ffc2d1;
            border-radius: 10px;
            font-size: 16px;
            outline: none;
        }

        input:focus {
            border-color: #d63384;
        }

        button {
            width: 100%;
            padding: 14px;
            background: linear-gradient(90deg, #d63384, #ff6b9d);
            color: white;
            border: none;
            border-radius: 10px;
            font-size: 18px;
            font-weight: bold;
            cursor: pointer;
            margin-top: 10px;
            transition: transform 0.2s;
        }

        button:hover {
            transform: scale(1.03);
        }

        .error {
            color: #dc3545;
            margin-top: 15px;
            display: none;
        }

        .panda-wrapper {
            width: 180px;
            height: 180px;
            margin: 0 auto 10px;
            position: relative;
        }

        .panda {
            width: 100%;
            height: 100%;
            background: #fff;
            border-radius: 50%;
            position: relative;
            animation: bounce 2s infinite ease-in-out;
        }

        .panda::before,
        .panda::after {
            content: "";
            position: absolute;
            width: 50px;
            height: 50px;
            background: #000;
            border-radius: 50%;
            top: 10px;
        }

        .panda::before { left: 5px; }
        .panda::after { right: 5px; }

        .eye {
            position: absolute;
            width: 28px;
            height: 28px;
            background: #000;
            border-radius: 50%;
            top: 45px;
            animation: blink 4s infinite;
        }

        .eye.left { left: 35px; }
        .eye.right { right: 35px; }

        .eye::after {
            content: "";
            position: absolute;
            width: 10px;
            height: 10px;
            background: #fff;
            border-radius: 50%;
            top: 6px;
            left: 9px;
        }

        .nose {
            position: absolute;
            width: 22px;
            height: 16px;
            background: #000;
            border-radius: 50%;
            top: 90px;
            left: 50%;
            transform: translateX(-50%);
        }

        .mouth {
            position: absolute;
            width: 30px;
            height: 15px;
            border: 3px solid #000;
            border-top: none;
            border-radius: 0 0 30px 30px;
            top: 110px;
            left: 50%;
            transform: translateX(-50%);
        }

        .flower {
            position: absolute;
            width: 45px;
            height: 45px;
            top: 70px;
            right: 10px;
            animation: sway 3s infinite ease-in-out;
        }

        .flower::before {
            content: "";
            position: absolute;
            width: 100%;
            height: 100%;
            background: #ff6b9d;
            border-radius: 50%;
            box-shadow:
                0 -22px 0 #ff9bb3,
                22px 0 0 #ff9bb3,
                0 22px 0 #ff9bb3,
                -22px 0 0 #ff9bb3;
        }

        .flower::after {
            content: "";
            position: absolute;
            width: 20px;
            height: 20px;
            background: #ffd700;
            border-radius: 50%;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
        }

        .stem {
            position: absolute;
            width: 4px;
            height: 50px;
            background: #28a745;
            top: 105px;
            right: 30px;
            transform: rotate(25deg);
        }

        .kiss-heart {
            position: absolute;
            font-size: 24px;
            color: #ff4d6d;
            top: 30px;
            right: 20px;
            animation: floatHeart 2s infinite ease-out;
        }

        .panda-note {
            color: #d63384;
            font-style: italic;
            margin-bottom: 20px;
            font-size: 15px;
        }

        .message-box {
            background: #fff0f5;
            padding: 25px;
            border-radius: 15px;
            border: 2px solid #ffc2d1;
            line-height: 1.8;
            color: #5a1842;
            font-size: 15px;
            margin-top: 20px;
            text-align: left;
        }

        .heart {
            font-size: 40px;
            margin-bottom: 15px;
        }

        .logout-btn {
            background: #6c757d;
            margin-top: 25px;
        }

        @keyframes bounce {
            0%,100%{transform:translateY(0)}
            50%{transform:translateY(-8px)}
        }

        @keyframes blink {
            0%,90%,100%{transform:scaleY(1)}
            95%{transform:scaleY(0.1)}
        }

        @keyframes sway {
            0%,100%{transform:rotate(-5deg)}
            50%{transform:rotate(5deg)}
        }

        @keyframes floatHeart {
            0%{transform:translateY(0)scale(1);opacity:1}
            100%{transform:translateY(-30px)scale(1.3);opacity:0}
        }
    </style>
</head>
<body>

    <!-- SIGN IN PAGE -->
    <div id="signInPage" class="container">
        <h1>🔐 Sign In</h1>
        <div class="note">📝 Before you sign in, please enter the secret letter</div>
        <input type="email" id="email" placeholder="Enter your email address">
        <input type="password" id="password" placeholder="Enter your password">
        <button onclick="signIn()">Sign In</button>
        <p id="errorMsg" class="error">❌ Incorrect email or password. Please try again.</p>
    </div>

    <!-- MAIN PAGE -->
    <div id="mainPage" class="container hidden">
        <div class="panda-wrapper">
            <div class="panda">
                <div class="eye left"></div>
                <div class="eye right"></div>
                <div class="nose"></div>
                <div class="mouth"></div>
            </div>
            <div class="stem"></div>
            <div class="flower"></div>
            <div class="kiss-heart">💕</div>
        </div>

        <p class="panda-note">A little panda sends you a flower and a kiss! 💕</p>
        <div class="heart">❤️</div>
        <h1>Welcome, My Love</h1>
        
        <div class="message-box">
            Hi, Areza B. Mascariñas. Pelicano,<br><br>
            Thank you for everything, my love. You are my greatest love, baby. I love you, I really love you, and I cherish you. I always appreciate your efforts, your patience, and everything you do. Thank you for everything you have done for me.<br><br>
            I know you overthink sometimes and still have doubts, and I understand that those feelings cannot always be avoided. I really love you, baby. Thank you for all the trust you have given me. Someday, I will marry you, and I will wait for you to go to college so that we can finally be together, my baby.<br><br>
            I love you so much. Please always take care of yourself, my love. Stay away from the things I don't like, eat plenty of food, and take your medicine whenever you are not feeling well. Please also avoid wearing clothes that I have asked you not to wear.<br><br>
            I love you so much, my baby. I promise I will take care of myself for you. I will eat properly too. Let's always video call each other, okay? I love you. I promise I will marry you, and I will never waste the trust you have given me. I will wait for you, baby.<br><br>
            No leaving each other, okay? It will always be you and me.
        </div>

        <button class="logout-btn" onclick="logOut()">Log Out</button>
    </div>

    <script>
        const CORRECT_EMAIL = "rizanging@gmail.com";
        const CORRECT_PASSWORD = "rizangkuto";

        function signIn() {
            const email = document.getElementById("email").value.trim();
            const password = document.getElementById("password").value;
            const errorMsg = document.getElementById("errorMsg");

            if (email === CORRECT_EMAIL && password === CORRECT_PASSWORD) {
                document.getElementById("signInPage").classList.add("hidden");
                document.getElementById("mainPage").classList.remove("hidden");
                errorMsg.style.display = "none";
            } else {
                errorMsg.style.display = "block";
            }
        }

        function logOut() {
            document.getElementById("signInPage").classList.remove("hidden");
            document.getElementById("mainPage").classList.add("hidden");
            document.getElementById("email").value = "";
            document.getElementById("password").value = "";
            document.getElementById("errorMsg").style.display = "none";
        }

        document.addEventListener("keypress", (e) => {
            if (e.key === "Enter") signIn();
        });
    </script>

</body>
</html>

# Srishti-
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>For SRISHTI(Baa🐼 ❤️</title>
    <style>
        body {
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            margin: 0;
            background-color: #ffeef2;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            overflow: hidden;
        }
        #card {
            background: white;
            padding: 40px;
            border-radius: 30px;
            box-shadow: 0 15px 35px rgba(214, 51, 132, 0.2);
            text-align: center;
            max-width: 400px;
            width: 90%;
        }
        h1 { color: #d63384; font-size: 1.8rem; margin-bottom: 20px; }
        .btns { margin-top: 30px; display: flex; justify-content: center; gap: 20px; }
        button {
            padding: 12px 30px;
            font-size: 1.1rem;
            border: none;
            border-radius: 50px;
            cursor: pointer;
            font-weight: bold;
            transition: 0.2s;
        }
        #yesBtn { background-color: #ff4d6d; color: white; }
        #noBtn { background-color: #8a8a8a; color: white; position: relative; }
        img { width: 180px; border-radius: 15px; }
        .emoji-large { font-size: 80px; display: block; margin-bottom: 10px; }
    </style>
</head>
<body>

    <div id="card">
        <div id="content">
            <img src="https://media.giphy.com/media/v1.Y2lkPTc5MGI3NjExOHpueG94ZzR6bm94ZzR6bm94ZzR6bm94ZzR6bm94ZzR6bm94ZyZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9cw/cLS1cfxvGOPVpf9g3y/giphy.gif" alt="Cute Cat">
            <h1>SRISHTI(Baa🐼, will you be my Valentine? ❤️</h1>
            <div class="btns">
                <button id="yesBtn" onclick="celebrate()">Yes</button>
                <button id="noBtn" onmouseover="moveButton()" onclick="sayNo()">No</button>
            </div>
        </div>
    </div>

    <script>
        function celebrate() {
            document.getElementById('content').innerHTML = `
                <img src="https://media.giphy.com/media/v1.Y2lkPTc5MGI3NjExbmZyeG94ZzR6bm94ZzR6bm94ZzR6bm94ZzR6bm94ZzR6bm94ZyZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9cw/KztT2c4u8mYYUiMKdJ/giphy.gif">
                <h1>Thank you! <br> I knew you would be my Valentine, SRISHTI(Baa🐼! 🥰</h1>
            `;
        }

        function sayNo() {
            document.getElementById('content').innerHTML = `
                <span class="emoji-large">😭</span>
                <h1>Oh no... please reconsider, SRISHTI(Baa🐼!</h1>
                <button onclick="location.reload()" style="background:#ff4d6d; color:white; padding:10px 20px; border:none; border-radius:10px; margin-top:10px;">Try Again</button>
            `;
        }

        function moveButton() {
            const noBtn = document.getElementById('noBtn');
            const x = Math.random() * (window.innerWidth - noBtn.offsetWidth);
            const y = Math.random() * (window.innerHeight - noBtn.offsetHeight);
            noBtn.style.position = 'absolute';
            noBtn.style.left = x + 'px';
            noBtn.style.top = y + 'px';
        }
    </script>
</body>
</html>

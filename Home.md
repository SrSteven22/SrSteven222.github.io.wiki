Welcome to the SrSteven222.github.io wiki!
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>San Valentín 💖</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        body {
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            background: linear-gradient(to right, #ff4e50, #fc913a);
            color: white;
            font-family: Arial, sans-serif;
            text-align: center;
        }
        .container {
            background: rgba(255, 255, 255, 0.2);
            padding: 30px;
            border-radius: 15px;
            box-shadow: 0px 5px 15px rgba(0, 0, 0, 0.3);
        }
        h2 {
            font-size: 32px;
            text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.3);
        }
        .buttons {
            margin-top: 20px;
            position: relative;
        }
        button {
            font-size: 22px;
            padding: 14px 30px;
            margin: 15px;
            cursor: pointer;
            border: none;
            border-radius: 12px;
            transition: transform 0.2s, background 0.3s;
        }
        #yesBtn {
            background-color: #ff165d;
            color: white;
            box-shadow: 0px 4px 10px rgba(0, 0, 0, 0.3);
        }
        #yesBtn:hover {
            background-color: #e01450;
            transform: scale(1.1);
        }
        #noBtn {
            background-color: #3a86ff;
            color: white;
            position: absolute;
            box-shadow: 0px 4px 10px rgba(0, 0, 0, 0.3);
        }
        #noBtn:hover {
            background-color: #2b6dc0;
        }
        @media (max-width: 600px) {
            h2 {
                font-size: 24px;
            }
            button {
                font-size: 18px;
                padding: 10px 20px;
            }
        }
    </style>
</head>
<body>

    <div class="container">
        <h2>!Hola Hermosa¡  ¿Quisieras ser mi San Valentín? 💖</h2>
        <div class="buttons">
            <button id="yesBtn">Sí 💘</button>
            <button id="noBtn">No 😢</button>
        </div>
    </div>

    <script>
        const yesBtn = document.getElementById("yesBtn");
        const noBtn = document.getElementById("noBtn");

        yesBtn.addEventListener("click", function() {
            alert("¡Sabía que dirías que sí! 💖💞");
        });

        noBtn.addEventListener("mouseover", function() {
            const x = Math.random() * (window.innerWidth - 200);
            const y = Math.random() * (window.innerHeight - 200);
            noBtn.style.left = `${x}px`;
            noBtn.style.top = `${y}px`;
        });

        noBtn.addEventListener("click", function() {
            alert("Gracias por aceptar ❤️✨");
        });
    </script>

</body>
<a href="https:www.google.com.mx"></a>
</html>


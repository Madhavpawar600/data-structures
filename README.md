# data-structures<!DOCTYPE html>
<html lang="ar">
<head>
    <meta charset="UTF-8">
    <title>لعبة فقعات الفواكه</title>
    <style>
        body {
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            height: 100vh;
            margin: 0;
            background-color: #f0f8ff;
            font-family: Arial, sans-serif;
        }
        canvas {
            border: 5px solid #ffcc00;
            border-radius: 10px;
            background-color: #fff;
            box-shadow: 0 0 20px rgba(0,0,0,0.2);
            cursor: crosshair;
        }
        h1 { color: #ff6600; }
        .score { font-size: 24px; margin-bottom: 10px; }
    </style>
</head>
<body>

    <h1>لعبة فقعات الفواكه 🍎🍓</h1>
    <div class="score">النقاط: <span id="scoreVal">0</span></div>
    <canvas id="gameCanvas" width="400" height="500"></canvas>

    <script>
        const canvas = document.getElementById('gameCanvas');
        const ctx = canvas.getContext('2d');
        const scoreElement = document.getElementById('scoreVal');

        let score = 0;
        const fruits = ['🍎', '🍊', '🍓', '🍇', '🍋'];
        let bubbles = [];

        // تعريف فقاعة الفاكهة
        class Bubble {
            constructor(x, y, radius, emoji) {
                this.x = x;
                this.y = y;
                this.radius = radius;
                this.emoji = emoji;
                this.speed = Math.random() * 2 + 1; // سرعة الصعود
            }

            draw() {
                ctx.beginPath();
                ctx.arc(this.x, this.y, this.radius, 0, Math.PI * 2);
                ctx.fillStyle = "#e1f5fe";
                ctx.fill();
                ctx.strokeStyle = "#03a9f4";
                ctx.stroke();
                ctx.closePath();

                // رسم الرمز التعبيري للفاكهة في المنتصف
                ctx.font = "25px Arial";
                ctx.textAlign = "center";
                ctx.textBaseline = "middle";
                ctx.fillText(this.emoji, this.x, this.y);
            }

            update() {
                this.y -= this.speed; // تتحرك الفقاعة للأعلى
            }
        }

        // إنشاء فقاعة جديدة بشكل عشوائي
        function createBubble() {
            const radius = 30;
            const x = Math.random() * (canvas.width - radius * 2) + radius;
            const y = canvas.height + radius;
            const emoji = fruits[Math.floor(Math.random() * fruits.length)];
            bubbles.push(new Bubble(x, y, radius, emoji));
        }

        // تحديث اللعبة ورسم الإطارات
        function animate() {
            ctx.clearRect(0, 0, canvas.width, canvas.height);
            
            bubbles.forEach((bubble, index) => {
                bubble.update();
                bubble.draw();

                // إزالة الفقاعات التي تخرج من الشاشة
                if (bubble.y + bubble.radius < 0) {
                    bubbles.splice(index, 1);
                }
            });

            requestAnimationFrame(animate);
        }

        // التفاعل عند الضغط (فرقعة الفقاعة)
        canvas.addEventListener('mousedown', (e) => {
            const rect = canvas.getBoundingClientRect();
            const mouseX = e.clientX - rect.left;
            const mouseY = e.clientY - rect.top;

            bubbles.forEach((bubble, index) => {
                const dist = Math.hypot(bubble.x - mouseX, bubble.y - mouseY);
                if (dist < bubble.radius) {
                    bubbles.splice(index, 1); // إزالة الفقاعة
                    score += 10;
                    scoreElement.innerText = score;
                }
            });
        });

        // تشغيل اللعبة
        setInterval(createBubble, 1000); // إنشاء فقاعة كل ثانية
        animate();

    </script>
</body>
</html>

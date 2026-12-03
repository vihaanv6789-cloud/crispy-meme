# crispy-meme
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Pong</title>
  <style>
    * { box-sizing: border-box; }

    body {
      margin: 0;
      min-height: 100vh;
      display: grid;
      place-items: center;
      background: #10131b;
      color: #f4f6fb;
      font-family: system-ui, sans-serif;
    }

    main {
      width: min(92vw, 800px);
      text-align: center;
    }

    h1 {
      margin: 0 0 12px;
      letter-spacing: 0.15em;
    }

    #score {
      margin-bottom: 12px;
      font-size: 1.5rem;
      font-variant-numeric: tabular-nums;
    }

    canvas {
      display: block;
      width: 100%;
      aspect-ratio: 800 / 450;
      border: 2px solid #394154;
      border-radius: 8px;
      background: #171c27;
      cursor: none;
      touch-action: none;
    }

    p {
      color: #aab3c5;
      font-size: 0.9rem;
    }
  </style>
</head>
<body>
  <main>
    <h1>PONG</h1>
    <div id="score" aria-live="polite">0 : 0</div>
    <canvas id="game" width="800" height="450" aria-label="Pong game"></canvas>
    <p>Move your mouse over the game or use ↑ / ↓. First to 7 wins. Press Space to restart.</p>
  </main>

  <script>
    const canvas = document.querySelector("#game");
    const ctx = canvas.getContext("2d");
    const scoreDisplay = document.querySelector("#score");

    const WIDTH = canvas.width;
    const HEIGHT = canvas.height;
    const PADDLE_WIDTH = 12;
    const PADDLE_HEIGHT = 90;
    const PADDLE_SPEED = 420;
    const WINNING_SCORE = 7;

    const player = { x: 28, y: (HEIGHT - PADDLE_HEIGHT) / 2, score: 0 };
    const computer = { x: WIDTH - 28 - PADDLE_WIDTH, y: (HEIGHT - PADDLE_HEIGHT) / 2, score: 0 };
    const ball = { x: WIDTH / 2, y: HEIGHT / 2, radius: 9, vx: 300, vy: 150 };

    const keys = new Set();
    let gameOver = false;
    let lastTime = 0;

    function resetBall(direction) {
      ball.x = WIDTH / 2;
      ball.y = HEIGHT / 2;
      ball.vx = 300 * direction;
      ball.vy = (Math.random() * 200) - 100;
    }

    function updateScore() {
      scoreDisplay.textContent = `${player.score} : ${computer.score}`;
    }

    function restart() {
      player.score = 0;
      computer.score = 0;
      player.y = computer.y = (HEIGHT - PADDLE_HEIGHT) / 2;
      gameOver = false;
      resetBall(Math.random() < 0.5 ? -1 : 1);
      updateScore();
    }

    function clampPaddle(paddle) {
      paddle.y = Math.max(0, Math.min(HEIGHT - PADDLE_HEIGHT, paddle.y));
    }

    function movePlayerWithMouse(event) {
      const bounds = canvas.getBoundingClientRect();
      const scaleY = HEIGHT / bounds.height;
      player.y = (event.clientY - bounds.top) * scaleY - PADDLE_HEIGHT / 2;
      clampPaddle(player);
    }

    canvas.addEventListener("pointermove", movePlayerWithMouse);

    window.addEventListener("keydown", (event) => {
      if (["ArrowUp", "ArrowDown", " "].includes(event.key)) event.preventDefault();
      if (event.key === " ") {
        if (gameOver) restart();
        return;
      }
      keys.add(event.key);
    });

    window.addEventListener("keyup", (event) => keys.delete(event.key));
    window.addEventListener("blur", () => keys.clear());

    function collideWithPaddle(paddle, direction) {
      const overlapsX =
        ball.x + ball.radius > paddle.x &&
        ball.x - ball.radius < paddle.x + PADDLE_WIDTH;
      const overlapsY =
        ball.y + ball.radius > paddle.y &&
        ball.y - ball.radius < paddle.y + PADDLE_HEIGHT;

      if (overlapsX && overlapsY && ball.vx * direction < 0) {
        const paddleCenter = paddle.y + PADDLE_HEIGHT / 2;
        const hitPosition = (ball.y - paddleCenter) / (PADDLE_HEIGHT / 2);

        ball.vx *= -1.05;
        ball.vy = hitPosition * 300;
        ball.x = direction < 0
          ? paddle.x + PADDLE_WIDTH + ball.radius
          : paddle.x - ball.radius;
      }
    }

    function update(delta) {
      if (gameOver) return;

      if (keys.has("ArrowUp")) player.y -= PADDLE_SPEED * delta;
      if (keys.has("ArrowDown")) player.y += PADDLE_SPEED * delta;
      clampPaddle(player);

      // The computer follows the ball, but with a speed limit.
      const computerCenter = computer.y + PADDLE_HEIGHT / 2;
      const target = ball.y - PADDLE_HEIGHT / 2;
      const difference = target - computer.y;
      const aiSpeed = 300;
      computer.y += Math.max(-aiSpeed * delta, Math.min(aiSpeed * delta, difference));
      clampPaddle(computer);

      ball.x += ball.vx * delta;
      ball.y += ball.vy * delta;

      // Top and bottom wall collisions.
      if (ball.y - ball.radius <= 0) {
        ball.y = ball.radius;
        ball.vy = Math.abs(ball.vy);
      } else if (ball.y + ball.radius >= HEIGHT) {
        ball.y = HEIGHT - ball.radius;
        ball.vy = -Math.abs(ball.vy);
      }

      collideWithPaddle(player, -1);
      collideWithPaddle(computer, 1);

      // Award a point when the ball passes a paddle.
      if (ball.x + ball.radius < 0) {
        computer.score++;
        updateScore();
        if (computer.score >= WINNING_SCORE) gameOver = true;
        else resetBall(1);
      } else if (ball.x - ball.radius > WIDTH) {
        player.score++;
        updateScore();
        if (player.score >= WINNING_SCORE) gameOver = true;
        else resetBall(-1);
      }
    }

    function draw() {
      ctx.clearRect(0, 0, WIDTH, HEIGHT);

      // Center line.
      ctx.setLineDash([8, 12]);
      ctx.strokeStyle = "#394154";
      ctx.lineWidth = 2;
      ctx.beginPath();
      ctx.moveTo(WIDTH / 2, 0);
      ctx.lineTo(WIDTH / 2, HEIGHT);
      ctx.stroke();
      ctx.setLineDash([]);

      // Paddles and ball.
      ctx.fillStyle = "#f4f6fb";
      ctx.fillRect(player.x, player.y, PADDLE_WIDTH, PADDLE_HEIGHT);
      ctx.fillRect(computer.x, computer.y, PADDLE_WIDTH, PADDLE_HEIGHT);
      ctx.beginPath();
      ctx.arc(ball.x, ball.y, ball.radius, 0, Math.PI * 2);
      ctx.fill();

      if (gameOver) {
        ctx.fillStyle = "rgba(16, 19, 27, 0.75)";
        ctx.fillRect(0, 0, WIDTH, HEIGHT);
        ctx.fillStyle = "#f4f6fb";
        ctx.textAlign = "center";
        ctx.font = "bold 36px system-ui, sans-serif";
        ctx.fillText(player.score > computer.score ? "You win!" : "Computer wins!", WIDTH / 2, HEIGHT / 2 - 8);
        ctx.font = "18px system-ui, sans-serif";
        ctx.fillText("Press Space to play again", WIDTH / 2, HEIGHT / 2 + 30);
      }
    }

    function frame(timestamp) {
      const delta = Math.min((timestamp - lastTime) / 1000 || 0, 0.03);
      lastTime = timestamp;
      update(delta);
      draw();
      requestAnimationFrame(frame);
    }

    resetBall(Math.random() < 0.5 ? -1 : 1);
    requestAnimationFrame(frame);
  </script>
</body>
</html>

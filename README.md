
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Elegant Diwali Fireworks</title>
  <style>
    body {
      margin: 0;
      overflow: hidden;
      background: radial-gradient(circle at center, #0f0a05, #000);
      cursor: none;
      font-family: 'Poppins', sans-serif;
    }
    h1 {
      position: absolute;
      top: 25px;
      width: 100%;
      text-align: center;
      color: #ffbd33;
      font-size: 3rem;
      text-shadow: 0 0 20px #ff9900, 0 0 50px #ff5e00;
      z-index: 10;
    }
    canvas {
      display: block;
    }
  </style>
</head>
<body>
  <h1>✨ Happy Diwali ✨</h1>
  <canvas id="canvas"></canvas>

  <script>
    const canvas = document.getElementById('canvas');
    const ctx = canvas.getContext('2d');
    canvas.width = window.innerWidth;
    canvas.height = window.innerHeight;

    window.addEventListener('resize', () => {
      canvas.width = window.innerWidth;
      canvas.height = window.innerHeight;
    });

    function random(min, max) {
      return Math.random() * (max - min) + min;
    }

    class Particle {
      constructor(x, y, hue, radius, speed, angle, decay = 0.02, gravity = 0, flicker = false) {
        this.x = x;
        this.y = y;
        this.hue = hue;
        this.radius = radius;
        this.speed = speed;
        this.angle = angle;
        this.alpha = 1;
        this.decay = decay;
        this.gravity = gravity;
        this.flicker = flicker;
        this.trail = [];
        this.trailLength = 8;
      }
      update() {
        this.trail.push({ x: this.x, y: this.y });
        if (this.trail.length > this.trailLength) this.trail.shift();
        this.speed *= 0.95;
        this.x += Math.cos(this.angle) * this.speed;
        this.y += Math.sin(this.angle) * this.speed + this.gravity;
        this.alpha -= this.decay;
        if (this.flicker && Math.random() > 0.8) {
          this.alpha = Math.min(this.alpha + 0.05, 1);
        }
      }
      draw() {
        for (let i = 0; i < this.trail.length; i++) {
          let p = this.trail[i];
          ctx.globalAlpha = (this.alpha * i) / this.trail.length;
          ctx.fillStyle = `hsl(${this.hue}, 100%, 60%)`;
          ctx.beginPath();
          ctx.arc(p.x, p.y, this.radius * (i / this.trail.length), 0, Math.PI * 2);
          ctx.fill();
        }
        ctx.globalAlpha = this.alpha;
        ctx.beginPath();
        ctx.arc(this.x, this.y, this.radius, 0, Math.PI * 2);
        ctx.fillStyle = `hsl(${this.hue}, 100%, 70%)`;
        ctx.fill();
        ctx.globalAlpha = 1;
      }
    }

    class Firework {
      constructor(sx, sy, tx, ty, hue) {
        this.x = sx;
        this.y = sy;
        this.sx = sx;
        this.sy = sy;
        this.tx = tx;
        this.ty = ty;
        this.hue = hue;
        this.distanceToTarget = Math.hypot(tx - sx, ty - sy);
        this.distanceTraveled = 0;
        this.speed = 8;
        this.angle = Math.atan2(ty - sy, tx - sx);
        this.trail = [];
        this.trailLength = 6;
        this.exploded = false;
      }
      update() {
        this.trail.push({ x: this.x, y: this.y });
        if (this.trail.length > this.trailLength) this.trail.shift();
        this.distanceTraveled += this.speed;
        if (this.distanceTraveled >= this.distanceToTarget) {
          this.explode();
          this.exploded = true;
        } else {
          this.x = this.sx + Math.cos(this.angle) * this.distanceTraveled;
          this.y = this.sy + Math.sin(this.angle) * this.distanceTraveled;
        }
      }
      explode() {
        for (let i = 0; i < 60; i++) {
          particles.push(new Particle(
            this.x,
            this.y,
            this.hue + random(-30, 30),
            random(2, 4),
            random(3, 7),
            random(0, Math.PI * 2),
            0.015,
            0.12,
            true
          ));
        }
      }
      draw() {
        ctx.beginPath();
        ctx.moveTo(this.trail[0].x, this.trail[0].y);
        for (let i = 1; i < this.trail.length; i++) {
          ctx.lineTo(this.trail[i].x, this.trail[i].y);
        }
        ctx.strokeStyle = `hsl(${this.hue}, 100%, 70%)`;
        ctx.stroke();
        ctx.beginPath();
        ctx.arc(this.x, this.y, 3, 0, Math.PI * 2);
        ctx.fillStyle = `hsl(${this.hue}, 100%, 80%)`;
        ctx.fill();
      }
    }

    let fireworks = [];
    let particles = [];
    let cursorParticles = [];

    function createCursorParticle(x, y, speedFactor = 1) {
      const count = Math.floor(random(2, 5) * speedFactor);
      for (let i = 0; i < count; i++) {
        cursorParticles.push(new Particle(
          x + random(-5, 5),
          y + random(-5, 5),
          random(30, 60),
          random(2, 4),
          random(1, 3),
          random(0, Math.PI * 2),
          0.03,
          0,
          true
        ));
      }
    }

    let lastX = null, lastY = null;

    canvas.addEventListener('mousemove', e => {
      const dx = lastX !== null ? e.clientX - lastX : 0;
      const dy = lastY !== null ? e.clientY - lastY : 0;
      const speed = Math.sqrt(dx * dx + dy * dy) / 10;

      createCursorParticle(e.clientX, e.clientY, Math.min(speed, 3));

      if (speed > 5 && Math.random() < 0.3) {
        fireworks.push(new Firework(
          e.clientX,
          canvas.height,
          e.clientX + random(-60, 60),
          e.clientY + random(-60, 60),
          random(20, 40)
        ));
      }

      lastX = e.clientX;
      lastY = e.clientY;
    });

    function launchRandomFirework() {
      fireworks.push(new Firework(
        random(canvas.width * 0.1, canvas.width * 0.9),
        canvas.height,
        random(canvas.width * 0.1, canvas.width * 0.9),
        random(canvas.height * 0.1, canvas.height * 0.5),
        random(20, 45)
      ));
    }

    setInterval(launchRandomFirework, 1000);

    function animate() {
      ctx.globalCompositeOperation = 'destination-out';
      ctx.fillStyle = 'rgba(0,0,0,0.3)';
      ctx.fillRect(0, 0, canvas.width, canvas.height);

      ctx.globalCompositeOperation = 'lighter';

      fireworks.forEach((fw, i) => {
        fw.update();
        fw.draw();
        if (fw.exploded) fireworks.splice(i, 1);
      });

      particles.forEach((p, i) => {
        p.update();
        p.draw();
        if (p.alpha <= 0) particles.splice(i, 1);
      });

      cursorParticles.forEach((cp, i) => {
        cp.update();
        cp.draw();
        if (cp.alpha <= 0) cursorParticles.splice(i, 1);
      });

      requestAnimationFrame(animate);
    }

    animate();
  </script>
</body>
</html>

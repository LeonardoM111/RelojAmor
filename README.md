# RelojAmor
Reloj de amor
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Reloj del Amor ❤️ Mensajes para cada hora</title>
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    body {
      min-height: 100vh;
      background: radial-gradient(ellipse at center, #0b0b2a 0%, #020010 100%);
      display: flex;
      justify-content: center;
      align-items: center;
      font-family: 'Segoe UI', 'Arial', sans-serif;
      overflow: hidden;
      padding: 1rem;
    }

    .container {
      position: relative;
      width: 100%;
      max-width: 780px;
      aspect-ratio: 1 / 1;
      display: flex;
      justify-content: center;
      align-items: center;
    }

    #universeCanvas {
      position: absolute;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      border-radius: 40px;
      box-shadow: 0 20px 60px rgba(255, 90, 200, 0.3), 0 0 120px rgba(255, 80, 180, 0.2);
      background: transparent;
      display: block;
      cursor: default;
    }

    .love-note {
      position: absolute;
      bottom: 12px;
      right: 20px;
      color: rgba(255, 220, 240, 0.5);
      font-size: 0.8rem;
      letter-spacing: 1px;
      background: rgba(10, 5, 30, 0.4);
      backdrop-filter: blur(4px);
      padding: 6px 18px;
      border-radius: 40px;
      border: 1px solid rgba(255, 150, 200, 0.15);
      pointer-events: none;
      white-space: nowrap;
    }

    @media (max-width: 500px) {
      .love-note {
        font-size: 0.55rem;
        bottom: 8px;
        right: 12px;
        padding: 4px 12px;
      }
    }
  </style>
</head>
<body>

<div class="container">
  <canvas id="universeCanvas" width="800" height="800"></canvas>
  <div class="love-note">💖 Cada hora es un te amo 💖</div>
</div>

<script>
  (function() {
    const canvas = document.getElementById('universeCanvas');
    const ctx = canvas.getContext('2d');

    function resizeCanvas() {
      const container = canvas.parentElement;
      const containerWidth = container.clientWidth;
      const containerHeight = container.clientHeight;
      const size = Math.min(containerWidth, containerHeight, 780);
      canvas.style.width = size + 'px';
      canvas.style.height = size + 'px';
      canvas.width = 800;
      canvas.height = 800;
    }
    resizeCanvas();
    window.addEventListener('resize', resizeCanvas);

    // ---------- MENSAJES DE AMOR PARA CADA HORA (1 a 12) ----------
    const hourMessages = {
      0: 'Te amo',           // 12
      1: 'Eres única',
      2: 'Te adoro',
      3: 'Eres mi todo',
      4: 'Te necesito',
      5: 'Eres hermosa',
      6: 'Eres mi vida',
      7: 'Te deseo',
      8: 'Eres mi sol',
      9: 'Te quiero',
      10: 'Eres mi luz',
      11: 'Eres mi sueño'
    };

    // Emojis para cada hora (decoración)
    const hourEmojis = {
      0: '💖', 1: '✨', 2: '🌹', 3: '💕', 4: '🌟', 5: '🌺',
      6: '💗', 7: '🌈', 8: '🌙', 9: '☀️', 10: '🌸', 11: '💝'
    };

    // Mensajes para el universo (más variados)
    const universeMessages = [
      'Te amo', 'Eres hermosa', 'Mi sol', 'Mi estrella', 'Eres única',
      'Te adoro', 'Mi vida', 'Mi todo', 'Eres especial', 'Te quiero',
      'Eres mi amor', 'Mi corazón', 'Eres mi alegría', 'Mi princesa',
      'Eres mi sueño', 'Te necesito', 'Eres mi paz', 'Mi ángel',
      'Eres mi luz', 'Te extraño', 'Eres mi razón', 'Mi cielo',
      'Eres mi mundo', 'Te deseo', 'Mi pasión', 'Eres mi fuego',
      'Mi tesoro', 'Eres mi oasis', 'Mi calma', 'Eres mi hogar',
      'Te elijo', 'Siempre contigo', 'Eres mi destino', 'Mi anhelo',
      'Eres mi inspiración', 'Mi musa', 'Eres mi alegría', 'Mi dulce',
      'Eres mi fuerza', 'Mi esperanza', 'Eres mi fe'
    ];

    // ---------- CORAZÓN RELOJ CON MENSAJES EN CADA HORA ----------
    function drawHeartClock(now) {
      const cx = 400, cy = 400;
      const baseRadius = 170;

      const hours = now.getHours() % 12;
      const minutes = now.getMinutes();
      const seconds = now.getSeconds();
      const millis = now.getMilliseconds();

      const secAngle = ((seconds + millis / 1000) / 60) * 2 * Math.PI - Math.PI / 2;
      const minAngle = ((minutes + seconds / 60) / 60) * 2 * Math.PI - Math.PI / 2;
      const hourAngle = ((hours + minutes / 60) / 12) * 2 * Math.PI - Math.PI / 2;

      // Dibujar corazón
      function heartX(t, scale = 1) {
        return cx + scale * 16 * Math.pow(Math.sin(t), 3);
      }
      function heartY(t, scale = 1) {
        return cy - scale * (13 * Math.cos(t) - 5 * Math.cos(2*t) - 2 * Math.cos(3*t) - Math.cos(4*t));
      }

      const scaleFactor = baseRadius / 18;
      
      // Gradiente del corazón
      const gradient = ctx.createRadialGradient(cx - 40, cy - 60, 20, cx, cy, baseRadius * 1.2);
      gradient.addColorStop(0, '#ff4d6d');
      gradient.addColorStop(0.5, '#c9184a');
      gradient.addColorStop(1, '#800f2f');

      ctx.beginPath();
      for (let t = 0; t <= 2 * Math.PI; t += 0.02) {
        const x = heartX(t, scaleFactor);
        const y = heartY(t, scaleFactor);
        if (t === 0) ctx.moveTo(x, y);
        else ctx.lineTo(x, y);
      }
      ctx.closePath();
      ctx.fillStyle = gradient;
      ctx.shadowColor = '#ff99bb';
      ctx.shadowBlur = 40;
      ctx.fill();
      ctx.shadowBlur = 0;
      ctx.strokeStyle = '#ffe0f0';
      ctx.lineWidth = 3;
      ctx.stroke();

      // Resplandor interior
      ctx.beginPath();
      for (let t = 0; t <= 2 * Math.PI; t += 0.02) {
        const x = heartX(t, scaleFactor * 0.92);
        const y = heartY(t, scaleFactor * 0.92);
        if (t === 0) ctx.moveTo(x, y);
        else ctx.lineTo(x, y);
      }
      ctx.closePath();
      ctx.fillStyle = 'rgba(255, 200, 220, 0.15)';
      ctx.fill();

      // ----- DIBUJAR MARCAS DE HORA CON MENSAJES -----
      for (let i = 0; i < 12; i++) {
        const angle = (i / 12) * 2 * Math.PI - Math.PI / 2;
        const radius = baseRadius + 35;
        const x = cx + radius * Math.cos(angle);
        const y = cy + radius * Math.sin(angle);
        
        // Mensaje de la hora
        const message = hourMessages[i] || 'Te amo';
        const emoji = hourEmojis[i] || '💖';
        
        ctx.save();
        ctx.translate(x, y);
        // Rotar para que el texto sea legible (siempre derecho)
        let rot = angle + Math.PI / 2;
        if (rot > Math.PI / 2) rot -= Math.PI;
        if (rot < -Math.PI / 2) rot += Math.PI;
        ctx.rotate(rot);
        
        // Sombra para legibilidad
        ctx.shadowColor = 'rgba(0,0,0,0.9)';
        ctx.shadowBlur = 15;
        ctx.font = 'bold 16px "Segoe UI", "Arial", sans-serif';
        ctx.textAlign = 'center';
        ctx.textBaseline = 'middle';
        
        // Fondo semitransparente para mejor lectura
        const text = `${emoji} ${message}`;
        const metrics = ctx.measureText(text);
        const padding = 10;
        const width = metrics.width + padding * 2;
        const height = 30;
        ctx.fillStyle = 'rgba(0, 0, 0, 0.4)';
        ctx.shadowBlur = 0;
        ctx.beginPath();
        ctx.roundRect(-width/2, -height/2, width, height, 12);
        ctx.fill();
        
        // Texto del mensaje
        ctx.shadowColor = 'rgba(0,0,0,0.8)';
        ctx.shadowBlur = 10;
        ctx.fillStyle = '#fff';
        ctx.font = 'bold 15px "Segoe UI", "Arial", sans-serif';
        ctx.fillText(text, 0, 0);
        ctx.shadowBlur = 0;
        ctx.restore();
      }

      // ----- DIBUJAR AGUJAS CON MENSAJE DE LA HORA ACTUAL -----
      function getHeartEdge(angle, scale = scaleFactor) {
        let bestT = 0;
        let bestDist = -1;
        for (let t = 0; t < 2 * Math.PI; t += 0.005) {
          const hx = heartX(t, scale);
          const hy = heartY(t, scale);
          const dx = hx - cx;
          const dy = hy - cy;
          const dist = Math.sqrt(dx*dx + dy*dy);
          if (dist < 5) continue;
          const a = Math.atan2(dy, dx);
          let diff = a - angle;
          while (diff > Math.PI) diff -= 2 * Math.PI;
          while (diff < -Math.PI) diff += 2 * Math.PI;
          if (Math.abs(diff) < 0.08 && dist > bestDist) {
            bestDist = dist;
            bestT = t;
          }
        }
        if (bestDist < 0) {
          let t0 = angle + 0.2;
          return { x: heartX(t0, scale), y: heartY(t0, scale) };
        }
        return { x: heartX(bestT, scale), y: heartY(bestT, scale) };
      }

      // Dibujar aguja con mensaje
      function drawHand(angle, color, lineWidth, message, tail = 0.15) {
        const edge = getHeartEdge(angle, scaleFactor);
        const endX = edge.x;
        const endY = edge.y;

        const startX = cx - tail * (endX - cx);
        const startY = cy - tail * (endY - cy);

        // Dibujar aguja
        ctx.beginPath();
        ctx.moveTo(startX, startY);
        ctx.lineTo(endX, endY);
        ctx.strokeStyle = color;
        ctx.lineWidth = lineWidth;
        ctx.shadowColor = color;
        ctx.shadowBlur = 18;
        ctx.stroke();
        ctx.shadowBlur = 0;

        // Escribir mensaje en la aguja (cerca de la punta)
        const midX = startX + 0.7 * (endX - startX);
        const midY = startY + 0.7 * (endY - startY);
        const perpAngle = angle + Math.PI / 2;
        const offset = 25;
        const textX = midX + offset * Math.cos(perpAngle);
        const textY = midY + offset * Math.sin(perpAngle);

        ctx.save();
        ctx.translate(textX, textY);
        // Rotar para legibilidad
        let rot = angle + Math.PI / 2;
        if (rot > Math.PI / 2) rot -= Math.PI;
        if (rot < -Math.PI / 2) rot += Math.PI;
        ctx.rotate(rot);
        
        ctx.font = 'bold 16px "Segoe UI", "Arial", sans-serif';
        ctx.textAlign = 'center';
        ctx.textBaseline = 'middle';
        ctx.shadowColor = 'rgba(0,0,0,0.9)';
        ctx.shadowBlur = 15;
        ctx.fillStyle = '#fff';
        ctx.fillText(message, 0, 0);
        ctx.shadowBlur = 0;
        ctx.restore();
      }

      // Obtener mensaje para la hora actual
      const currentHourMessage = hourMessages[hours] || 'Te amo';
      const currentEmoji = hourEmojis[hours] || '💖';
      const fullMessage = `${currentEmoji} ${currentHourMessage}`;
      
      // Dibujar agujas con mensajes
      drawHand(secAngle, '#ffb3d9', 3, '💕', 0.10);
      drawHand(minAngle, '#f0e6ff', 5, '✨', 0.12);
      drawHand(hourAngle, '#ffd966', 7, fullMessage, 0.15);

      // Círculo central
      ctx.beginPath();
      ctx.arc(cx, cy, 8, 0, 2 * Math.PI);
      ctx.fillStyle = '#ffe5f0';
      ctx.shadowColor = '#ff99bb';
      ctx.shadowBlur = 30;
      ctx.fill();
      ctx.shadowBlur = 0;

      // Mostrar hora digital en el centro
      ctx.font = 'bold 22px "Segoe UI", "Arial", sans-serif';
      ctx.textAlign = 'center';
      ctx.textBaseline = 'middle';
      ctx.shadowColor = 'rgba(0,0,0,0.8)';
      ctx.shadowBlur = 15;
      ctx.fillStyle = '#fff0f5';
      const timeStr = `${String(now.getHours()).padStart(2, '0')}:${String(now.getMinutes()).padStart(2, '0')}`;
      ctx.fillText(timeStr, cx, cy + 55);
      ctx.shadowBlur = 0;
    }

    // ---------- UNIVERSO DE MENSAJES LINDOS ----------
    const messageParticles = [];
    const NUM_MESSAGES = 45;

    for (let i = 0; i < NUM_MESSAGES; i++) {
      const angle = Math.random() * 2 * Math.PI;
      const radius = 100 + Math.random() * 270;
      const x = 400 + radius * Math.cos(angle);
      const y = 400 + radius * Math.sin(angle);
      const message = universeMessages[Math.floor(Math.random() * universeMessages.length)];
      const size = 13 + Math.floor(Math.random() * 15);
      const hue = 320 + Math.random() * 40;
      const lightness = 70 + Math.random() * 25;
      const alpha = 0.5 + Math.random() * 0.5;
      messageParticles.push({
        x, y,
        message,
        size,
        color: `hsl(${hue}, 85%, ${lightness}%)`,
        alpha,
        speed: 0.002 + Math.random() * 0.008,
        angleOffset: Math.random() * 2 * Math.PI,
        radiusBase: radius,
        angleBase: angle,
        phase: Math.random() * 100,
      });
    }

    function drawUniverseMessages(time) {
      messageParticles.forEach((p) => {
        const currentAngle = p.angleBase + time * p.speed;
        const radiusVar = p.radiusBase + 12 * Math.sin(time * 0.3 + p.phase);
        const x = 400 + radiusVar * Math.cos(currentAngle);
        const y = 400 + radiusVar * Math.sin(currentAngle);

        const twinkle = 0.7 + 0.3 * Math.sin(time * 1.5 + p.phase);
        const alpha = p.alpha * twinkle;

        ctx.save();
        ctx.shadowColor = p.color;
        ctx.shadowBlur = 20;
        ctx.font = `bold ${p.size}px "Segoe UI", "Arial", sans-serif`;
        ctx.textAlign = 'center';
        ctx.textBaseline = 'middle';
        
        const matches = p.color.match(/hsl\((\d+),\s*(\d+)%,\s*(\d+)%\)/);
        if (matches) {
          const h = parseInt(matches[1]);
          const s = parseInt(matches[2]);
          const l = parseInt(matches[3]);
          ctx.fillStyle = `hsla(${h}, ${s}%, ${l}%, ${alpha})`;
        } else {
          ctx.fillStyle = `rgba(255, 180, 210, ${alpha})`;
        }
        ctx.fillText(p.message, x, y);
        ctx.restore();

        // Decoración con emoji
        ctx.save();
        ctx.shadowColor = '#ffb3d9';
        ctx.shadowBlur = 10;
        ctx.font = '14px "Segoe UI", "Arial", sans-serif';
        ctx.textAlign = 'center';
        ctx.textBaseline = 'middle';
        ctx.fillStyle = `rgba(255, 200, 230, ${alpha * 0.6})`;
        const emoji = ['❤️', '✨', '⭐', '💕', '🌸', '🌺', '💗', '🌟', '💝', '🌹'][Math.floor(Math.random() * 10)];
        ctx.fillText(emoji, x - p.size * 0.7, y - p.size * 0.3);
        ctx.restore();
      });
    }

    // ---------- ANIMACIÓN ----------
    let animationFrame;

    function animate(timestamp) {
      const now = new Date();
      const seconds = now.getSeconds() + now.getMilliseconds() / 1000;
      const time = seconds;

      ctx.clearRect(0, 0, 800, 800);

      // 1. Universo de mensajes
      drawUniverseMessages(time);

      // 2. Corazón reloj con mensajes
      drawHeartClock(now);

      animationFrame = requestAnimationFrame(animate);
    }

    animate(0);

    window.addEventListener('beforeunload', () => {
      if (animationFrame) cancelAnimationFrame(animationFrame);
    });

  })();
</script>
</body>
</html>

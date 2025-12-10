<html lang="id">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Simulasi Hukum Newton (Hukum I & II)</title>
  <style>
    :root{--bg:#f6f8fb;--card:#fff;--accent:#1f7aec;--muted:#666}
    body{font-family:Inter, system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial; margin:0; background:var(--bg); color:#0b1420}
    .wrap{max-width:1100px;margin:28px auto;padding:20px}
    header{display:flex;gap:16px;align-items:center}
    h1{font-size:20px;margin:0}
    .grid{display:grid;grid-template-columns:360px 1fr;gap:18px;margin-top:18px}
    .card{background:var(--card);border-radius:12px;padding:14px;box-shadow:0 6px 18px rgba(17,24,39,0.06)}
    label{display:block;font-weight:600;margin-top:10px}
    .row{display:flex;gap:8px;align-items:center}
    input[type=range]{width:100%}
    button{background:var(--accent);border:none;color:white;padding:8px 12px;border-radius:8px;cursor:pointer}
    button.secondary{background:#e6eefc;color:var(--accent)}
    .small{font-size:13px;color:var(--muted)}
    canvas{background:linear-gradient(180deg,#e9f0ff 0%, #ffffff 100%);border-radius:10px;width:100%;height:320px;display:block}
    .info{display:flex;gap:12px;flex-wrap:wrap;margin-top:12px}
    .stat{background:#f7f9fe;padding:10px;border-radius:8px;min-width:110px}
    .eq{background:#f3f4f6;padding:10px;border-radius:8px;margin-top:10px}
    footer{margin-top:14px;font-size:13px;color:var(--muted)}
    .controls .row{margin-top:8px}
    .toggle{display:flex;gap:8px;align-items:center}
  </style>
</head>
<body>
  <div class="wrap">
    <header>
      <img src="data:image/svg+xml;utf8,<svg xmlns='http://www.w3.org/2000/svg' width='44' height='44'><rect rx='8' width='44' height='44' fill='%231f7aec'/><text x='50%' y='54%' font-size='20' fill='white' text-anchor='middle' font-family='Arial'>N</text></svg>" alt="logo" style="width:44px;height:44px;border-radius:8px;"/>
      <div>
        <h1>Simulasi Hukum Newton — Hukum I &amp; II</h1>
        <div class="small">Eksperimen virtual: coba gaya, massa, dan gesekan untuk melihat posisi, kecepatan, dan percepatan.</div>
      </div>
    </header>

    <div class="grid">
      <div class="card controls">
        <label>Pilih Hukum</label>
        <div class="row">
          <select id="lawSelect">
            <option value="1">Hukum I Newton (Inersia)</option>
            <option value="2">Hukum II Newton (F = m a)</option>
          </select>
          <div style="flex:1"></div>
          <button id="resetBtn" class="secondary">Reset</button>
        </div>

        <label>Parameter</label>
        <div class="row">
          <div style="flex:1">
            <div class="small">Massa (kg): <span id="massVal">2.0</span></div>
            <input type="range" id="mass" min="0.5" max="10" step="0.1" value="2">
          </div>
        </div>

        <div class="row">
          <div style="flex:1">
            <div class="small">Gaya yang diterapkan (N): <span id="forceVal">0</span></div>
            <input type="range" id="force" min="-30" max="30" step="0.5" value="0">
          </div>
        </div>

        <div class="row">
          <div style="flex:1">
            <div class="small">Koefisien gesek kinetis μ_k (0 = licin): <span id="muVal">0.10</span></div>
            <input type="range" id="mu" min="0" max="1.0" step="0.01" value="0.1">
          </div>
        </div>

        <label>Aksi</label>
        <div class="row">
          <button id="applyBtn">Terapkan Gaya</button>
          <button id="impulseBtn" class="secondary">Impuls Singkat</button>
          <button id="pauseBtn" class="secondary">Jeda</button>
        </div>

        <div class="eq">
          <div style="font-weight:700">Rumus utama</div>
          <div class="small">Hukum I: Benda akan tetap diam atau bergerak lurus beraturan jika resultan gaya nol.</div>
          <div class="small" style="margin-top:6px">Hukum II: <strong>F<sub>net</sub> = m · a</strong></div>
        </div>

        <div style="margin-top:12px">
          <div class="small" style="font-weight:700;margin-bottom:6px">Petunjuk singkat</div>
          <ol class="small">
            <li>Pilih Hukum I atau II.</li>
            <li>Ubah massa, gaya, dan gesekan.</li>
            <li>Klik &quot;Terapkan Gaya&quot; untuk melihat simulasi bergerak.</li>
          </ol>
        </div>

        <footer>Dirancang untuk pembelajaran — SMA Negeri 2 Bitung</footer>
      </div>

      <div class="card">
        <canvas id="scene" width="800" height="360"></canvas>

        <div class="info">
          <div class="stat">Posisi: <div id="pos" style="font-weight:700">0.00 m</div></div>
          <div class="stat">Kecepatan: <div id="vel" style="font-weight:700">0.00 m/s</div></div>
          <div class="stat">Percepatan: <div id="acc" style="font-weight:700">0.00 m/s²</div></div>
          <div class="stat">Gaya resultan: <div id="fnet" style="font-weight:700">0.00 N</div></div>
        </div>

        <div class="eq" id="explain">
          <div style="font-weight:700">Keterangan</div>
          <div class="small" id="desc">Atur parameter lalu jalankan simulasi.</div>
        </div>
      </div>
    </div>
  </div>

  <script>
    // Elemen
    const canvas = document.getElementById('scene');
    const ctx = canvas.getContext('2d');
    const massSlider = document.getElementById('mass');
    const forceSlider = document.getElementById('force');
    const muSlider = document.getElementById('mu');
    const lawSelect = document.getElementById('lawSelect');
    const applyBtn = document.getElementById('applyBtn');
    const impulseBtn = document.getElementById('impulseBtn');
    const pauseBtn = document.getElementById('pauseBtn');
    const resetBtn = document.getElementById('resetBtn');

    const massVal = document.getElementById('massVal');
    const forceVal = document.getElementById('forceVal');
    const muVal = document.getElementById('muVal');
    const posEl = document.getElementById('pos');
    const velEl = document.getElementById('vel');
    const accEl = document.getElementById('acc');
    const fnetEl = document.getElementById('fnet');
    const desc = document.getElementById('desc');

    // Keadaan fisik
    let m = parseFloat(massSlider.value); // kg
    let appliedF = parseFloat(forceSlider.value); // N
    let mu = parseFloat(muSlider.value);

    let x = 0; // posisi (m)
    let v = 0; // kecepatan (m/s)
    let a = 0; // percepatan

    let running = false;
    let lastTime = null;

    // Konversi skala: meter -> piksel
    const pxPerMeter = 40; // 1 m = 40 px
    const groundY = canvas.height - 70;

    function drawFrame(){
      ctx.clearRect(0,0,canvas.width,canvas.height);

      // ground
      ctx.fillStyle = '#dfeeff';
      ctx.fillRect(0, groundY, canvas.width, canvas.height-groundY);

      // draw ruler
      ctx.fillStyle = '#9fb7ff';
      for(let i=0;i<canvas.width;i+=pxPerMeter){
        ctx.fillRect(i, groundY-6, 2, 6);
      }

      // draw block
      const blockW = 80, blockH = 48;
      const px = 60 + x*pxPerMeter; // offset left margin
      ctx.fillStyle = '#1f7aec';
      ctx.fillRect(px, groundY-blockH, blockW, blockH);

      // draw arrows for forces
      const arrowBaseY = groundY - blockH - 14;
      // applied force
      if(Math.abs(appliedF) > 0){
        drawArrow(px + blockW/2, arrowBaseY, px + blockW/2 + (appliedF*1.5), arrowBaseY, 'rgba(30,120,210,0.9)', Math.sign(appliedF));
      }
      // friction (opposes motion or potential motion)
      const normal = m*9.81; // N (approx)
      const ffric = Math.min(Math.abs(mu*normal), Math.abs(appliedF));
      if(mu > 0){
        const dir = v!==0 ? -Math.sign(v) : (appliedF!==0 ? -Math.sign(appliedF) : 0);
        if(dir!==0) drawArrow(px + blockW/2, arrowBaseY+18, px + blockW/2 + dir*ffric*1.2, arrowBaseY+18, 'rgba(150,40,20,0.9)', dir);
      }

      // labels
      ctx.fillStyle = '#072e6b';
      ctx.font = '14px Inter, Arial';
      ctx.fillText('Pos (m): ' + x.toFixed(2), 12, 22);
      ctx.fillText('v (m/s): ' + v.toFixed(2), 12, 40);

      // axis
      ctx.beginPath(); ctx.moveTo(40, groundY+6); ctx.lineTo(canvas.width-40, groundY+6); ctx.strokeStyle='#aac6ff'; ctx.stroke();
    }

    function drawArrow(x1,y1,x2,y2,color,dir){
      ctx.strokeStyle = color; ctx.fillStyle = color; ctx.lineWidth = 4;
      ctx.beginPath(); ctx.moveTo(x1,y1); ctx.lineTo(x2,y2); ctx.stroke();
      // triangle head
      const angle = Math.atan2(y2-y1, x2-x1);
      const headlen = 10;
      ctx.beginPath();
      ctx.moveTo(x2, y2);
      ctx.lineTo(x2 - headlen*Math.cos(angle - Math.PI/6), y2 - headlen*Math.sin(angle - Math.PI/6));
      ctx.lineTo(x2 - headlen*Math.cos(angle + Math.PI/6), y2 - headlen*Math.sin(angle + Math.PI/6));
      ctx.closePath(); ctx.fill();
    }

    function physicsStep(dt){
      // Berat dan normal (sumbu horizontal): normal = m*g
      const g = 9.81;
      const normal = m * g;

      // Gesek kinetis: f_k = mu * normal (melawan arah gerak)
      let f_k = 0;
      if(mu > 0){
        if(Math.abs(v) > 1e-3){
          f_k = -Math.sign(v) * mu * normal;
        } else {
          // jika diam, gesekan statis bisa menahan hingga mu*normal; kita approximasi dengan mengurangi gaya terapan
          const maxStatic = mu * normal;
          if(Math.abs(appliedF) <= maxStatic){
            // resultan = 0 -> tetap diam
            a = 0; v = 0; return;
          } else {
            // bergerak
            f_k = -Math.sign(appliedF) * mu * normal;
          }
        }
      }

      // Resultan gaya
      const f_net = appliedF + f_k; // arah positif ke kanan

      // Hukum I: jika lawSelect=1, jelaskan inersia
      if(lawSelect.value === '1'){
        // jika resultan nol -> gerak tetap (a=0); jika tidak nol -> menghasilkan percepatan (interpretasi hukum II tetap berlaku)
        a = f_net / m;
        // but untuk tujuan pembelajaran, kita tunjukkan kondisi inersia:
        desc.innerHTML = `Hukum I: Jika resultan gaya = ${f_net.toFixed(2)} N. Jika = 0, benda tetap diam atau bergerak lurus beraturan.`;
      } else {
        a = f_net / m;
        desc.innerHTML = `Hukum II: F<sub>net</sub> = m·a → a = F<sub>net</sub>/m = ${f_net.toFixed(2)} / ${m.toFixed(2)} = ${a.toFixed(3)} m/s²`;
      }

      // Integrasi sederhana (Euler)
      v += a * dt;
      x += v * dt;

      // batasi posisi agar tetap terlihat
      if(x < -1) { x = -1; v = 0; }
      if(x > (canvas.width - 200)/pxPerMeter) { x = (canvas.width - 200)/pxPerMeter; v = 0; }

      // Update UI
      posEl.textContent = x.toFixed(2) + ' m';
      velEl.textContent = v.toFixed(2) + ' m/s';
      accEl.textContent = a.toFixed(3) + ' m/s²';
      fnetEl.textContent = f_net.toFixed(2) + ' N';
    }

    // Loop animasi
    function loop(t){
      if(!lastTime) lastTime = t;
      const dt = Math.min((t - lastTime)/1000, 0.05);
      lastTime = t;

      if(running){
        physicsStep(dt);
      }
      drawFrame();
      requestAnimationFrame(loop);
    }

    // Event handlers
    massSlider.addEventListener('input', ()=>{ m = parseFloat(massSlider.value); massVal.textContent = m.toFixed(1); });
    forceSlider.addEventListener('input', ()=>{ appliedF = parseFloat(forceSlider.value); forceVal.textContent = appliedF.toFixed(1); });
    muSlider.addEventListener('input', ()=>{ mu = parseFloat(muSlider.value); muVal.textContent = mu.toFixed(2); });

    applyBtn.addEventListener('click', ()=>{ running = true; lastTime = null; });
    pauseBtn.addEventListener('click', ()=>{ running = !running; pauseBtn.textContent = running ? 'Jeda' : 'Lanjutkan'; lastTime = null; });
    impulseBtn.addEventListener('click', ()=>{
      // impuls: langsung ubah kecepatan
      const impulse = appliedF * 0.08; // impulse ~ F * delta_t (delta_t=0.08s)
      v += impulse / m;
      running = true; lastTime = null;
    });

    resetBtn.addEventListener('click', ()=>{
      x = 0; v = 0; a = 0; appliedF = 0; massSlider.value = 2; forceSlider.value = 0; muSlider.value = 0.1;
      massVal.textContent = '2.0'; forceVal.textContent = '0.0'; muVal.textContent = '0.10';
      m = 2; appliedF = 0; mu = 0.1; running = false; pauseBtn.textContent = 'Jeda'; lastTime = null;
      posEl.textContent='0.00 m'; velEl.textContent='0.00 m/s'; accEl.textContent='0.00 m/s²'; fnetEl.textContent='0.00 N';
    });

    // inisialisasi nilai UI
    massVal.textContent = m.toFixed(1);
    forceVal.textContent = appliedF.toFixed(1);
    muVal.textContent = mu.toFixed(2);

    // start loop
    requestAnimationFrame(loop);

  </script>
</body>
</html>

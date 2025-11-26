# tool<!doctype html>
<html lang="hi">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>BMI Calculator — सरल और खूबसूरत</title>
  <meta name="description" content="Responsive BMI Calculator (Metric & Imperial) with clean UI, accessibility and helpful guidance." />
  <style>
    :root{
      --bg:#0f1724; --card:#0b1220; --accent:#7dd3fc; --muted:#94a3b8; --glass: rgba(255,255,255,0.04);
      --success:#16a34a; --warning:#f59e0b; --danger:#ef4444; --card-radius:16px;
      font-family: Inter, ui-sans-serif, system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;
    }
    *{box-sizing:border-box}
    html,body{height:100%}
    body{
      margin:0; background: linear-gradient(180deg,#071021 0%, #071732 60%); color:#e6eef8; -webkit-font-smoothing:antialiased; padding:32px; display:flex; align-items:center; justify-content:center;
    }
    .container{width:980px; max-width:96%; display:grid; grid-template-columns:1fr 420px; gap:24px; align-items:start}
    @media (max-width:900px){ .container{grid-template-columns:1fr; padding:12px} }

    .card{background:linear-gradient(180deg, rgba(255,255,255,0.02), rgba(255,255,255,0.01)); border-radius:var(--card-radius); padding:20px; box-shadow: 0 8px 24px rgba(2,6,23,0.6); border:1px solid rgba(255,255,255,0.03)}

    header h1{margin:0 0 8px 0; font-size:20px}
    header p{margin:0; color:var(--muted); font-size:13px}

    .form-row{display:flex; gap:12px; margin-top:16px}
    .input{flex:1}
    label{display:block; font-size:13px; color:var(--muted); margin-bottom:6px}
    input[type="number"], select{width:100%; padding:10px 12px; border-radius:10px; border:1px solid rgba(255,255,255,0.04); background:var(--glass); color:inherit; font-size:15px}
    .unit-toggle{display:flex; gap:8px; align-items:center}
    .btn{display:inline-flex; align-items:center; gap:8px; padding:10px 14px; border-radius:10px; cursor:pointer; border:none; font-weight:600}
    .btn-primary{background:linear-gradient(90deg,var(--accent),#60a5fa); color:#032;}
    .btn-ghost{background:transparent; border:1px solid rgba(255,255,255,0.03); color:var(--muted)}

    .result-card{display:flex; flex-direction:column; gap:12px; align-items:center; text-align:center}
    .bmi-value{font-size:44px; font-weight:700; letter-spacing: -1px}
    .category{font-size:16px; font-weight:600}
    .advice{color:var(--muted); font-size:13px}

    /* gauge */
    .gauge{width:100%; max-width:320px; height:160px; position:relative}
    .gauge svg{width:100%; height:100%}
    .needle{transform-origin:50% 100%; transition:transform 800ms cubic-bezier(.2,.9,.2,1)}
    .legend{display:flex; gap:8px; flex-wrap:wrap; justify-content:center; margin-top:8px}
    .legend span{font-size:12px; color:var(--muted)}

    footer{margin-top:18px; display:flex; justify-content:space-between; gap:10px; align-items:center}
    small{color:var(--muted)}

    .sr-only{position:absolute!important; width:1px; height:1px; padding:0; margin:-1px; overflow:hidden; clip:rect(0,0,0,0); white-space:nowrap; border:0}

    .error{color:var(--danger); font-size:13px}
  </style>
</head>
<body>
  <main class="container">
    <section class="card" aria-labelledby="calcTitle">
      <header>
        <h1 id="calcTitle">BMI Calculator</h1>
        <p>Apna wazan aur lambai daalein. Metric (kg/cm) ya Imperial (lb/in) chunen — result turant milega.</p>
      </header>

      <form id="bmiForm" novalidate>
        <div style="display:flex;gap:12px;align-items:center;margin-top:16px;justify-content:space-between;">
          <div class="unit-toggle" role="radiogroup" aria-label="Units">
            <label><input type="radio" name="units" value="metric" checked> Metric</label>
            <label><input type="radio" name="units" value="imperial"> Imperial</label>
          </div>
          <div style="text-align:right"><small class="muted">Tip: decimals allowed (e.g., 72.5)</small></div>
        </div>

        <div class="form-row" style="margin-top:14px">
          <div class="input">
            <label for="weight">Weight</label>
            <input id="weight" name="weight" type="number" step="any" inputmode="decimal" placeholder="e.g., 72.5" aria-describedby="weightHelp" required>
            <div id="weightHelp" class="sr-only">Enter your weight in kilograms (metric) or pounds (imperial).</div>
          </div>
          <div class="input">
            <label for="height">Height</label>
            <input id="height" name="height" type="number" step="any" inputmode="decimal" placeholder="e.g., 175" required>
            <div id="heightHelp" class="sr-only">Enter your height in centimeters (metric) or inches (imperial).</div>
          </div>
        </div>

        <div style="display:flex;gap:10px;margin-top:14px;align-items:center">
          <button class="btn btn-primary" type="submit">Calculate BMI</button>
          <button class="btn btn-ghost" type="button" id="resetBtn">Reset</button>
          <div id="err" class="error" role="status" aria-live="polite"></div>
        </div>

        <footer>
          <small>Designed for clarity — results are for informational purposes only.</small>
          <small>Units: <span id="unitLabel">kg / cm</span></small>
        </footer>
      </form>
    </section>

    <aside class="card result-card" aria-labelledby="resultTitle">
      <h2 id="resultTitle" style="margin:0;font-size:16px">Your Result</h2>
      <div class="gauge" aria-hidden="true">
        <!-- simple semicircle gauge -->
        <svg viewBox="0 0 300 150">
          <defs>
            <linearGradient id="g1" x1="0" x2="1"><stop offset="0%" stop-color="#34d399"/><stop offset="50%" stop-color="#fbbf24"/><stop offset="100%" stop-color="#f87171"/></linearGradient>
          </defs>
          <path d="M20 140 A130 130 0 0 1 280 140" fill="none" stroke="rgba(255,255,255,0.06)" stroke-width="20" stroke-linecap="round"/>
          <path id="coloredArc" d="M20 140 A130 130 0 0 1 280 140" fill="none" stroke="url(#g1)" stroke-width="20" stroke-linecap="round" stroke-dasharray="0 1000"/>
          <g transform="translate(150,140)">
            <line id="needle" class="needle" x1="0" y1="0" x2="0" y2="-100" stroke="#e6eef8" stroke-width="3" stroke-linecap="round"/>
            <circle cx="0" cy="0" r="6" fill="#e6eef8"/>
          </g>
        </svg>
      </div>

      <div>
        <div class="bmi-value" id="bmiVal">—</div>
        <div class="category" id="bmiCat">—</div>
        <div class="advice" id="advice">Fill values and click <strong>Calculate BMI</strong>.</div>
      </div>

      <div class="legend" aria-hidden="true">
        <span>Underweight (&lt;18.5)</span>
        <span>Healthy (18.5–24.9)</span>
        <span>Overweight (25–29.9)</span>
        <span>Obese (≥30)</span>
      </div>

    </aside>
  </main>

  <script>
    // Elements
    const form = document.getElementById('bmiForm');
    const weightInput = document.getElementById('weight');
    const heightInput = document.getElementById('height');
    const unitRadios = document.querySelectorAll('input[name="units"]');
    const unitLabel = document.getElementById('unitLabel');
    const err = document.getElementById('err');

    const bmiVal = document.getElementById('bmiVal');
    const bmiCat = document.getElementById('bmiCat');
    const advice = document.getElementById('advice');
    const needle = document.getElementById('needle');
    const coloredArc = document.getElementById('coloredArc');
    const resetBtn = document.getElementById('resetBtn');

    let units = 'metric';

    function updateUnitLabel(){
      unitLabel.textContent = units === 'metric' ? 'kg / cm' : 'lb / in';
      weightInput.placeholder = units === 'metric' ? 'e.g., 72.5' : 'e.g., 160';
      heightInput.placeholder = units === 'metric' ? 'e.g., 175' : 'e.g., 68';
    }

    unitRadios.forEach(r=> r.addEventListener('change', e=>{
      units = e.target.value;
      updateUnitLabel();
      clearResult();
    }));

    function clearResult(){
      err.textContent = '';
      bmiVal.textContent = '—';
      bmiCat.textContent = '—';
      advice.textContent = 'Fill values and click Calculate BMI.';
      setNeedle(0);
      coloredArc.style.strokeDasharray = '0 1000';
    }

    function setNeedle(bmi){
      // Map BMI range 10..40 to -90deg..90deg
      const min = 10, max = 40;
      const clamped = Math.max(min, Math.min(max, bmi || min));
      const ratio = (clamped - min) / (max - min);
      const angle = (ratio * 180) - 90;
      needle.style.transform = `rotate(${angle}deg)`;
      // colored arc length (visual trick) - convert ratio to stroke-dasharray
      const total = 820; // approx path length
      const dash = Math.round(ratio * total);
      coloredArc.style.strokeDasharray = `${dash} ${total-dash}`;
    }

    function categoryFor(bmi){
      if(bmi < 18.5) return {label:'Underweight', color:'var(--warning)', advice:'Aap halka bhar kam wazan rakhte hain. Balanced diet aur doctor/ dietitian se salah lein.'};
      if(bmi < 25) return {label:'Healthy', color:'var(--success)', advice:'Shabash — aapka BMI niti ke andar hai. Maintain karne ke liye balanced diet aur regular activity rakhein.'};
      if(bmi < 30) return {label:'Overweight', color:'var(--warning)', advice:'Thoda wazan kam karne ka vichaar karein: exercise badaein aur portion control karein.'};
      return {label:'Obese', color:'var(--danger)', advice:'Aapko medical salah lene aur lifestyle changes consider karne chahiye.'};
    }

    function calculateBMI(weight, height, units){
      if(units === 'metric'){
        // weight in kg, height in cm
        const h = height / 100;
        return weight / (h*h);
      } else {
        // imperial: weight in lb, height in inches -> BMI = 703 * lb / in^2
        return 703 * weight / (height * height);
      }
    }

    form.addEventListener('submit', e=>{
      e.preventDefault();
      err.textContent = '';

      const w = parseFloat(weightInput.value);
      const h = parseFloat(heightInput.value);
      if(!isFinite(w) || w <= 0){ err.textContent = 'Kripya valid weight daalein.'; weightInput.focus(); return }
      if(!isFinite(h) || h <= 0){ err.textContent = 'Kripya valid height daalein.'; heightInput.focus(); return }

      // Basic reasonable bounds check
      if(units === 'metric'){
        if(w > 635 || h > 272){ err.textContent = 'Entered values bahut adhik hain — kripya dobara check karein.'; return }
      } else {
        if(w > 1400 || h > 107){ err.textContent = 'Entered values bahut adhik hain — kripya dobara check karein.'; return }
      }

      const bmi = calculateBMI(w,h,units);
      const rounded = Math.round(bmi * 10) / 10;
      bmiVal.textContent = rounded;

      const cat = categoryFor(rounded);
      bmiCat.textContent = cat.label;
      advice.textContent = cat.advice;

      setNeedle(rounded);

      // accessibility live region
      err.textContent = '';
    });

    resetBtn.addEventListener('click', ()=>{
      form.reset(); units='metric'; updateUnitLabel(); clearResult();
    });

    // init
    updateUnitLabel(); clearResult();

    // small enhancement: support Enter on inputs
    [weightInput, heightInput].forEach(inp=>{
      inp.addEventListener('keydown', e=>{ if(e.key === 'Enter'){ e.preventDefault(); form.requestSubmit(); } });
    });

  </script>
</body>
</html>

import IPython

html_code = """
<!DOCTYPE html>
<html>
<head>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <style>
        body { background-color: #1a1e29; color: #e0e6ed; font-family: sans-serif; padding: 10px; display: flex; justify-content: center; }
        .defib-device { width: 100%; max-width: 900px; background: linear-gradient(145deg, #2d3548, #252b3b); border-radius: 20px; padding: 20px; border: 2px solid #3e485f; display: flex; gap: 20px; }
        .screen-area { flex: 2; background-color: #000; border-radius: 15px; padding: 10px; border: 3px solid #1a1e29; height: 320px; }
        canvas { filter: drop-shadow(0 0 6px #00ffcc); }
        .control-panel { flex: 1; display: flex; flex-direction: column; gap: 15px; }
        .vital-display { background: #252b3b; border-radius: 10px; padding: 15px; border-left: 5px solid #00ffcc; }
        .vital-value { font-family: monospace; font-size: 45px; font-weight: bold; color: #00ffcc; text-shadow: 0 0 10px #00ffcc; }
        .config-box { background-color: rgba(26, 30, 41, 0.5); border-radius: 10px; padding: 15px; border: 1px solid #3e485f; }
        select, input[type="range"] { width: 100%; padding: 8px; background: #1a1e29; border: 1px solid #3e485f; color: #fff; border-radius: 6px; margin-bottom: 10px; }
        .shock-module { background: #311616; border-radius: 10px; padding: 15px; border: 2px solid #ff4444; }
        .status-area { background-color: #000; color: #ffcc00; padding: 8px; text-align: center; border-radius: 6px; font-weight: bold; font-family: monospace; font-size: 12px; margin-bottom: 10px; }
        button { width: 100%; padding: 12px; font-weight: bold; border: none; border-radius: 6px; cursor: pointer; margin-bottom: 8px; }
        #btn-charge { background: #ff9900; color: #000; }
        #btn-shock { background: #444; color: #777; cursor: not-allowed; }
        #btn-shock.charged { background: #ff4444; color: #fff; cursor: pointer; box-shadow: 0 0 15px #ff4444; animation: p 1s infinite; }
        @keyframes p { 0%, 100% {opacity:1} 50% {opacity:0.7} }
    </style>
</head>
<body>
    <div class="defib-device">
        <div class="screen-area"><canvas id="ecgScope"></canvas></div>
        <div class="control-panel">
            <div class="vital-display">
                <div style="font-size:11px; color:#8899a6;">FRÉQUENCE CARDIAQUE</div>
                <div><span id="fc-value">75</span><span style="font-size:16px; color:#00ffcc; opacity:0.7;"> BPM</span></div>
            </div>
            <div class="config-box">
                <select id="rythme">
                    <option value="sinusal">🟢 Sinusal Normal Physiologique</option>
                    <option value="fv">🚨 Fibrillation Ventriculaire (CHOQUABLE)</option>
                    <option value="tv">🚨 Tachycardie Ventriculaire (CHOQUABLE)</option>
                    <option value="asystolie">⚫ Asystolie</option>
                </select>
                <label id="bpm-label" style="font-size:12px;">Fréquence cible : 75 BPM</label>
                <input type="range" id="bpm-slider" min="40" max="180" value="75" step="5">
            </div>
            <div class="shock-module">
                <div id="defib-status" class="status-area">SYSTÈME PRÊT</div>
                <button id="btn-charge">1. CHARGER</button>
                <button id="btn-shock" disabled>2. ⚡ CHOC ⚡</button>
            </div>
        </div>
    </div>
    <script>
        const ctx = document.getElementById('ecgScope').getContext('2d');
        const maxDataPoints = 160;
        const dataPoints = Array.from({length: maxDataPoints}, () => 0);
        
        const ecgChart = new Chart(ctx, {
            type: 'line',
            data: { labels: Array.from({length: maxDataPoints}, (_, i) => i), datasets: [{ data: dataPoints, borderColor: '#00ffcc', borderWidth: 2.5, pointRadius: 0, fill: false, tension: 0.15 }] },
            options: { animation: false, responsive: true, maintainAspectRatio: false, plugins: { legend: false }, scales: { x: { display: false }, y: { min: -0.6, max: 2.0, grid: { color: '#0c1614' }, ticks: { display: false } } } }
        });
        
        let tick = 0, isCharged = false;
        let isTransitioning = false;
        
        // Variables pour la variabilité du rythme (physiologique)
        let lastHeartbeatTime = 0;
        let nextBeatDelay = 0;
        let phaseTime = 0;
        let dynamicBpm = 75;

        const rythmeSelect = document.getElementById('rythme'), bpmSlider = document.getElementById('bpm-slider'), bpmLabel = document.getElementById('bpm-label'), fcValue = document.getElementById('fc-value'), btnCharge = document.getElementById('btn-charge'), btnShock = document.getElementById('btn-shock'), defibStatus = document.getElementById('defib-status');
        
        function generateEcgPoint() {
            const mode = rythmeSelect.value, baseBpm = parseInt(bpmSlider.value); 
            const dt = 0.015; // Échantillonnage temporel précis
            tick += dt;
            
            if (mode === 'asystolie' || isTransitioning) {
                dynamicBpm = 0;
                return (Math.random() - 0.5) * 0.02; // Ligne plate isoélectrique brute
            }
            
            if (mode === 'fv') {
                dynamicBpm = Math.floor(Math.random() * (350 - 250) + 250); // Mouvements désordonnés rapides
                return Math.sin(tick * 14) * 0.35 + Math.sin(tick * 31) * 0.25 + (Math.random() - 0.5) * 0.12;
            }
            
            if (mode === 'tv') {
                dynamicBpm = baseBpm < 120 ? 150 : baseBpm; // Forcer fréquence élevée en TV
                return Math.sin(tick * (dynamicBpm / 9.5)) * 1.1 + Math.sin(tick * (dynamicBpm / 19)) * 0.2;
            }
            
            // --- NOUVEAU MODÈLE PHYSIOLOGIQUE SINUSAL (P-QRS-T Haute Fidélité) ---
            
            // 1. Simulation de la variabilité respiratoire (sinusoïde lente sur le BPM)
            const respiratoryCycle = Math.sin(tick * 1.2); // Simule une respiration toutes les 5s
            dynamicBpm = baseBpm + (respiratoryCycle * (baseBpm * 0.06)) + (Math.random() - 0.5) * 1.5; 
            
            const secondsPerBeat = 60 / dynamicBpm;
            phaseTime += dt;
            
            // Si le cycle d'un battement est fini, on réinitialise la phase locale
            if (phaseTime >= secondsPerBeat) {
                phaseTime = 0;
            }
            
            const phase = phaseTime / secondsPerBeat; // Progression du battement (0.0 à 1.0)
            let val = 0;
            
            // Morphologie précise du signal ECG médical
            if (phase >= 0.05 && phase < 0.12) { 
                // Onde P (Dépolarisation auriculaire - douce et ronde)
                const pPhase = (phase - 0.05) / 0.07;
                val = 0.12 * Math.sin(Math.PI * pPhase);
            } 
            else if (phase >= 0.15 && phase < 0.17) { 
                // Onde Q (Début de la dépolarisation ventriculaire - très courte baisse)
                const qPhase = (phase - 0.15) / 0.02;
                val = -0.15 * Math.sin(Math.PI * qPhase);
            } 
            else if (phase >= 0.17 && phase < 0.20) { 
                // Onde R / Pic QRS (Tracé électrique fulgurant)
                const rPhase = (phase - 0.17) / 0.03;
                val = 1.65 * Math.sin(Math.PI * rPhase);
            } 
            else if (phase >= 0.20 && phase < 0.22) { 
                // Onde S (Baisse franche sous la ligne isoélectrique)
                const sPhase = (phase - 0.20) / 0.02;
                val = -0.35 * Math.sin(Math.PI * sPhase);
            } 
            else if (phase >= 0.35 && phase < 0.52) { 
                // Onde T (Repolarisation des ventricules - dôme plus large et asymétrique)
                const tPhase = (phase - 0.35) / 0.17;
                val = 0.28 * Math.sin(Math.PI * tPhase);
            }
            
            // Segment ST stable + léger bruit haute fréquence constant des électrodes
            return val + (Math.random() - 0.5) * 0.015;
        }
        
        function updateScope() {
            dataPoints.push(generateEcgPoint()); dataPoints.shift(); ecgChart.update('none');
            
            // Mise à jour de l'affichage numérique des constantes
            if (rythmeSelect.value === 'asystolie' || isTransitioning) { fcValue.innerText = "0"; fcValue.style.color = "#ff4444"; }
            else if (rythmeSelect.value === 'fv') { fcValue.innerText = "---"; fcValue.style.color = "#ffcc00"; }
            else { fcValue.innerText = Math.round(dynamicBpm); fcValue.style.color = "#00ffcc"; }
            
            requestAnimationFrame(updateScope);
        }
        
        bpmSlider.addEventListener('input', () => bpmLabel.innerText = `Fréquence cible : ${bpmSlider.value} BPM`);
        
        btnCharge.addEventListener('click', () => { 
            if(isTransitioning) return;
            isCharged = true; defibStatus.innerText = "⚠️ CHARGÉ ! ⚠️"; defibStatus.style.color = "#ff4444"; btnShock.disabled = false; btnShock.classList.add('charged'); 
        });
        
        btnShock.addEventListener('click', () => {
            if (!isCharged) return;
            if (rythmeSelect.value === 'fv' || rythmeSelect.value === 'tv') {
                isTransitioning = true;
                defibStatus.innerText = "⚡ CHOC DÉLIVRÉ - SIDÉRATION MYOCARDIQUE";
                defibStatus.style.color = "#ff4444";
                rythmeSelect.disabled = true; bpmSlider.disabled = true;

                setTimeout(() => {
                    isTransitioning = false;
                    rythmeSelect.value = 'sinusal';
                    bpmSlider.value = 75; 
                    bpmLabel.innerText = "Fréquence cible : 75 BPM";
                    defibStatus.innerText = "🟢 RYTHME SINUSAL RESTAURÉ";
                    defibStatus.style.color = "#00ffcc";
                    rythmeSelect.disabled = false; bpmSlider.disabled = false;
                }, 2800);
            } else {
                defibStatus.innerText = "❌ NON CHOQUABLE"; defibStatus.style.color = "#ff9900";
            }
            isCharged = false; btnShock.disabled = true; btnShock.classList.remove('charged');
        });
        
        requestAnimationFrame(updateScope);
    </script>
</body>
</html>
"""

IPython.display.display(IPython.display.HTML(html_code))

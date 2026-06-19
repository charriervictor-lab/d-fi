import IPython
from IPython.display import display, HTML

html_code = """
<!DOCTYPE html>
<html>
<head>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <style>
        body { background-color: #1a1e29; color: #e0e6ed; font-family: sans-serif; padding: 10px; display: flex; justify-content: center; user-select: none; }
        .defib-device { width: 100%; max-width: 900px; background: linear-gradient(145deg, #2d3548, #252b3b); border-radius: 20px; padding: 20px; border: 2px solid #3e485f; display: flex; gap: 20px; }
        .screen-area { flex: 2; background-color: #000; border-radius: 15px; padding: 10px; border: 3px solid #1a1e29; height: 320px; position: relative; }
        canvas { filter: drop-shadow(0 0 6px #00ffcc); width: 100% !important; height: 100% !important; }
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
                    <option value="sinusal">🟢 Sinusal (Allongement QT sur 10s)</option>
                    <option value="fa">🚨 Fibrillation Auriculaire </option>
                    <option value="flutter">🚨 Flutter Auriculaire </option>
                    <option value="torsade">🚨 Torsade de Pointes </option>
                    <option value="fv">🚨 Fibrillation Ventriculaire </option>
                    <option value="tv">🚨 Tachycardie Ventriculaire </option>
                    <option value="asystolie">⚫ Asystolie</option>
                </select>
                <label id="bpm-label" style="font-size:12px;">Fréquence cible : 75 BPM</label>
                <input type="range" id="bpm-slider" min="40" max="220" value="75" step="5">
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
        let dataPoints = Array.from({length: maxDataPoints}, () => 0);
        
        const ecgChart = new Chart(ctx, {
            type: 'line',
            data: { labels: Array.from({length: maxDataPoints}, (_, i) => i), datasets: [{ data: dataPoints, borderColor: '#00ffcc', borderWidth: 3, pointRadius: 0, fill: false, tension: 0.15 }] },
            options: { animation: false, responsive: true, maintainAspectRatio: false, plugins: { legend: false }, scales: { x: { display: false }, y: { min: -1.2, max: 2.2, grid: { color: '#0c1614' }, ticks: { display: false } } } }
        });
        
        let tick = 0, isCharged = false, isTransitioning = false;
        let phaseTime = 0, dynamicBpm = 75;
        let faNextBeatThreshold = 0.6; 
        let animationFrameId = null;

        // Variables pour gérer l'allongement progressif sur 10 secondes
        let timeInSinusal = 0;
        const transitionDuration = 10.0; // 10 secondes

        const rythmeSelect = document.getElementById('rythme'), bpmSlider = document.getElementById('bpm-slider'), bpmLabel = document.getElementById('bpm-label'), fcValue = document.getElementById('fc-value'), btnCharge = document.getElementById('btn-charge'), btnShock = document.getElementById('btn-shock'), defibStatus = document.getElementById('defib-status');
        
        // Reset le chronomètre de transition si on change de rythme
        rythmeSelect.addEventListener('change', () => {
            if(rythmeSelect.value === 'sinusal') {
                timeInSinusal = 0;
            }
        });

        function generateEcgPoint() {
            const mode = rythmeSelect.value, baseBpm = parseInt(bpmSlider.value) || 75; 
            const dt = 0.015; 
            tick += dt;
            
            if (mode === 'asystolie' || isTransitioning) {
                dynamicBpm = 0;
                return (Math.random() - 0.5) * 0.02;
            }
            
            if (mode === 'fv') {
                dynamicBpm = Math.floor(Math.random() * (450 - 350) + 350);
                return Math.sin(tick * 28) * 0.4 + Math.sin(tick * 53) * 0.25 + (Math.random() - 0.5) * 0.15;
            }
            
            if (mode === 'tv') {
                dynamicBpm = baseBpm < 130 ? 180 : baseBpm + 20;
                return Math.sin(tick * (dynamicBpm / 5.2)) * 0.75 + Math.sin(tick * (dynamicBpm / 10.4)) * 0.15;
            }

            if (mode === 'torsade') {
                dynamicBpm = Math.floor(Math.random() * (240 - 200) + 200);
                let baseWave = Math.sin(tick * 32) * 0.7 + Math.sin(tick * 16) * 0.25;
                let torsionFactor = Math.sin(tick * 2.5); 
                let noise = (Math.random() - 0.5) * 0.08;
                return (baseWave * torsionFactor) + noise;
            }
            
            if (mode === 'fa') {
                const respiratoryCycle = Math.sin(tick * 1.2);
                dynamicBpm = baseBpm + (respiratoryCycle * (baseBpm * 0.08));
                
                phaseTime += dt;
                const secondsPerBeat = 60 / dynamicBpm;
                
                if (phaseTime >= secondsPerBeat * faNextBeatThreshold) {
                    phaseTime = 0;
                    faNextBeatThreshold = 0.5 + Math.random() * 0.8;
                }
                
                const phase = phaseTime / (secondsPerBeat * faNextBeatThreshold);
                let val = 0;
                
                if (phase >= 0.02 && phase < 0.04) val = -0.15 * Math.sin(Math.PI * ((phase - 0.02) / 0.02));
                else if (phase >= 0.04 && phase < 0.07) val = 1.65 * Math.sin(Math.PI * ((phase - 0.04) / 0.03));
                else if (phase >= 0.07 && phase < 0.09) val = -0.35 * Math.sin(Math.PI * ((phase - 0.07) / 0.02));
                else if (phase >= 0.25 && phase < 0.42) val = 0.25 * Math.sin(Math.PI * ((phase - 0.25) / 0.17));
                
                const fWaves = Math.sin(tick * 65) * 0.07 + (Math.random() - 0.5) * 0.04;
                return val + fWaves;
            }

            if (mode === 'flutter') {
                dynamicBpm = baseBpm < 90 ? 100 : baseBpm;
                const secondsPerBeat = 60 / dynamicBpm;
                phaseTime += dt;
                
                if (phaseTime >= secondsPerBeat) phaseTime = 0;
                
                const phase = phaseTime / secondsPerBeat;
                let val = 0;
                
                if (phase >= 0.15 && phase < 0.17) val = -0.15 * Math.sin(Math.PI * ((phase - 0.15) / 0.02));
                else if (phase >= 0.17 && phase < 0.20) val = 1.65 * Math.sin(Math.PI * ((phase - 0.17) / 0.03));
                else if (phase >= 0.20 && phase < 0.22) val = -0.35 * Math.sin(Math.PI * ((phase - 0.20) / 0.022));
                else if (phase >= 0.35 && phase < 0.50) val = 0.22 * Math.sin(Math.PI * ((phase - 0.35) / 0.15));
                
                const flutterSawtooth = (Math.abs((tick * 6.5) % 1) - 0.5) * 0.25;
                return val + flutterSawtooth + (Math.random() - 0.5) * 0.01;
            }
            
            // --- MODE SINUSAL AVEC ANIMATION DE L'ALLONGEMENT DU QT EN 10 SECONDES ---
            timeInSinusal += dt;
            // Calcul du facteur de progression (va de 0.0 à 1.0 en 10 secondes)
            let progress = Math.min(timeInSinusal / transitionDuration, 1.0);

            dynamicBpm = baseBpm; 
            const secondsPerBeat = 60 / dynamicBpm;
            phaseTime += dt;
            
            if (phaseTime >= secondsPerBeat) phaseTime = 0;
            const phase = phaseTime / secondsPerBeat;
            let val = 0;
            
            // Interpolation dynamique des bornes temporelles des ondes en fonction de "progress"
            let qStart = 0.15;
            let qEnd   = 0.17 + (0.01 * progress);                      // Glisse de 0.17 à 0.18
            let rEnd   = 0.20 + (0.04 * progress);                      // Glisse de 0.20 à 0.24
            let sEnd   = 0.22 + (0.05 * progress);                      // Glisse de 0.22 à 0.27
            let tStart = 0.35 + (0.13 * progress);                      // Glisse de 0.35 à 0.48
            let tEnd   = 0.52 + (0.13 * progress);                      // Glisse de 0.52 à 0.65

            // Amplitudes qui s'écrasent un tout petit peu quand le QRS s'élargit
            let rAmp   = 1.65 - (0.20 * progress);                      // R descend de 1.65 à 1.45

            if (phase >= 0.05 && phase < 0.12) {
                val = 0.12 * Math.sin(Math.PI * ((phase - 0.05) / 0.07)); // Onde P (fixe)
            }
            else if (phase >= qStart && phase < qEnd) {
                val = -0.5 * Math.sin(Math.PI * ((phase - qStart) / (qEnd - qStart))); // Onde Q
            }
            else if (phase >= qEnd && phase < rEnd) {
                val = rAmp * Math.sin(Math.PI * ((phase - qEnd) / (rEnd - qEnd))); // Onde R
            }
            else if (phase >= rEnd && phase < sEnd) {
                val = -0.3 * Math.sin(Math.PI * ((phase - rEnd) / (sEnd - rEnd))); // Onde S
            }
            else if (phase >= tStart && phase < tEnd) {
                val = 0.25 * Math.sin(Math.PI * ((phase - tStart) / (tEnd - tStart))); // Onde T repoussée
            }
            
            return val + (Math.random() - 0.5) * 0.01;
        }
        
        function updateScope() {
            const nextPoint = generateEcgPoint();
            dataPoints.push(isNaN(nextPoint) ? 0 : nextPoint); 
            dataPoints.shift(); 
            ecgChart.update('none');
            
            const mode = rythmeSelect.value;
            if (mode === 'asystolie' || isTransitioning) { 
                fcValue.innerText = "0"; fcValue.style.color = "#ff4444"; 
            } else if (mode === 'fv' || mode === 'torsade') { 
                fcValue.innerText = "---"; fcValue.style.color = "#ffcc00"; 
            } else if (mode === 'fa') {
                fcValue.innerText = Math.round(dynamicBpm + (Math.random() - 0.5) * 12); 
                fcValue.style.color = "#ff9900";
            } else { 
                fcValue.innerText = Math.round(dynamicBpm); fcValue.style.color = "#00ffcc"; 
            }
            
            animationFrameId = requestAnimationFrame(updateScope);
        }
        
        bpmSlider.addEventListener('input', () => bpmLabel.innerText = `Fréquence cible : ${bpmSlider.value} BPM`);
        
        btnCharge.addEventListener('click', () => { 
            if(isTransitioning) return;
            isCharged = true; defibStatus.innerText = "⚠️ CHARGÉ ! ⚠️"; defibStatus.style.color = "#ff4444"; btnShock.disabled = false; btnShock.classList.add('charged'); 
        });
        
        btnShock.addEventListener('click', () => {
            if (!isCharged) return;
            const currentMode = rythmeSelect.value;
            if (currentMode === 'fv' || currentMode === 'tv' || currentMode === 'torsade') {
                isTransitioning = true;
                defibStatus.innerText = "⚡ CHOC DÉLIVRÉ - SIDÉRATION MYOCARDIQUE";
                defibStatus.style.color = "#ff4444";
                rythmeSelect.disabled = true; bpmSlider.disabled = true;

                setTimeout(() => {
                    isTransitioning = false;
                    rythmeSelect.value = 'sinusal';
                    timeInSinusal = 0; // Reset l'allongement lors de la réanimation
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
        
        if(animationFrameId) cancelAnimationFrame(animationFrameId);
        animationFrameId = requestAnimationFrame(updateScope);
    </script>
</body>
</html>
"""

display(HTML(html_code))

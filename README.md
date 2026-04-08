<!DOCTYPE html>
<html lang="ku" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Engineer Saman Omer | Pro Dashboard</title>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Tajawal:wght@400;700;900&display=swap');

        :root {
            --gold: #d4af37;
            --gold-bright: #fcd34d;
            --dark-bg: #0f172a;
            --glass-bg: rgba(255, 255, 255, 0.05);
            --glass-border: rgba(255, 255, 255, 0.1);
        }

        body {
            font-family: 'Tajawal', sans-serif;
            background: var(--dark-bg);
            background-image: 
                linear-gradient(rgba(15, 23, 42, 0.85), rgba(15, 23, 42, 0.95)),
                url('https://images.unsplash.com/photo-1581094794329-c8112a89af12?q=80&w=2070');
            background-size: cover;
            background-attachment: fixed;
            background-position: center;
            color: #f8fafc;
            margin: 0;
            padding: 0;
            min-height: 100vh;
        }

        .container {
            max-width: 500px;
            margin: 0 auto;
            padding: 20px;
        }

        /* Profile Header */
        .profile-card {
            text-align: center;
            padding: 30px 20px;
            background: var(--glass-bg);
            backdrop-filter: blur(15px);
            border: 1px solid var(--glass-border);
            border-radius: 30px;
            margin-bottom: 25px;
            box-shadow: 0 20px 50px rgba(0,0,0,0.3);
        }

        .profile-img {
            width: 80px;
            height: 80px;
            background: linear-gradient(45deg, var(--gold), #fef3c7);
            border-radius: 50%;
            margin: 0 auto 15px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 35px;
            box-shadow: 0 0 20px rgba(212, 175, 55, 0.4);
        }

        h1 {
            margin: 0;
            font-size: 26px;
            font-weight: 900;
            color: var(--gold-bright);
            text-transform: uppercase;
            letter-spacing: 1px;
        }

        .subtitle {
            font-size: 14px;
            opacity: 0.7;
            margin-top: 5px;
            font-weight: 400;
        }

        /* Modern Tabs */
        .nav-grid {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 10px;
            margin-bottom: 25px;
        }

        .nav-item {
            background: var(--glass-bg);
            border: 1px solid var(--glass-border);
            padding: 15px 5px;
            border-radius: 15px;
            text-align: center;
            cursor: pointer;
            transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
            font-size: 13px;
            font-weight: 700;
        }

        .nav-item.active {
            background: var(--gold);
            color: var(--dark-bg);
            border-color: var(--gold);
            transform: translateY(-5px);
            box-shadow: 0 10px 20px rgba(212, 175, 55, 0.3);
        }

        /* Tool Cards */
        .tool-card {
            background: rgba(255, 255, 255, 0.03);
            backdrop-filter: blur(20px);
            border: 1px solid var(--glass-border);
            border-radius: 25px;
            padding: 25px;
            display: none;
            animation: fadeIn 0.5s ease;
        }

        .tool-card.active { display: block; }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(10px); }
            to { opacity: 1; transform: translateY(0); }
        }

        h2 {
            font-size: 18px;
            margin-bottom: 20px;
            color: var(--gold-bright);
            border-right: 4px solid var(--gold);
            padding-right: 15px;
        }

        .input-group { margin-bottom: 15px; }

        label {
            display: block;
            font-size: 13px;
            margin-bottom: 8px;
            opacity: 0.8;
            padding-right: 5px;
        }

        input, select {
            width: 100%;
            background: rgba(0, 0, 0, 0.2);
            border: 1px solid var(--glass-border);
            padding: 15px;
            border-radius: 12px;
            color: white;
            font-family: inherit;
            font-size: 15px;
            box-sizing: border-box;
        }

        input:focus {
            outline: none;
            border-color: var(--gold);
            background: rgba(0, 0, 0, 0.4);
        }

        .calc-btn {
            width: 100%;
            background: linear-gradient(45deg, var(--gold), #b8860b);
            color: var(--dark-bg);
            border: none;
            padding: 16px;
            border-radius: 12px;
            font-weight: 900;
            font-size: 16px;
            cursor: pointer;
            margin-top: 10px;
            transition: 0.3s;
        }

        .calc-btn:hover { filter: brightness(1.2); }

        .result-box {
            margin-top: 20px;
            background: rgba(212, 175, 55, 0.1);
            border-radius: 15px;
            padding: 15px;
            border: 1px dashed var(--gold);
            display: none;
        }

        .res-row {
            display: flex;
            justify-content: space-between;
            margin-bottom: 8px;
            font-size: 14px;
        }

        .res-row span:last-child {
            color: var(--gold-bright);
            font-weight: 900;
        }
    </style>
</head>
<body>

<div class="container">
    <div class="profile-card">
        <div class="profile-img">👷‍♂️</div>
        <h1>Eng. Saman Omer</h1>
        <div class="subtitle">Civil Engineering Professional Tools</div>
    </div>

    <div class="nav-grid">
        <div class="nav-item active" onclick="switchTab('con', this)">کۆنکرێت</div>
        <div class="nav-item" onclick="switchTab('road', this)">ڕێگاوبان</div>
        <div class="nav-item" onclick="switchTab('lab', this)">تاقیگە</div>
    </div>

    <div id="con" class="tool-card active">
        <h2>حیساباتی بڕی تێکەڵە</h2>
        <div class="input-group">
            <label>قەبارەی گشتی (m³)</label>
            <input type="number" id="vol" placeholder="بۆ نموونە: 10">
        </div>
        <div class="input-group">
            <label>ڕێژەی تێکەڵکردن (Ratio)</label>
            <select id="ratio">
                <option value="1:2:4">1:2:4 (Class C)</option>
                <option value="1:1.5:3">1:1.5:3 (Class B)</option>
            </select>
        </div>
        <button class="calc-btn" onclick="calcConcrete()">حیساب بکە</button>
        <div id="resC" class="result-box"></div>
    </div>

    <div id="road" class="tool-card">
        <h2>Superelevation Analysis</h2>
        <div class="input-group">
            <label>خێرایی دیزاین (km/h)</label>
            <input type="number" id="speed" placeholder="V">
        </div>
        <div class="input-group">
            <label>نیوەتیرەی کەوانە (m)</label>
            <input type="number" id="radius" placeholder="R">
        </div>
        <button class="calc-btn" onclick="calcRoad()">دۆزینەوەی (e)</button>
        <div id="resR" class="result-box"></div>
    </div>

    <div id="lab" class="tool-card">
        <h2>Jar Test Concentration</h2>
        <div class="input-group">
            <label>کێشی Alum (Gram)</label>
            <input type="number" id="alum" placeholder="Mass">
        </div>
        <div class="input-group">
            <label>قەبارەی ئاو (ml)</label>
            <input type="number" id="wVol" placeholder="Volume">
        </div>
        <button class="calc-btn" onclick="calcLab()">ئەنجام</button>
        <div id="resL" class="result-box"></div>
    </div>
</div>

<script>
    function switchTab(id, el) {
        document.querySelectorAll('.tool-card').forEach(c => c.classList.remove('active'));
        document.querySelectorAll('.nav-item').forEach(i => i.classList.remove('active'));
        document.getElementById(id).classList.add('active');
        el.classList.add('active');
    }

    function calcConcrete() {
        let v = document.getElementById('vol').value;
        if(!v) return;
        let dry = v * 1.54;
        let r = document.getElementById('ratio').value;
        let sum = r === "1:2:4" ? 7 : 5.5;
        let cem = (dry/sum)/0.035;
        let sand = (dry*(r==="1:2:4"?2:1.5)/sum);
        let gravel = (dry*(r==="1:2:4"?4:3)/sum);

        document.getElementById('resC').style.display = 'block';
        document.getElementById('resC').innerHTML = `
            <div class="res-row"><span>چیمەنتۆ (فەردە):</span><span>${cem.toFixed(1)}</span></div>
            <div class="res-row"><span>لم (m³):</span><span>${sand.toFixed(2)}</span></div>
            <div class="res-row"><span>چەو (m³):</span><span>${gravel.toFixed(2)}</span></div>
        `;
    }

    function calcRoad() {
        let v = document.getElementById('speed').value, r = document.getElementById('radius').value;
        if(!v || !r) return;
        let e = (v*v)/(127*r);
        document.getElementById('resR').style.display = 'block';
        document.getElementById('resR').innerHTML = `<div class="res-row"><span>ڕێژەی لاری (e):</span><span>% ${(e*100).toFixed(2)}</span></div>`;
    }

    function calcLab() {
        let a = document.getElementById('alum').value, w = document.getElementById('wVol').value;
        if(!a || !w) return;
        let c = (a*1000)/(w/1000);
        document.getElementById('resL').style.display = 'block';
        document.getElementById('resL').innerHTML = `<div class="res-row"><span>خەستی:</span><span>${c.toFixed(2)} mg/L</span></div>`;
    }
</script>

</body>
</html>

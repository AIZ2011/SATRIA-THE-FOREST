<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">
    <title>Legenda Ksatria Hutan Terkutuk | Pedang Suci</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            user-select: none;
        }

        body {
            min-height: 100vh;
            background: radial-gradient(circle at 20% 30%, #0d2f1f, #030e07);
            display: flex;
            justify-content: center;
            align-items: center;
            font-family: 'Cinema', 'Segoe UI', 'Poppins', 'MedievalSharp', cursive;
            padding: 24px;
        }

        /* Bungkus game dengan efek bingkai emas */
        .game-wrapper {
            background: #1e2a1c;
            border-radius: 72px;
            padding: 20px 24px 28px;
            box-shadow: 0 30px 40px rgba(0,0,0,0.7), inset 0 1px 4px rgba(255,245,180,0.3);
            border: 2px solid #c2a15b;
        }

        canvas {
            display: block;
            margin: 0 auto;
            border-radius: 48px;
            box-shadow: 0 20px 30px rgba(0,0,0,0.6), inset 0 0 0 3px rgba(255,235,150,0.3);
            cursor: crosshair;
            background: #172015;
        }

        /* panel info dengan gaya hutan dan kristal */
        .info-panel {
            display: flex;
            justify-content: space-between;
            gap: 22px;
            margin-top: 28px;
            margin-bottom: 24px;
            flex-wrap: wrap;
        }

        .card {
            background: rgba(20, 28, 12, 0.8);
            backdrop-filter: blur(12px);
            border-radius: 48px;
            padding: 12px 20px;
            flex: 1;
            text-align: center;
            border: 1px solid #e9c483;
            box-shadow: 0 6px 16px black;
        }

        .card h3 {
            font-size: 1rem;
            letter-spacing: 2px;
            color: #ffdd99;
            text-shadow: 0 2px 3px #1a2a0a;
            margin-bottom: 6px;
        }

        .stat-value {
            font-size: 2.2rem;
            font-weight: bold;
            background: linear-gradient(135deg, #fbdd7a, #ffaa33);
            background-clip: text;
            -webkit-background-clip: text;
            color: transparent;
        }

        .btn-group {
            display: flex;
            gap: 24px;
            justify-content: center;
            flex-wrap: wrap;
            margin-bottom: 10px;
        }

        .btn {
            background: radial-gradient(circle at 30% 20%, #e3b76c, #b46f2a);
            border: none;
            font-size: 1.25rem;
            font-weight: bold;
            padding: 12px 32px;
            border-radius: 80px;
            color: #241f12;
            font-family: 'Segoe UI', 'Poppins', sans-serif;
            cursor: pointer;
            transition: transform 0.08s linear, box-shadow 0.2s;
            box-shadow: 0 7px 0 #6a3c10;
        }
        .btn:active {
            transform: translateY(3px);
            box-shadow: 0 4px 0 #6a3c10;
        }
        .btn-sword {
            background: radial-gradient(circle at 30% 30%, #78c0a0, #2c7a4a);
            box-shadow: 0 7px 0 #194d2e;
            color: #faf0c5;
        }
        .btn-reset {
            background: radial-gradient(circle at 30% 20%, #6e7f5e, #2b3a22);
            box-shadow: 0 7px 0 #1f2f18;
        }

        .log-area {
            margin-top: 22px;
            background: #0e1a0be6;
            backdrop-filter: blur(8px);
            border-radius: 40px;
            padding: 12px 20px;
            max-height: 110px;
            overflow-y: auto;
            font-size: 0.9rem;
            font-weight: bold;
            color: #f3e1b3;
            border-left: 6px solid #b9a45c;
            font-family: monospace;
        }
        .log-entry {
            padding: 4px 0;
            border-bottom: 1px dashed #a7925a;
        }
        @keyframes slash {
            0% { text-shadow: 0 0 0 gold; transform: scale(1);}
            100% { text-shadow: 0 0 12px #ffcc55; transform: scale(1.02);}
        }
        .critical-log {
            color: #ff9f6e;
            animation: slash 0.2s ease;
        }
    </style>
</head>
<body>
<div>
    <div class="game-wrapper">
        <canvas id="gameCanvas" width="1000" height="550" style="width:100%; height:auto; max-width:1000px; aspect-ratio:1000/550"></canvas>

        <div class="info-panel">
            <div class="card"><h3>🗡️ KEKUATAN PEDANG LEGENDA</h3><div class="stat-value" id="powerStat">0</div></div>
            <div class="card"><h3>🌲 PENJAGA HUTAN TERKUTUK</h3><div class="stat-value" id="monsterNameDisplay">Shadow Stalker</div><div id="monsterHpText" style="font-size:1.2rem; color:#ffbc6e">❤️ HP: 0</div></div>
            <div class="card"><h3>🏅 KEMENANGAN EPIK</h3><div class="stat-value" id="winCountDisplay">0</div></div>
        </div>

        <div class="btn-group">
            <button class="btn" id="trainBtn">🌿 SEMADI ROH & LATIH PEDANG (+RNG)</button>
            <button class="btn btn-sword" id="attackBtn">⚡ SERANG DENGAN PEDANG LEGENDA! ⚡</button>
            <button class="btn btn-reset" id="resetBtn">🍂 RESET PETUALANGAN</button>
        </div>
        <div class="log-area" id="logMessages">
            <div class="log-entry">🏞️ Ksatria, hutan ini dikuasai monster buas! Pedang legenda ada di tanganmu.</div>
            <div class="log-entry">✨ Latih kekuatan pedang, lawan makhluk kegelapan yang meracuni alam.</div>
        </div>
    </div>
</div>

<script>
    (function(){
        // ------------------ LORE HUTAN YANG DIKUASAI MONSTER - BERTINGKAT RNG ------------------
        // Set monster dengan nuansa hutan gelap / roh jahat.
        const MONSTERS_FOREST = [
            { name: "🐺 Serigala Abadi", baseHp: 68, requiredPower: 28, aura: "#6f4e2e", desc: "Berkeliaran di semak beracun" },
            { name: "🌿 Treant Pembunuh", baseHp: 112, requiredPower: 52, aura: "#3d6b3a", desc: "Pohon hidup pemakan daging" },
            { name: "🕷️ Ratu Laba-laba Hutan", baseHp: 168, requiredPower: 82, aura: "#5e3a6b", desc: "Jaring mencekik" },
            { name: "👹 Orc Kepala Suku", baseHp: 235, requiredPower: 118, aura: "#8b5a2b", desc: "Kekuatan perang brutal" },
            { name: "🐉 Naga Hutan Belerang", baseHp: 320, requiredPower: 168, aura: "#b34e3a", desc: "Api hijau membakar rimba" },
            { name: "👑 Penyihir Kegelapan", baseHp: 440, requiredPower: 230, aura: "#3f2f5e", desc: "Penguasa bayangan hutan" }
        ];

        let currentMonsterIdx = 0;
        let currentMonsterHp = 0;
        let swordPower = 24;        // kekuatan pedang legenda awal (sudah cukup mystical)
        let totalWins = 0;
        let winStreakCounter = 0;

        // helper monster saat ini
        function getCurrentMonster() {
            return MONSTERS_FOREST[currentMonsterIdx % MONSTERS_FOREST.length];
        }

        // respawn monster (set HP penuh berdasarkan monster yang sedang aktif)
        function respawnMonster() {
            const m = getCurrentMonster();
            currentMonsterHp = m.baseHp;
            updateUI();
            addLog(`🌲 Roh hutan memanggil: ${m.name} (${m.desc}) muncul! ❤️ ${currentMonsterHp} HP | 🔰 Kekuatan minimal: ${m.requiredPower}`, "#e7c785");
        }

        // Update semua teks UI
        function updateUI() {
            document.getElementById("powerStat").innerText = Math.floor(swordPower);
            const monster = getCurrentMonster();
            document.getElementById("monsterNameDisplay").innerHTML = `${monster.name}`;
            document.getElementById("monsterHpText").innerHTML = `❤️ HP: ${Math.max(0, currentMonsterHp)} / ${monster.baseHp}  |  🛡️ req:${monster.requiredPower}`;
            document.getElementById("winCountDisplay").innerText = totalWins;
        }

        // Sistem damage pedang legenda (RNG + syarat power)
        function calculateSwordDamage() {
            const monster = getCurrentMonster();
            const required = monster.requiredPower;
            const power = swordPower;
            // Base damage: pedang legenda memiliki base 18~35 + scaling 0~20 dari power
            let baseDamage = 18 + Math.floor(power / 6);
            let randomAdd = Math.floor(Math.random() * (28 + Math.floor(power / 5))) + 7;
            let damage = baseDamage + randomAdd;
            let crit = false;
            let effectMsg = "";
            
            // Jika power kurang dari required => damage berkurang drastis, bahkan bisa gagal (hutan mengutuk)
            if (power < required) {
                let deficit = required - power;
                let missChance = Math.min(0.55, deficit / 70);
                if (Math.random() < missChance) {
                    addLog(`😖 Pedang legenda menolak! Kekuatanmu (${power}) belum cukup menghadapi aura ${monster.name}. Serangan gagal!`, "#e0a878");
                    return 0;
                }
                let reduction = Math.min(0.7, deficit / (required + 15) * 1.3);
                damage = Math.floor(damage * (1 - reduction));
                effectMsg = ` (kekuatan kurang -${Math.round(reduction*100)}% damage)`;
            } else {
                // power memenuhi => bonus damage + critical tinggi
                let bonus = 1 + Math.min(0.85, (power - required) / (required + 20) * 1.2);
                damage = Math.floor(damage * bonus);
                if (Math.random() < 0.28) {
                    crit = true;
                    damage = Math.floor(damage * 1.85);
                    effectMsg = " 💢 PEDANG LEGENDA BERSINAR! SERANGAN KRITIS! 💢";
                } else if (Math.random() < 0.2) {
                    effectMsg = " 🍃 Angin hutan membantu seranganmu!";
                }
            }
            damage = Math.max(7, damage);
            return { dmg: damage, isCritical: crit, msg: effectMsg };
        }

        // Logging cantik
        function addLog(msg, colorHint = "#f0cf8c") {
            const logDiv = document.getElementById("logMessages");
            const entry = document.createElement("div");
            entry.className = "log-entry";
            entry.style.color = colorHint;
            entry.innerHTML = `🌲 ${msg}`;
            logDiv.appendChild(entry);
            logDiv.scrollTop = logDiv.scrollHeight;
            while(logDiv.children.length > 55) logDiv.removeChild(logDiv.firstChild);
        }

        // Aksi serangan utama
        function attackAction() {
            if (currentMonsterHp <= 0) {
                addLog(`⚠️ Monster sudah tumbang! Hutan bergemuruh... Pilih reset atau lanjut serang akan memunculkan monster baru.`, "#ffbe86");
                if (currentMonsterHp <= 0) respawnMonster();
                updateUI();
                drawCanvas();
                return;
            }
            const monster = getCurrentMonster();
            const { dmg, isCritical, msg } = calculateSwordDamage();
            if (dmg === 0) {
                updateUI();
                drawCanvas();
                return;
            }
            
            let realDmg = dmg;
            currentMonsterHp = Math.max(0, currentMonsterHp - realDmg);
            let critText = isCritical ? "✨🔥✨" : "🗡️";
            addLog(`${critText} Serangan pedang legenda: ${realDmg} damage!${msg} (Sisa HP ${currentMonsterHp})`, isCritical ? "#ffa559" : "#e9cf8c");
            
            // cek kematian monster
            const wasDead = (currentMonsterHp <= 0);
            if (wasDead) {
                // kemenangan epic
                const defeated = monster;
                let powerGain = Math.floor(Math.random() * 28) + 18; // 18~45
                swordPower += powerGain;
                totalWins++;
                winStreakCounter++;
                addLog(`🏆✨ KEMENANGAN! ${defeated.name} roboh! +${powerGain} kekuatan pedang. (Total kemenangan: ${totalWins})`, "#ffdf99");
                // monster berikutnya (semakin gelap)
                currentMonsterIdx++;
                const nextMonster = getCurrentMonster();
                currentMonsterHp = nextMonster.baseHp;
                // bonus streak
                if (winStreakCounter >= 2 && (winStreakCounter % 2 === 0)) {
                    let streakBonus = 12;
                    swordPower += streakBonus;
                    addLog(`🌿 Jiwa hutan memberkati streak! +${streakBonus} kekuatan tambahan!`, "#bbffaa");
                }
                updateUI();
                addLog(`🌑 Hutan mencekam... monster baru: ${nextMonster.name} (${nextMonster.desc}) | Kekuatan minimal ${nextMonster.requiredPower}`, "#f5cb8b");
                drawCanvas();
                return;
            }
            
            // MONSTER BALAS MENYERANG (mekanisme lingkungan hutan menguras kekuatan pedang jika power kurang)
            if (!wasDead) {
                const required = monster.requiredPower;
                if (swordPower < required) {
                    let drain = Math.floor(Math.random() * (required - swordPower + 12)) + 4;
                    swordPower = Math.max(8, swordPower - drain);
                    addLog(`💀 Aura kegelapan ${monster.name} menyedot kekuatan pedang! -${drain} power (kekuatan sekarang ${swordPower})`, "#ec9a6c");
                } else {
                    // meskipun power cukup, hutan masih bisa sedikit mengganggu (10%)
                    if (Math.random() < 0.2) {
                        let minor = Math.floor(Math.random() * 7) + 1;
                        swordPower = Math.max(8, swordPower - minor);
                        addLog(`🍂 Duri beracun hutan melemahkanmu sedikit: -${minor} power`, "#be9e6b");
                    } else {
                        addLog(`🌱 Pedang legenda memancarkan cahaya, monster tidak berani menyerang balik!`, "#a9d67b");
                    }
                }
                // efek jika HP monster setengah mati
                if (currentMonsterHp > 0 && currentMonsterHp < monster.baseHp * 0.25) {
                    addLog(`😤 ${monster.name} mengamuk sekarat, hutan bergetar! Bertahanlah!`, "#ffb37c");
                }
            }
            if (swordPower < 8) swordPower = 8;
            updateUI();
            drawCanvas();
        }

        // Latihan / meditasi pedang (RNG)
        function trainSword() {
            let gain = Math.floor(Math.random() * 32) + 12;  // 12~43
            swordPower += gain;
            addLog(`🌄 Ksatria berlatih di bawah pohon purba +${gain} kekuatan pedang (total: ${swordPower})`, "#fff0b5");
            if (swordPower > 700) swordPower = 700;
            updateUI();
            drawCanvas();
            // efek interaksi monster
            if(Math.random() < 0.2) {
                addLog(`👁️ Mata merah mengintai dari balik dedaunan... monster penasaran dengan latihanmu.`, "#caa87b");
            }
        }
        
        // Reset total petualangan
        function resetAdventure() {
            swordPower = 24;
            totalWins = 0;
            winStreakCounter = 0;
            currentMonsterIdx = 0;
            const firstMonster = MONSTERS_FOREST[0];
            currentMonsterHp = firstMonster.baseHp;
            updateUI();
            addLog(`🍃 Ksatria memulai kembali petualangan suci. Pedang legenda bersinar redup (${swordPower} power). Hutan kembali digelapkan ${firstMonster.name}.`, "#fee1a3");
            drawCanvas();
        }

        // ======================== CANVAS SUPER HD: LINGKUNGAN HUTAN + MONSTER + KSATRIA ========================
        const canvas = document.getElementById("gameCanvas");
        const ctx = canvas.getContext("2d");
        
        function drawForestBackground() {
            // Gradasi hutan gelap + kabut
            const grad = ctx.createLinearGradient(0, 0, 0, 550);
            grad.addColorStop(0, "#1e381c");
            grad.addColorStop(0.6, "#0a1f0e");
            ctx.fillStyle = grad;
            ctx.fillRect(0, 0, 1000, 550);
            // pohon-pohon besar
            for(let i=0; i<18; i++) {
                let x = 40 + i*70 + Math.sin(i)*20;
                let h = 180 + Math.sin(i)*40;
                ctx.fillStyle = "#2b4524";
                ctx.shadowBlur = 8;
                ctx.fillRect(x, 350-h, 28, h);
                ctx.fillStyle = "#386a2b";
                ctx.beginPath();
                ctx.arc(x+14, 350-h-12, 22, 0, Math.PI*2);
                ctx.fill();
            }
            // rumput & semak
            ctx.fillStyle = "#2b5622";
            for (let s=0; s<40; s++) {
                ctx.beginPath();
                ctx.moveTo(s*30, 510);
                ctx.quadraticCurveTo(s*30+15, 480, s*30+30, 510);
                ctx.fill();
            }
            // kabut
            ctx.globalAlpha = 0.25;
            for(let k=0;k<35;k++) {
                ctx.fillStyle = `rgba(190,210,130,${Math.random()*0.3})`;
                ctx.beginPath();
                ctx.ellipse(150+Math.random()*700, 400+Math.random()*100, 45, 28, 0, 0, Math.PI*2);
                ctx.fill();
            }
            ctx.globalAlpha = 1;
            ctx.shadowBlur = 0;
        }
        
        function drawKnight() {
            let kx = 210, ky = 380;
            // armor legendaris
            ctx.shadowBlur = 12;
            ctx.shadowColor = "#c5a247";
            ctx.fillStyle = "#9cb27c";
            ctx.beginPath();
            ctx.ellipse(kx, ky-22, 28, 40, 0, 0, Math.PI*2);
            ctx.fill();
            ctx.fillStyle = "#dbba6a";
            ctx.beginPath();
            ctx.ellipse(kx, ky-45, 22, 26, 0, 0, Math.PI*2);
            ctx.fill();
            // helm dengan mahkota hutan
            ctx.fillStyle = "#ac8e54";
            ctx.fillRect(kx-20, ky-70, 40, 32);
            ctx.fillStyle = "#dfc28c";
            ctx.fillRect(kx-12, ky-80, 24, 20);
            // visor
            ctx.fillStyle = "#221c12";
            ctx.fillRect(kx-8, ky-70, 16, 10);
            // PEDANG LEGENDA (detail sinar)
            ctx.beginPath();
            ctx.moveTo(kx+32, ky-55);
            ctx.lineTo(kx+80, ky-92);
            ctx.lineTo(kx+84, ky-84);
            ctx.fillStyle = "#ffdfaa";
            ctx.fill();
            ctx.fillStyle = "#fff7cf";
            ctx.font = "bold 32px 'Segoe UI'";
            ctx.fillText("⚔️", kx+48, ky-72);
            // nama kekuatan
            ctx.font = "bold 18px 'MedievalSharp'";
            ctx.fillStyle = "#ffeaac";
            ctx.fillText(`⚡${Math.floor(swordPower)}`, kx-16, ky-95);
            // jubah
            ctx.fillStyle = "#416e39";
            ctx.fillRect(kx-22, ky-20, 44, 35);
        }
        
        function drawMonster() {
            const monster = getCurrentMonster();
            let mx = 740, my = 380;
            // aura monster gelap
            ctx.shadowBlur = 18;
            ctx.shadowColor = "#9a4e2a";
            ctx.fillStyle = monster.aura;
            ctx.beginPath();
            ctx.ellipse(mx, my-20, 48, 58, 0, 0, Math.PI*2);
            ctx.fill();
            // mata merah menyala
            ctx.fillStyle = "#d43f1f";
            ctx.beginPath();
            ctx.arc(mx-22, my-42, 12, 0, Math.PI*2);
            ctx.arc(mx+22, my-42, 12, 0, Math.PI*2);
            ctx.fill();
            ctx.fillStyle = "#f9e05e";
            ctx.beginPath();
            ctx.arc(mx-24, my-44, 5, 0, Math.PI*2);
            ctx.arc(mx+20, my-44, 5, 0, Math.PI*2);
            ctx.fill();
            ctx.fillStyle = "black";
            ctx.beginPath();
            ctx.arc(mx-27, my-46, 2, 0, Math.PI*2);
            ctx.arc(mx+17, my-46, 2, 0, Math.PI*2);
            ctx.fill();
            // tanduk/taring
            ctx.fillStyle = "#5e3a24";
            ctx.fillRect(mx-40, my-70, 14, 42);
            ctx.fillRect(mx+26, my-70, 14, 42);
            // HP bar bergaya
            let hpPercent = currentMonsterHp / monster.baseHp;
            ctx.fillStyle = "#5c2e1c";
            ctx.fillRect(mx-85, my+20, 170, 22);
            ctx.fillStyle = "#c06030";
            ctx.fillRect(mx-85, my+20, 170 * hpPercent, 22);
            ctx.fillStyle = "#f9dd9b";
            ctx.font = "bold 14px monospace";
            ctx.fillText(`❤️ ${currentMonsterHp} / ${monster.baseHp}`, mx-35, my+42);
            ctx.font = "bold 17px 'Segoe UI'";
            ctx.fillStyle = "#ffcf9a";
            ctx.fillText(`${monster.name}`, mx-65, my-55);
            ctx.font = "italic 14px";
            ctx.fillStyle = "#ffae70";
            ctx.fillText(`🔰 req power: ${monster.requiredPower}`, mx-55, my+65);
            // efek aura gelap
            ctx.globalAlpha = 0.5;
            for (let p=0;p<15;p++) {
                ctx.fillStyle = `rgba(70,30,20,0.7)`;
                ctx.beginPath();
                ctx.arc(mx-30+Math.random()*60, my-15+Math.random()*40, Math.random()*9, 0, Math.PI*2);
                ctx.fill();
            }
            ctx.globalAlpha = 1;
        }
        
        function drawEnvironmentEffects() {
            // cahaya matahari tembus hutan
            for (let i=0;i<12;i++) {
                ctx.beginPath();
                ctx.moveTo(100+i*70, 0);
                ctx.lineTo(30+i*80, 250);
                ctx.lineTo(80+i*75, 280);
                ctx.fillStyle = `rgba(220,210,120,0.08)`;
                ctx.fill();
            }
            // partikel melayang (spora hutan)
            for(let f=0;f<45;f++) {
                ctx.fillStyle = `rgba(200,210,100,${Math.random()*0.4})`;
                ctx.beginPath();
                ctx.arc(60+Math.random()*880, 400+Math.random()*140, Math.random()*4+1, 0, Math.PI*2);
                ctx.fill();
            }
            // kondisi peringatan jika power kurang
            const monster = getCurrentMonster();
            if (swordPower < monster.requiredPower) {
                ctx.font = "bold 24px 'Segoe UI'";
                ctx.fillStyle = "#ff9370";
                ctx.shadowBlur = 10;
                ctx.fillText("⚠️ PEDANG LEMAH! LATIH ROHMU! ⚠️", 340, 520);
            } else {
                ctx.font = "bold 22px 'Cinema'";
                ctx.fillStyle = "#c1ffb0";
                ctx.fillText("✨ Cahaya pedang menyala ✨", 380, 515);
            }
            ctx.shadowBlur = 0;
        }
        
        function drawCanvas() {
            if(!ctx) return;
            ctx.clearRect(0,0,1000,550);
            drawForestBackground();
            drawKnight();
            drawMonster();
            drawEnvironmentEffects();
            // tambahan hiasan kabut
            ctx.globalAlpha = 0.23;
            for(let mist=0;mist<18;mist++) {
                ctx.fillStyle = `rgba(170,200,120,0.2)`;
                ctx.beginPath();
                ctx.ellipse(120+mist*55, 490, 70, 28, 0, 0, Math.PI*2);
                ctx.fill();
            }
            ctx.globalAlpha = 1;
        }
        
        // Animation frame update berkala
        function animateCanvas() {
            drawCanvas();
            requestAnimationFrame(animateCanvas);
        }
        
        // event handler
        document.getElementById("trainBtn").addEventListener("click", () => trainSword());
        document.getElementById("attackBtn").addEventListener("click", () => attackAction());
        document.getElementById("resetBtn").addEventListener("click", () => resetAdventure());
        
        function initGame() {
            resetAdventure();
            animateCanvas();
        }
        
        initGame();
    })();
</script>
</body>
</html>

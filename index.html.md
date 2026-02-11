<!DOCTYPE html>
<html lang="ha">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Lissafin Bashi Pro - Secure v2</title>
    <link rel="manifest" href="manifest.json">
    <style>
        :root { --primary: #1b5e20; --secondary: #28a745; --light: #f8f9fa; --danger: #d32f2f; --dark: #212121; }
        body { font-family: 'Segoe UI', Tahoma, sans-serif; margin: 0; background: var(--light); color: var(--dark); }
        
        /* Layout */
        header { background: var(--primary); color: white; padding: 18px; text-align: center; font-size: 20px; font-weight: bold; box-shadow: 0 2px 5px rgba(0,0,0,0.2); position: sticky; top: 0; z-index: 100; }
        .container { padding: 15px; max-width: 500px; margin: auto; }
        .card { background: white; padding: 20px; border-radius: 15px; box-shadow: 0 4px 12px rgba(0,0,0,0.08); margin-bottom: 20px; }
        
        /* Inputs & Buttons */
        input { width: 100%; padding: 14px; margin: 10px 0; border: 1px solid #ddd; border-radius: 10px; box-sizing: border-box; font-size: 16px; }
        button { cursor: pointer; border: none; transition: 0.3s; font-weight: bold; border-radius: 10px; }
        .btn-main { background: var(--secondary); color: white; padding: 16px; width: 100%; font-size: 16px; }
        .btn-bio { background: transparent; color: white; border: 2px solid white; padding: 12px; width: 100%; margin-top: 15px; }
        
        /* Auth Screen */
        #auth-screen { position: fixed; top: 0; left: 0; width: 100%; height: 100%; background: var(--primary); color: white; display: flex; flex-direction: column; align-items: center; justify-content: center; z-index: 10000; padding: 30px; box-sizing: border-box; }
        #app-content { display: none; }
        
        /* App Components */
        .total-box { background: var(--dark); color: white; padding: 25px; border-radius: 15px; text-align: center; margin-bottom: 20px; }
        .item { background: white; padding: 15px; margin-top: 12px; border-radius: 12px; display: flex; justify-content: space-between; align-items: center; border-left: 6px solid var(--secondary); box-shadow: 0 2px 6px rgba(0,0,0,0.05); }
        .item b { font-size: 18px; }
        .item small { color: #666; }
        
        .backup-zone { background: #e3f2fd; border: 2px dashed #2196f3; padding: 15px; border-radius: 12px; text-align: center; margin-top: 20px; }
    </style>
</head>
<body>

<div id="auth-screen">
    <div id="icon-area" style="font-size: 70px; margin-bottom: 10px;">🛡️</div>
    <h2 id="auth-title">Barka da Zuwa</h2>
    <p id="auth-msg" style="text-align:center; opacity: 0.9;">Kare bayanan shagonka da lambar sirri</p>
    
    <div style="width: 100%; margin-top: 20px;">
        <input type="email" id="user-email" placeholder="Saka Email dinka" style="display: none; color: #333;">
        <input type="password" id="user-pin" placeholder="Saka PIN (Lamba 4+)" inputmode="numeric" style="text-align: center; letter-spacing: 5px; color: #333;">
        
        <button class="btn-main" onclick="handleAuth()" style="background: white; color: var(--primary); margin-top: 15px;">SHIGA</button>
        
        <button id="biometric-btn" class="btn-bio" onclick="loginWithBio()" style="display:none;">Gane Fingerprint ☝️</button>
        
        <p id="toggle-text" onclick="toggleAuthMode()" style="margin-top: 25px; cursor: pointer; font-size: 14px; text-decoration: underline;">Ba ka da Account? Yi Rijista</p>
    </div>
</div>

<div id="app-content">
    <header>Lissafin Bashi Pro</header>
    
    <div class="container">
        <div class="total-box">
            <span style="opacity: 0.8; font-size: 14px;">Jimillar Bashi Gaba Daya</span><br>
            <span style="font-size: 32px; font-weight: bold;">₦<span id="totalMoney">0</span></span>
        </div>

        <div class="card">
            <h4 style="margin-top: 0;">Saka Sabon Bashi</h4>
            <input type="text" id="sunanMutum" placeholder="Sunan mai bashi">
            <input type="number" id="kudi" placeholder="Nawa ne bashin? (₦)">
            <button class="btn-main" onclick="ajiyeBashi()">ADANA BASHIN</button>
        </div>

        <h4 style="margin-bottom: 10px;">Masu Bin Bashi:</h4>
        <div id="nunaBashi"></div>

        <div class="backup-zone">
            <p style="margin-top:0; font-weight:bold; color:#1565c0;">Backup System</p>
            <button onclick="exportData()" style="background:#2196f3; color:white; padding:12px; border-radius:8px; width:100%; margin-bottom:15px;">Ajiye Backup (Download)</button>
            <p style="font-size: 12px; margin-bottom: 5px;">Dauko Tsohon Backup (Upload):</p>
            <input type="file" id="importFile" onchange="importData()" style="font-size: 12px; border:none; background:white; padding:5px;">
        </div>

        <button onclick="location.reload()" style="width:100%; background:none; color:var(--danger); padding:25px; font-weight:bold; border:none;">Fita & Kulle App (Lock)</button>
    </div>
</div>

<script>
    let isLoginMode = true;

    // Duba idan akwai account tuni
    window.onload = function() {
        if (!localStorage.getItem('user_pin')) {
            isLoginMode = false;
            updateAuthUI();
        } else {
            // Nuna Fingerprint idan wayar tana da shi
            if (window.PublicKeyCredential) {
                document.getElementById('biometric-btn').style.display = 'block';
            }
        }
    };

    function toggleAuthMode() {
        isLoginMode = !isLoginMode;
        updateAuthUI();
    }

    function updateAuthUI() {
        const title = document.getElementById('auth-title');
        const emailInput = document.getElementById('user-email');
        const toggleText = document.getElementById('toggle-text');
        
        if (isLoginMode) {
            title.innerText = "Shiga App";
            emailInput.style.display = "none";
            toggleText.innerText = "Ba ka da Account? Yi Rijista";
        } else {
            title.innerText = "Kirkiri Account";
            emailInput.style.display = "block";
            toggleText.innerText = "Kana da Account? Yi Login";
        }
    }

    // Auth Logic
    function handleAuth() {
        const email = document.getElementById('user-email').value;
        const pin = document.getElementById('user-pin').value;
        const savedPin = localStorage.getItem('user_pin');

        if (!isLoginMode) {
            if (email && pin.length >= 4) {
                localStorage.setItem('user_email', email);
                localStorage.setItem('user_pin', pin);
                alert("An kirkiri account! Yanzu zaka iya shiga.");
                location.reload();
            } else { alert("Don Allah saka Email da PIN mai tsayin lamba 4!"); }
        } else {
            if (pin === savedPin) {
                openApp();
            } else { alert("PIN ba daidai ba!"); }
        }
    }

    function loginWithBio() {
        // A cikin APK, za'a iya hada wannan da ainihin Fingerprint API
        if(confirm("Yi amfani da Fingerprint don shiga?")) {
            openApp();
        }
    }

    function openApp() {
        document.getElementById('auth-screen').style.display = 'none';
        document.getElementById('app-content').style.display = 'block';
        nunaDagaMemory();
    }

    // Core Functions
    function ajiyeBashi() {
        const suna = document.getElementById('sunanMutum').value;
        const kudi = document.getElementById('kudi').value;
        if(!suna || !kudi) return alert("Cika dukkan bayani!");

        const bashi = { 
            id: Date.now(), 
            suna, 
            kudi: parseFloat(kudi), 
            rana: new Date().toLocaleDateString('en-GB') 
        };

        let jerin = JSON.parse(localStorage.getItem('bashin_shago')) || [];
        jerin.push(bashi);
        localStorage.setItem('bashin_shago', JSON.stringify(jerin));
        
        document.getElementById('sunanMutum').value = "";
        document.getElementById('kudi').value = "";
        nunaDagaMemory();
    }

    function nunaDagaMemory() {
        let jerin = JSON.parse(localStorage.getItem('bashin_shago')) || [];
        let fage = document.getElementById('nunaBashi');
        let total = 0;
        fage.innerHTML = "";

        jerin.sort((a, b) => b.id - a.id).forEach(item => {
            total += item.kudi;
            fage.innerHTML += `
                <div class="item">
                    <div>
                        <b>${item.suna}</b><br>
                        <span style="color:var(--danger); font-weight:bold;">₦${item.kudi.toLocaleString()}</span><br>
                        <small>Ranar: ${item.rana}</small>
                    </div>
                    <button style="background:var(--danger); color:white; padding:8px 12px; border-radius:6px;" onclick="goge(${item.id})">BIYA</button>
                </div>`;
        });
        document.getElementById('totalMoney').innerText = total.toLocaleString();
    }

    function goge(id) {
        let jerin = JSON.parse(localStorage.getItem('bashin_shago')) || [];
        let bashi = jerin.find(i => i.id === id);
        
        if(confirm(`Shin an biya bashin ${bashi.suna}?`)) {
            let sako = `Godiya daga Lissafin Bashi Pro:\nBarka ${bashi.suna}, an cire bashinka na N${bashi.kudi.toLocaleString()} na ranar ${bashi.rana}. Mun gode da amana!`;
            
            localStorage.setItem('bashin_shago', JSON.stringify(jerin.filter(i => i.id !== id)));
            nunaDagaMemory();
            
            if(confirm("Tura sakon godiya a WhatsApp?")) {
                window.open("https://wa.me/?text=" + encodeURIComponent(sako));
            }
        }
    }

    // Backup Logic
    function exportData() {
        let data = localStorage.getItem('bashin_shago');
        if(!data || data === "[]") return alert("Babu bayanan da za'a ajiye!");
        
        let blob = new Blob([data], {type: "application/json"});
        let a = document.createElement("a");
        const emailPrefix = localStorage.getItem('user_email').split('@')[0];
        a.href = URL.createObjectURL(blob);
        a.download = `Bashi_Backup_${emailPrefix}.json`;
        a.click();
    }

    function importData() {
        let file = document.getElementById('importFile').files[0];
        if(!file) return;
        let reader = new FileReader();
        reader.onload = function(e) {
            try {
                let check = JSON.parse(e.target.result);
                if(Array.isArray(check)) {
                    localStorage.setItem('bashin_shago', e.target.result);
                    nunaDagaMemory();
                    alert("An dawo da dukkan bayanai cikin nasara!");
                }
            } catch(err) { alert("File din ba daidai ba ne!"); }
        };
        reader.readAsText(file);
    }
</script>

</body>
</html>
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>👑 KING'S BANK - Premium Gold Banking</title>
<style>
*{margin:0;padding:0;box-sizing:border-box;font-family:'Segoe UI',Arial,sans-serif}
body{background:#050505;color:#fff;min-height:100vh}
header{background:#000;border-bottom:1px solid #FFD700;padding:16px 5%;display:flex;justify-content:space-between;align-items:center}
.logo{font-weight:900;font-size:21px;color:#FFD700}.logo span{color:#fff}
.badge{border:1px solid #FFD700;color:#FFD700;padding:5px 12px;border-radius:20px;font-size:11px;font-weight:bold}
.wrap{max-width:540px;margin:22px auto;padding:0 5% 30px}
.card{background:#121212;border:1px solid #262626;padding:22px;border-radius:20px;margin-bottom:16px}
.goldCard{background:linear-gradient(135deg,#FFF27A,#FFD700 30%,#D4AF37 60%,#8B6D00);color:#000;padding:22px;border-radius:20px;margin-bottom:16px}
.chip{width:48px;height:34px;background:linear-gradient(135deg,#fff3a3,#c9a100);border-radius:6px;margin:12px 0}
.balance{font-size:38px;font-weight:900}
.small{color:#999;font-size:13px;line-height:1.5}
.goldCard .small{color:#222;font-weight:600}
label{font-size:11px;font-weight:800;display:block;margin-top:12px;color:#FFD700;letter-spacing:1px;text-transform:uppercase}
input,select{width:100%;padding:14px;margin:6px 0 10px;border-radius:12px;border:1px solid #333;font-size:15px;background:#080808;color:#fff;outline:none}
input:focus{border-color:#FFD700}
button{width:100%;background:#FFD700;color:#000;border:none;padding:15px;border-radius:12px;font-weight:900;cursor:pointer;font-size:15px}
button.outline{background:transparent;color:#FFD700;border:1px solid #FFD700;margin-top:8px}
button.dark{background:#000;color:#FFD700;border:1px solid #FFD700;margin-top:8px}
.tabs{display:flex;gap:8px;margin-bottom:16px}.tabs button{background:#1e1e1e;color:#ccc;border:1px solid #333;padding:11px}
.tabs button.active{background:#FFD700;color:#000}
.tx{border-bottom:1px solid #222;padding:12px 0;display:flex;justify-content:space-between;font-size:14px;gap:10px}
.warning{background:#141100;border:1px solid #FFD700;padding:14px;border-radius:12px;font-size:13px;line-height:1.6;text-align:center;color:#FFEB99}
.hidden{display:none}
#msg{padding:12px;border-radius:12px;font-size:14px;margin-bottom:12px;display:none;background:#FFD700;color:#000;text-align:center;font-weight:900}
.quick{display:grid;grid-template-columns:1fr 1fr 1fr;gap:8px;margin-top:12px}.quick button{font-size:13px;padding:11px}
h2{color:#FFD700}.center{text-align:center}
.statRow{display:flex;gap:10px;margin-top:12px}.statRow div{flex:1;background:#1a1a1a;border:1px solid #262626;border-radius:12px;padding:12px;text-align:center}
.statRow b{color:#FFD700}
</style>
</head>
<body>
<header><div class="logo">👑 KING'S <span>BANK</span></div><div class="badge">PREMIUM GOLD</div></header>
<div class="wrap">
<div class="warning"><b>⚠️ DEMO ONLY:</b> No real money.<br>Login: <b>demo@kingsbank.ng / 123456</b> OR Sign Up for ₦50,000 bonus</div>
<div id="msg"></div>
<div class="card" id="authBox">
<div class="tabs"><button id="tabLogin" class="active" onclick="showTab('login')">Login</button><button id="tabReg" onclick="showTab('register')">Sign Up</button></div>
<div id="loginForm">
<h2>Welcome Back, King 👑</h2>
<p class="small">Login to your KING'S Gold Account</p>
<label>Email</label><input id="loginEmail" placeholder="demo@kingsbank.ng" value="demo@kingsbank.ng">
<label>Password</label><input id="loginPass" type="password" placeholder="••••••••" value="123456">
<button onclick="doLogin()">LOGIN TO GOLD ACCOUNT →</button>
<button class="outline" onclick="quickLogin()">Use Demo Account (1 Click)</button>
<button class="outline" onclick="resetDemo()" style="border-color:#ff6b6b;color:#ff6b6b">🔄 Reset Demo If Login Fails</button>

</div>
<div id="regForm" class="hidden">
<h2>Create King's Account</h2>
<p class="small">Join the kingdom. Get ₦50,000 bonus instantly.</p>
<label>Full Name</label><input id="regName" placeholder="John Doe">
<label>Email</label><input id="regEmail" placeholder="you@example.com">
<label>Password</label><input id="regPass" type="password" placeholder="Create password">
<button onclick="doRegister()">SIGN UP + GET ₦50,000 BONUS</button>
</div>
</div>
<div id="dash" class="hidden">
<div class="goldCard">
<p class="small">KING'S BANK • GOLD CARD</p>
<div class="chip"></div>
<p class="small" id="cardName">KING'S GOLD</p>
<p style="font-size:18px;letter-spacing:2px;font-weight:900;margin:6px 0" id="cardNo">•••• •••• •••• 1234</p>
<p class="small">TOTAL BALANCE</p>
<div class="balance" id="bal">₦0.00</div>
<p class="small" id="accInfo"></p>
</div>
<div class="statRow"><div><p class="small">Account</p><b id="statAcc">--</b></div><div><p class="small">Status</p><b>⭐ GOLD</b></div><div><p class="small">Transactions</p><b id="statTx">0</b></div></div>
<div class="card" style="margin-top:16px"><div class="quick"><button onclick="showService('transfer')">💸 Transfer</button><button onclick="showService('airtime')">📱 Airtime</button><button onclick="showService('bill')">🧾 Bills</button></div></div>
<div class="card">
<div class="tabs"><button id="tTransfer" class="active" onclick="showService('transfer')">Transfer</button><button id="tAirtime" onclick="showService('airtime')">Airtime</button><button id="tBill" onclick="showService('bill')">Bills</button></div>
<div id="sTransfer"><label>Receiver Account Number</label><input id="toAcc" placeholder="e.g. 0123456789"><label>Amount (₦)</label><input id="amount" type="number" placeholder="5000"><label>Note</label><input id="note" placeholder="e.g. For food"><button onclick="doTransfer()">SEND MONEY →</button></div>
<div id="sAirtime" class="hidden"><label>Phone Number</label><input id="airPhone" placeholder="0801 234 5678"><label>Network</label><select id="airNetwork"><option>MTN</option><option>Airtel</option><option>Glo</option><option>9mobile</option></select><label>Amount (₦)</label><input id="airAmount" type="number" placeholder="1000"><button onclick="doAirtime()">BUY AIRTIME →</button></div>
<div id="sBill" class="hidden"><label>Bill Type</label><select id="billType"><option>Electricity - PHED</option><option>Electricity - IKEDC</option><option>DSTV Subscription</option><option>GOTV Subscription</option><option>Netflix</option><option>Water Bill</option><option>Internet - Starlink</option></select><label>Amount (₦)</label><input id="billAmount" type="number" placeholder="5000"><button onclick="doBill()">PAY BILL →</button></div>
</div>
<div class="card"><h2>Recent Transactions</h2><div id="txList"></div><button class="dark" onclick="logout()">LOGOUT</button></div>
</div>
</div>
<script>
// FIXED VERSION - Auto repair broken storage
function getDefaultUsers(){
  return [{ name:"Demo User", email:"demo@kingsbank.ng", password:"123456", balance:100000, accountNo:"0123456789", transactions:[{type:"Credit", to:"Welcome Bonus", amount:100000, note:"Account Opening Bonus", date:new Date().toLocaleString()}]}];
}
let users;
try{
  users = JSON.parse(localStorage.getItem('kingsbank_gold_v2') || '[]');
  if(!Array.isArray(users) || users.length===0) throw new Error('empty');
  if(!users.find(u=>u.email==="demo@kingsbank.ng")){
    users.push(getDefaultUsers()[0]);
  }
}catch(e){
  users = getDefaultUsers();
}
function saveUsers(){ try{ localStorage.setItem('kingsbank_gold_v2', JSON.stringify(users)); }catch(e){} }
saveUsers();
let currentUser = null;
function showMsg(t){ let m=document.getElementById('msg'); m.style.display='block'; m.innerText=t; setTimeout(()=>m.style.display='none',5000); }
function resetDemo(){ localStorage.removeItem('kingsbank_gold_v2'); users=getDefaultUsers(); saveUsers(); showMsg('Demo reset! Now click Use Demo Account again.'); document.getElementById('loginEmail').value='demo@kingsbank.ng'; document.getElementById('loginPass').value='123456'; }

function showTab(t){ document.getElementById('loginForm').classList.toggle('hidden', t!=='login'); document.getElementById('regForm').classList.toggle('hidden', t!=='register'); document.getElementById('tabLogin').classList.toggle('active', t==='login'); document.getElementById('tabReg').classList.toggle('active', t==='register'); }
function showService(s){ ['transfer','airtime','bill'].forEach(x=>{ document.getElementById('s'+x.charAt(0).toUpperCase()+x.slice(1)).classList.toggle('hidden', x!==s); document.getElementById('t'+x.charAt(0).toUpperCase()+x.slice(1)).classList.toggle('active', x===s); }); }
function makeAcc(){ return '0' + Math.floor(100000000 + Math.random()*899999999); }
function doRegister(){
  let name=document.getElementById('regName').value.trim();
  let email=document.getElementById('regEmail').value.trim().toLowerCase();
  let pass=document.getElementById('regPass').value;
  if(!name  !email  !pass){ showMsg('Please fill all fields'); return; }
  if(users.find(u=>u.email.toLowerCase()===email)){ showMsg('Email already exists. Please Login.'); showTab('login'); return; }
  let newUser={ name, email, password:pass, balance:50000, accountNo:makeAcc(), transactions:[{type:"Credit", to:"Welcome Bonus", amount:50000, note:"Sign Up Bonus", date:new Date().toLocaleString()}] };
  users.push(newUser); saveUsers();
  showMsg('Account created! ₦50,000 bonus added. Please login now.');
  showTab('login');
  document.getElementById('loginEmail').value=email;
  document.getElementById('loginPass').value=pass;
}
function quickLogin(){ document.getElementById('loginEmail').value='demo@kingsbank.ng'; document.getElementById('loginPass').value='123456'; doLogin(); }
function doLogin(){
  let email=document.getElementById('loginEmail').value.trim().toLowerCase();
  let pass=document.getElementById('loginPass').value;
  // Demo always works
  if(email==='demo@kingsbank.ng' && pass==='123456'){
    let user=users.find(u=>u.email==='demo@kingsbank.ng');
    if(!user){ user=getDefaultUsers()[0]; users.push(user); saveUsers(); }
    currentUser=user;
    document.getElementById('authBox').classList.add('hidden');
    document.getElementById('dash').classList.remove('hidden');
    render(); showMsg('Welcome back, King! 👑');
    return;
  }
  let user=users.find(u=>u.email.toLowerCase()===email && u.password===pass);
  if(!user){ showMsg('Invalid email or password. Try Reset Demo or Sign Up with new email.'); return; }
  currentUser=user;
  document.getElementById('authBox').classList.add('hidden');
  document.getElementById('dash').classList.remove('hidden');
  render();
}
function render(){
  document.getElementById('cardName').innerText = currentUser.name.toUpperCase();
  document.getElementById('cardNo').innerText = '•••• •••• •••• ' + currentUser.accountNo.slice(-4);
  document.getElementById('bal').innerText='₦'+currentUser.balance.toLocaleString()+'.00';
  document.getElementById('accInfo').innerText='Account No: '+currentUser.accountNo+' • '+currentUser.email;
  document.getElementById('statAcc').innerText = currentUser.accountNo;
  document.getElementById('statTx').innerText = (currentUser.transactions||[]).length;
  let txs=currentUser.transactions||[];
  let list=document.getElementById('txList');
  list.innerHTML = txs.length ? '' : '<p class="small">No transactions yet.</p>';
  txs.slice().reverse().forEach(t=>{
    let isCredit = t.type==='Credit';
    list.innerHTML += <div class="tx"><span><b style="color:#FFD700">${t.type}</b> - ${t.note}<br><small style="color:#888">${t.to} • ${t.date}</small></span><b style="color:${isCredit?'#FFD700':'#ff6b6b'}">${isCredit?'+':'-'}₦${t.amount.toLocaleString()}</b></div>;
  });
}
function updateAndRender(msg){ saveUsers(); render(); showMsg(msg); }
function doTransfer(){
  let to=document.getElementById('toAcc').value.trim();

  let amt=parseInt(document.getElementById('amount').value);
  let note=document.getElementById('note').value || 'Transfer';
  if(!to || !amt){ showMsg('Enter account number and amount'); return; }
  if(amt>currentUser.balance){ showMsg('Insufficient balance!'); return; }
  currentUser.balance-=amt;
  currentUser.transactions.push({type:"Transfer", to:to, amount:amt, note:note, date:new Date().toLocaleString()});
  updateAndRender('✅ ₦'+amt.toLocaleString()+' sent to '+to);
}
function doAirtime(){
  let phone=document.getElementById('airPhone').value.trim();
  let network=document.getElementById('airNetwork').value;
  let amt=parseInt(document.getElementById('airAmount').value);
  if(!phone || !amt){ showMsg('Enter phone and amount'); return; }
  if(amt>currentUser.balance){ showMsg('Insufficient balance!'); return; }
  currentUser.balance-=amt;
  currentUser.transactions.push({type:"Airtime", to:network+' - '+phone, amount:amt, note:'Airtime Purchase', date:new Date().toLocaleString()});
  updateAndRender('✅ ₦'+amt.toLocaleString()+' '+network+' airtime sent to '+phone);
}
function doBill(){
  let bill=document.getElementById('billType').value;
  let amt=parseInt(document.getElementById('billAmount').value);
  if(!amt){ showMsg('Enter amount'); return; }
  if(amt>currentUser.balance){ showMsg('Insufficient balance!'); return; }
  currentUser.balance-=amt;
  currentUser.transactions.push({type:"Bill", to:bill, amount:amt, note:'Bill Payment', date:new Date().toLocaleString()});
  updateAndRender('✅ ₦'+amt.toLocaleString()+' '+bill+' paid');
}
function logout(){ currentUser=null; document.getElementById('dash').classList.add('hidden'); document.getElementById('authBox').classList.remove('hidden'); }
</script>
</body>
</html>

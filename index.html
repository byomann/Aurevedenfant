<!doctype html>
<html lang="fr"><head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<meta name="theme-color" content="#fdfaf6">
<title>Journal de l'enfant</title>
<style>
:root{--bg:#fdfaf6;--ink:#3b3550;--mute:#8a849c;--line:#ece6f3;--main:#8f7fd6;--warn:#e2574c}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--ink);font:17px/1.4 -apple-system,Segoe UI,Roboto,sans-serif}
main{max-width:560px;margin:0 auto;padding:12px 12px 170px}
h1{font-size:23px;margin:8px 0;color:#d9783f}
a{color:var(--mute)}
.card{background:#fff;border:1px solid var(--line);border-radius:14px;padding:14px;margin:12px 0}
input,textarea,select{width:100%;font:inherit;padding:11px 12px;border:1px solid #d9d2e6;border-radius:10px;margin:6px 0;background:#fff;color:var(--ink)}
button{font:inherit;border:0;border-radius:12px;padding:12px 14px;background:#f0ecf6;color:var(--ink)}
button:disabled{opacity:.5}
.go{background:var(--main);color:#fff;font-weight:700;width:100%}
.row{display:flex;gap:8px;align-items:center}
.row button{flex:1}
.nav{display:flex;align-items:center;gap:8px;margin:8px 0}
.nav b{flex:1;text-align:center;text-transform:capitalize}
.nav button{width:46px;flex:none}
.e{display:flex;gap:10px;background:#fff;border:1px solid var(--line);border-left:5px solid var(--main);border-radius:12px;padding:10px;margin:8px 0}
.e.mot{border-left-color:#5db4d6}
.e.imp{border-left-color:var(--warn);background:#fde8e6}
.e .t{font-weight:700;min-width:48px}
.e small{display:block;color:var(--mute);font-size:13px}
.e .x{margin-left:auto;background:none;padding:0 6px;color:#b5aec6;flex:none}
.bar{position:fixed;left:0;right:0;bottom:0;background:#fdfaf6f5;border-top:1px solid var(--line);padding:8px 8px calc(8px + env(safe-area-inset-bottom))}
.grid{display:grid;grid-template-columns:repeat(5,1fr);gap:6px;max-width:560px;margin:0 auto}
.grid button{padding:6px 1px;font-size:11px;background:#fff;border:1px solid var(--line)}
.grid span{display:block;font-size:22px}
.fond{position:fixed;inset:0;background:#281e3c59;display:flex;align-items:flex-end;z-index:9}
.fen{background:#fff;width:100%;max-width:560px;margin:0 auto;border-radius:20px 20px 0 0;padding:16px 16px calc(16px + env(safe-area-inset-bottom))}
.err{color:var(--warn);min-height:22px;font-size:15px}
.mute{color:var(--mute);font-size:14px;margin:4px 0}
.code{font-size:28px;font-weight:700;letter-spacing:4px;text-align:center;min-height:40px}
</style></head><body><main id="app"></main>
<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2.45.4/dist/umd/supabase.js"></script>
<script>
const SUPABASE_URL='https://qqpygfupdoqaxmutxqdb.supabase.co', SUPABASE_KEY='sb_publishable_K_JTaHqpD3Lau3mYGKb1sw_AW9mAKsQ';
const sb=supabase.createClient(SUPABASE_URL,SUPABASE_KEY);
const TYPES={arrivee:['🚪','Arrivée',''],repas:['🍼','Repas','Quoi, quelle quantité ?'],sieste:['😴','Sieste','Début de la sieste'],
 reveil:['☀️','Réveil',''],change:['🧷','Change','Urine, selles, remarque…'],sante:['🌡️','Santé','Température, médicament…'],
 activite:['🎨','Activité',''],obs:['📝','Note','Humeur, remarque…'],ramener:['🎒','À ramener','Couches, lait, rechange…'],
 depart:['👋','Départ',''],mot:['💌','Mot des parents',"Message pour l'assistante maternelle"]};
const NANNY=Object.keys(TYPES).filter(k=>k!=='mot');
let U,kids=[],kid=null,day=today(),entries=[],timer;
const $=s=>document.querySelector(s), app=$('#app');
const p2=n=>String(n).padStart(2,'0');
function today(){const d=new Date();return d.getFullYear()+'-'+p2(d.getMonth()+1)+'-'+p2(d.getDate())}
function now(){const d=new Date();return p2(d.getHours())+':'+p2(d.getMinutes())}
function shift(s,n){const[y,m,d]=s.split('-').map(Number),x=new Date(y,m-1,d+n);return x.getFullYear()+'-'+p2(x.getMonth()+1)+'-'+p2(x.getDate())}
const esc=s=>String(s??'').replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
const msg=e=>String(e?.message||e);
const isNanny=()=>!!kid&&kid.nanny_id===U.id;
const who=()=>U.user_metadata?.name||U.email;

/* ---------- connexion ---------- */
function login(signup){
  app.innerHTML=`<h1>Journal de l'enfant</h1><div class="card">
  ${signup?'<input id="n" placeholder="Votre prénom" autocomplete="given-name">':''}
  <input id="m" type="email" placeholder="E-mail" autocomplete="email">
  <input id="p" type="password" placeholder="Mot de passe (6 caractères minimum)" autocomplete="${signup?'new':'current'}-password">
  <div class="err" id="err"></div>
  <button class="go" id="ok">${signup?'Créer mon compte':'Se connecter'}</button>
  <p class="mute" style="text-align:center"><a href="#" id="sw">${signup?"J'ai déjà un compte":'Créer un compte'}</a></p></div>`;
  $('#sw').onclick=e=>{e.preventDefault();login(!signup)};
  $('#ok').onclick=async()=>{
    const email=$('#m').value.trim(),password=$('#p').value,name=signup?$('#n').value.trim():'';
    if(!email||!password||(signup&&!name))return $('#err').textContent='Merci de tout remplir.';
    $('#ok').disabled=true;
    const r=signup?await sb.auth.signUp({email,password,options:{data:{name}}}):await sb.auth.signInWithPassword({email,password});
    $('#ok').disabled=false;
    if(r.error)return $('#err').textContent=msg(r.error);
    if(!r.data.session)return $('#err').textContent='Compte créé : confirmez votre e-mail, puis connectez-vous.';
    U=r.data.session.user;loadKids();
  };
}

/* ---------- enfants ---------- */
async function loadKids(pick){
  const r=await sb.from('children').select('id,name,nanny_id').order('name');
  if(r.error)return alert(msg(r.error));
  kids=r.data;
  kid=kids.find(k=>k.id===(pick||kid?.id))||kids[0]||null;
  kid?journal():compte();
}
function compte(){
  const g=id=>document.getElementById(id);
  app.innerHTML=`<h1>Mon compte</h1><p class="mute">${esc(who())}</p>
  ${isNanny()?`<div class="card"><b>Inviter un parent de ${esc(kid.name)}</b>
    <p class="mute">Le code sert une seule fois et dure 7 jours. Seuls les parents invités voient le journal.</p>
    <div class="code" id="code"></div><button class="go" id="inv">Créer un code</button></div>`:''}
  <div class="card"><b>J'ai un code d'invitation (parent)</b>
    <input id="c" placeholder="Code" autocapitalize="characters" autocomplete="off">
    <div class="err" id="e1"></div><button class="go" id="j">Rejoindre</button></div>
  <div class="card"><b>Ajouter un enfant (assistante maternelle)</b>
    <input id="k" placeholder="Prénom de l'enfant">
    <div class="err" id="e2"></div><button class="go" id="a">Ajouter</button></div>
  <div class="row">${kid?'<button id="back">← Retour</button>':''}<button id="out">Se déconnecter</button></div>`;
  if(g('inv'))g('inv').onclick=async()=>{
    const a='ABCDEFGHJKLMNPQRSTUVWXYZ23456789',b=crypto.getRandomValues(new Uint8Array(8)),code=[...b].map(x=>a[x%32]).join('');
    const r=await sb.from('invites').insert({code,child_id:kid.id});
    g('code').textContent=r.error?msg(r.error):code;
  };
  g('j').onclick=async()=>{
    const r=await sb.rpc('join_child',{p_code:g('c').value});
    if(r.error)g('e1').textContent=msg(r.error);else loadKids(r.data);
  };
  g('a').onclick=async()=>{
    const name=g('k').value.trim();if(!name)return g('e2').textContent="Indiquez le prénom de l'enfant.";
    const r=await sb.from('children').insert({name}).select('id').single();
    if(r.error)g('e2').textContent=msg(r.error);else loadKids(r.data.id);
  };
  if(g('back'))g('back').onclick=journal;
  g('out').onclick=()=>sb.auth.signOut();
}

/* ---------- journal ---------- */
function journal(){
  app.innerHTML=`<div class="row"><h1 style="flex:1">${esc(kid.name)}</h1><button id="cp" style="flex:none">⚙︎</button></div>
  ${kids.length>1?`<select id="sel">${kids.map(k=>`<option value="${k.id}"${k.id===kid.id?' selected':''}>${esc(k.name)}</option>`).join('')}</select>`:''}
  <div class="nav"><button id="pr">‹</button><b id="d"></b><button id="nx">›</button></div>
  <div id="list"></div>
  <div class="bar">${isNanny()
    ?`<div class="grid">${NANNY.map(k=>`<button data-t="${k}"><span>${TYPES[k][0]}</span>${TYPES[k][1]}</button>`).join('')}</div>`
    :`<button class="go" data-t="mot">💌 Envoyer un mot à l'assistante maternelle</button>`}</div>`;
  if($('#sel'))$('#sel').onchange=e=>loadKids(e.target.value);
  $('#cp').onclick=compte;
  $('#pr').onclick=()=>{day=shift(day,-1);load()};
  $('#nx').onclick=()=>{day=shift(day,1);load()};
  document.querySelectorAll('[data-t]').forEach(b=>b.onclick=()=>form(b.dataset.t));
  clearInterval(timer);
  timer=setInterval(()=>{if(kid&&day===today()&&!$('.fond')&&$('#list'))load(true)},30000);
  load();
}
async function load(quiet){
  const d=day,k=kid.id,[y,m,dd]=d.split('-').map(Number);
  $('#d').textContent=new Date(y,m-1,dd).toLocaleDateString('fr-FR',{weekday:'long',day:'numeric',month:'long'})+(d===today()?" (aujourd'hui)":'');
  $('#nx').style.visibility=d>=today()?'hidden':'visible';
  const r=await sb.from('entries').select('*').eq('child_id',k).eq('day',d).order('at').order('created_at');
  if(d!==day||!kid||k!==kid.id||!$('#list'))return;
  if(r.error){if(!quiet)$('#list').innerHTML=`<p class="err">${esc(msg(r.error))}</p>`;return}
  entries=r.data;draw();
}
function draw(){
  $('#list').innerHTML=entries.length?entries.map(e=>{
    const t=TYPES[e.type]||['•',e.type];
    return `<div class="e${e.important?' imp':''}${e.type==='mot'?' mot':''}"><div class="t">${esc(e.at.slice(0,5))}</div>
    <div>${t[0]} <b>${esc(t[1])}</b>${e.important?' ⚠️':''}${e.note?'<br>'+esc(e.note):''}<small>${esc(e.author_name)}</small></div>
    ${e.author_id===U.id?`<button class="x" data-x="${e.id}">✕</button>`:''}</div>`}).join('')
    :`<p class="mute" style="text-align:center;padding:24px 0">Rien de noté pour ce jour.</p>`;
  document.querySelectorAll('[data-x]').forEach(b=>b.onclick=async()=>{
    if(!confirm('Supprimer cette ligne ?'))return;
    const r=await sb.from('entries').delete().eq('id',b.dataset.x);
    if(r.error)alert(msg(r.error));else load(true);
  });
}
function form(type){
  const t=TYPES[type],f=document.createElement('div'),q=s=>f.querySelector(s);
  f.className='fond';
  f.innerHTML=`<div class="fen"><h2 style="margin:0 0 8px">${t[0]} ${esc(t[1])}</h2>
  <input id="h" type="time" value="${now()}">
  <textarea id="n" rows="3" placeholder="${esc(t[2]||'Précision (facultatif)')}"></textarea>
  ${isNanny()?'<label><input id="i" type="checkbox" style="width:auto;margin-right:8px">Important : prévenir les parents</label>':''}
  <div class="err" id="fe"></div><div class="row"><button id="no">Annuler</button><button class="go" id="ok">Enregistrer</button></div></div>`;
  document.body.appendChild(f);
  f.onclick=e=>{if(e.target===f)f.remove()};
  q('#no').onclick=()=>f.remove();
  q('#ok').onclick=async()=>{
    const at=q('#h').value,note=q('#n').value.trim();
    if(!at)return q('#fe').textContent="Indiquez l'heure.";
    if(type==='mot'&&!note)return q('#fe').textContent='Écrivez votre message.';
    q('#ok').disabled=true;
    const r=await sb.from('entries').insert({child_id:kid.id,author_name:who(),day,at,type,note,important:!!(q('#i')&&q('#i').checked)});
    if(r.error){q('#ok').disabled=false;return q('#fe').textContent=msg(r.error)}
    f.remove();load(true);
  };
}

/* ---------- démarrage ---------- */
sb.auth.onAuthStateChange(ev=>{if(ev==='SIGNED_OUT'){clearInterval(timer);U=null;kid=null;kids=[];login()}});
sb.auth.getSession().then(({data})=>{if(data.session){U=data.session.user;loadKids()}else login()});
</script></body></html>

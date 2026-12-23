<!doctype html>
<html lang="uz"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Life Planner</title>
<script src="https://telegram.org/js/telegram-web-app.js"></script>
<meta name="claude:search" content="O‘zbekcha shaxsiy planer: odatlar, vazifalar, haftalik reja va so‘mda moliya hisobi. Yorug‘ va qorong‘i rejimli boshqaruv paneli.">
<link href="https://fonts.googleapis.com/css2?family=Manrope:wght@400;600;800&display=swap" rel="stylesheet">
<style>
:root{--bg:#F5F6FA;--card:#fff;--ink:#1c2038;--mut:#6b7089;--line:#dfe1ec;--pri:#2A2F50;--on:#fff;--ok:#1f8a5b;--bad:#c93d3d;--warn:#b96a0a;color-scheme:light;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media(prefers-color-scheme:dark){:root:not([data-theme=light]){--bg:#12141f;--card:#1b1e2e;--ink:#eceef8;--mut:#9a9fba;--line:#30344a;--pri:#aab3ee;--on:#12141f;--ok:#4cc98f;--bad:#ff7b7b;--warn:#f0a94a;color-scheme:dark}}
:root[data-theme=dark]{--bg:#12141f;--card:#1b1e2e;--ink:#eceef8;--mut:#9a9fba;--line:#30344a;--pri:#aab3ee;--on:#12141f;--ok:#4cc98f;--bad:#ff7b7b;--warn:#f0a94a;color-scheme:dark}
*{box-sizing:border-box}html{scroll-padding-top:env(safe-area-inset-top,0px)}
body{margin:0;background:var(--bg);color:var(--ink);font:15px/1.5 Manrope,system-ui,sans-serif}
.wrap{max-width:960px;margin:auto;padding:16px}
nav{display:flex;gap:4px;overflow-x:auto;border-bottom:2px solid var(--line);margin-bottom:16px}
button,input,select,textarea{font:inherit;color:var(--ink);background:var(--card);border:1px solid var(--line);border-radius:8px;padding:7px 10px;max-width:100%}
button{cursor:pointer;font-weight:600}.go{background:var(--pri);color:var(--on);border:0}
nav button{border:0;background:none;color:var(--mut);white-space:nowrap}nav button.sel{color:var(--ink);box-shadow:inset 0 -3px var(--pri);border-radius:0}
h1{font-size:28px;margin:0}h2{font-size:17px;margin:0 0 8px}
section{background:var(--card);border-radius:14px;padding:16px;margin-bottom:12px}
.row{display:flex;gap:8px;align-items:center;flex-wrap:wrap;padding:7px 0;border-bottom:1px solid var(--line)}.row:last-child{border:0}
.grow{flex:1;min-width:140px}.mut{color:var(--mut)}.ok{color:var(--ok)}.bad{color:var(--bad)}.warn{color:var(--warn)}.done{text-decoration:line-through;color:var(--mut)}
.grid{display:grid;gap:12px;grid-template-columns:repeat(auto-fit,minmax(280px,1fr));align-items:start}
.bar{height:8px;background:var(--line);border-radius:4px;overflow:hidden}.bar i{display:block;height:100%;background:var(--pri)}
.day{width:34px;padding:4px 0;font-size:12px}.day.on{background:var(--ok);color:var(--on);border-color:var(--ok)}
.big{font-size:44px;font-weight:800}
button,input,select{min-height:40px}.day{min-height:34px}
section{border:1px solid var(--line);animation:in .25s}@keyframes in{from{opacity:.4}}
@media(prefers-reduced-motion:reduce){section{animation:none}}
nav span{display:block;font-size:20px}
@media(min-width:760px){.wrap{display:grid;grid-template-columns:180px minmax(0,1fr);gap:20px;max-width:1120px}nav{flex-direction:column;border:0;position:sticky;top:env(safe-area-inset-top,0px);align-self:start}nav button{text-align:left}nav span{display:inline;margin-right:8px}#msg{display:none}#msg:not(:empty){display:block;grid-column:2}main{grid-column:2;grid-row:1}nav{grid-column:1;grid-row:1}}
@media(max-width:759px){.wrap{padding-bottom:96px}nav{position:fixed;left:0;right:0;bottom:0;margin:0;background:var(--card);border-top:1px solid var(--line);border-bottom:0;padding:4px 4px calc(4px + env(safe-area-inset-bottom,0px));z-index:5}nav button{flex:1;padding:4px;font-size:11px}}
label{display:inline-flex;align-items:center;gap:6px;min-height:40px;white-space:nowrap}
input[type=checkbox]{width:20px;height:20px;min-height:0;margin:0;accent-color:var(--pri)}
.days{display:grid;grid-template-columns:repeat(7,minmax(0,1fr));gap:4px;flex-basis:100%;max-width:340px}.days .day{width:100%;padding:4px 0}
.big{font-size:clamp(28px,8vw,44px)}button:disabled{opacity:.4;cursor:default}
@media(max-width:759px){form:not([data-f=quick]) .grow,form:not([data-f=quick]) .go{flex-basis:100%}nav button{min-width:0;font-size:10px}}
</style></head><body><div class="wrap">
<nav id="nav"></nav><p id="msg" class="bad" role="alert"></p><main id="app"></main></div>
<script>
const $=id=>document.getElementById(id),KEY='lifeplanner.v1';
const esc=s=>String(s).replace(/[&<>"]/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;'}[c]));
const iso=d=>d.getFullYear()+'-'+String(d.getMonth()+1).padStart(2,'0')+'-'+String(d.getDate()).padStart(2,'0');
const add=(n,d=new Date())=>{const x=new Date(d);x.setDate(x.getDate()+n);return x};
const id=()=>Date.now().toString(36)+Math.random().toString(36).slice(2,6);
const som=n=>Math.round(n).toLocaleString('ru-RU')+' so‘m';
let S={habits:["⏰ Soat 06:50 da uyg‘onish","🏃 20 daqiqalik yugurish","Soat 8:00 da ofisda bo‘lish","Soat 12:20 da tushlik","Soat 13:00 dan 18:00 gacha ishlash","Soat 18:00–19:00 kechki ovqat","Soat 19:00–21:00 mashg‘ulot","30 daqiqa kitob o‘qish","Ingliz tilida 30 daqiqa video tinglash","😴 Soat 22:30 da uxlash"].map((n,i)=>({id:'h'+i,n,log:{}})),tasks:[],tx:[],theme:''};
const bal=c=>S.tx.reduce((a,x)=>{const own=(x.acc||'cash')===c.id;if(x.type==='tr')return a+(x.to===c.id?x.sum:0)-(own?x.sum:0);return own?a+(x.type==='in'?x.sum:-x.sum):a},c.bal);
const opts=()=>S.cards.map(c=>`<option value="${c.id}">${esc(c.n)}</option>`).join('');
const used=k=>S.tx.some(x=>(x.acc||'cash')===k||x.to===k);
const act=()=>S.habits.filter(h=>!h.arch);
let past=0,tab='home',week=0,sure='';
try{const r=localStorage.getItem(KEY);if(r)S=JSON.parse(r)}catch(e){$('msg').textContent='Saqlangan ma’lumotni o‘qib bo‘lmadi.'}
S.cards=S.cards||[{id:'cash',n:'Naqd pul',bal:0}];
function save(){try{localStorage.setItem(KEY,JSON.stringify(S))}catch(e){$('msg').textContent='Ma’lumot saqlanmadi: brauzer xotirasi yopiq yoki to‘lgan.'}render()}
const today=()=>iso(new Date());
const pct=(a,b)=>b?Math.round(a/b*100):0;
const bar=p=>`<div class="bar"><i style="width:${p}%"></i></div>`;
function streak(h){let d=new Date(),n=0;if(!h.log[iso(d)])d=add(-1,d);while(h.log[iso(d)]){n++;d=add(-1,d)}return n}
const del=k=>`<button data-a="del" data-k="${k}">${sure===k?'Tasdiqlash':'O‘chirish'}</button>`;
function habitRow(h,full){const t=today();if(!full)return `<div class="row"><button class="day ${h.log[t]?'on':''}" data-a="hab" data-k="${h.id}" data-d="${t}" aria-label="Belgilash">${h.log[t]?'✔':''}</button><span class="grow">${esc(h.n)}</span></div>`;
 const m=t.slice(0,7),done=Object.keys(h.log).filter(d=>d.startsWith(m)&&d<=t).length;
 return `<div class="row"><input class="grow" data-c="hname" data-k="${h.id}" value="${esc(h.n)}"><div class="days">${[6,5,4,3,2,1,0].map(i=>{const d=iso(add(-i));return `<button class="day ${h.log[d]?'on':''}" data-a="hab" data-k="${h.id}" data-d="${d}" title="${d}">${+d.slice(8)}</button>`}).join('')}</div><span class="mut grow">Seriya: ${streak(h)} · Oy: ${pct(done,new Date().getDate())}%</span>${del(h.id)}</div>`}
const quad=t=>t.imp?(t.urg?'Bajaring':'Rejalashtiring'):(t.urg?'Topshiring':'Voz keching');
function taskRow(t){const late=t.st!=='Bajarildi'&&t.st!=='Bekor'&&t.due&&t.due<today();
 return `<div class="row"><span class="grow ${t.st==='Bajarildi'?'done':''}">${esc(t.n)}<br><small class="${late?'bad':'mut'}">${t.due||'Muddatsiz'}${late?' (kechikkan)':''} · ${t.pr} · ${quad(t)}</small></span><select data-c="st" data-k="${t.id}">${['Navbatda','Jarayonda','Tekshiruvda','Bajarildi','Bekor'].map(s=>`<option ${s===t.st?'selected':''}>${s}</option>`).join('')}</select>${del(t.id)}</div>`}
const list=(a,f,e)=>a.length?a.map(f).join(''):`<p class="mut">${e}</p>`;
function money(){const m=today().slice(0,7);let i=0,o=0,all=0;S.tx.forEach(x=>{if(x.type==='tr')return;const v=x.type==='in'?x.sum:-x.sum;all+=v;if(x.d.startsWith(m))x.type==='in'?i+=x.sum:o+=x.sum});return{i,o,all:S.cards.reduce((a,k)=>a+k.bal,all),m}}
const views={
home(){const t=today(),hd=act().filter(h=>h.log[t]).length,ts=S.tasks.filter(x=>x.due===t&&x.st!=='Bekor'),td=ts.filter(x=>x.st==='Bajarildi').length,p=pct(hd+td,act().length+ts.length),c=money(),next=S.tasks.filter(x=>x.due>t&&!['Bajarildi','Bekor'].includes(x.st)).sort((a,b)=>a.due.localeCompare(b.due)).slice(0,3);
return `<section><h1>Assalomu alaykum${window.Telegram?.WebApp?.initDataUnsafe?.user?.first_name?', '+esc(window.Telegram.WebApp.initDataUnsafe.user.first_name):''}!</h1><span class="mut">${new Date().toLocaleDateString('ru-RU')}</span><div class="big">${p}%</div>${bar(p)}<span class="mut">Bugun: ${hd+td} / ${act().length+ts.length} ish bajarildi</span><p>Oxirgi 7 kunda odatlar: ${pct(act().reduce((s,h)=>s+[0,1,2,3,4,5,6].filter(i=>h.log[iso(add(-i))]).length,0),act().length*7)}%</p><div class="row"><button class="go" data-a="quick" data-k="tasks">+ Vazifa</button><button data-a="quick" data-k="habits">+ Odat</button><button data-a="quick" data-k="money">+ Pul yozuvi</button></div></section>
<div class="grid"><section><h2>Bugungi odatlar</h2>${list(act(),h=>habitRow(h),'Odatlar bo‘limida odat qo‘shing.')}</section><div><section><h2>Bugungi vazifalar</h2>${list(ts,taskRow,'Bugunga vazifa yo‘q.')}</section><section><h2>Shu oy</h2><div class="ok">Daromad: ${som(c.i)}</div><div class="bad">Xarajat: ${som(c.o)}</div></section><section><h2>Yaqin muddatlar</h2>${list(next,taskRow,'Yaqin muddat yo‘q.')}</section></div></div>`},
habits(){return `<section><form data-f="habit" class="row"><input name="n" class="grow" placeholder="Yangi odat" required><button class="go">Qo‘shish</button></form>${list(act(),h=>habitRow(h,1),'Hali odat yo‘q.')}</section>`},
tasks(){return `<section><form data-f="task" class="row"><input name="n" class="grow" placeholder="Vazifa nomi" required><input type="date" name="due" value="${today()}"><select name="pr"><option>Past</option><option selected>O‘rta</option><option>Yuqori</option><option>Shoshilinch</option></select><label><input type="checkbox" name="imp"> Muhim</label><label><input type="checkbox" name="urg"> Tezkor</label><button class="go">Qo‘shish</button></form>${list(S.tasks,taskRow,'Birinchi vazifangizni yuqorida qo‘shing.')}</section>`},
week(){const s=add(week*7-(new Date().getDay()+6)%7),days=['Dushanba','Seshanba','Chorshanba','Payshanba','Juma','Shanba','Yakshanba'].map((n,i)=>({n,d:iso(add(i,s))}));const all=S.tasks.filter(t=>t.due>=days[0].d&&t.due<=days[6].d&&t.st!=='Bekor'),p=pct(all.filter(t=>t.st==='Bajarildi').length,all.length);
return `<section><div class="row"><button data-a="wk" data-d="-1">Oldingi</button><span class="grow">${days[0].d} – ${days[6].d}: ${p}%</span><button data-a="wk" data-d="1">Keyingi</button></div>${bar(p)}</section><div class="grid">${days.map(x=>`<section><h2>${x.n} <small class="mut">${x.d.slice(5)}</small></h2>${all.filter(t=>t.due===x.d).map(taskRow).join('')}<form data-f="quick" data-d="${x.d}" class="row"><input name="n" class="grow" placeholder="Vazifa qo‘shish" required><button>+</button></form></section>`).join('')}</div>`},
history(){const n=new Date(),f=new Date(n.getFullYear(),n.getMonth()+past,1),m=iso(f).slice(0,7),len=past?new Date(f.getFullYear(),f.getMonth()+1,0).getDate():n.getDate();
const hs=S.habits.filter(h=>Object.keys(h.log).some(d=>d.startsWith(m))||(!past&&!h.arch)),ts=S.tasks.filter(t=>t.st==='Bajarildi'&&t.due.startsWith(m)),tx=S.tx.filter(x=>x.d.startsWith(m)).sort((a,b)=>a.d.localeCompare(b.d)),sum=k=>tx.filter(x=>x.type===k).reduce((a,x)=>a+x.sum,0);
return `<section><div class="row"><button data-a="mo" data-d="-1">Oldingi</button><h2 class="grow">${String(f.getMonth()+1).padStart(2,'0')}.${f.getFullYear()}</h2><button data-a="mo" data-d="1" ${past?'':'disabled'}>Keyingi</button></div><div class="ok">Daromad: ${som(sum('in'))}</div><div class="bad">Xarajat: ${som(sum('out'))}</div></section>
<section><h2>Odatlar</h2>${list(hs,h=>{const c=Object.keys(h.log).filter(d=>d.startsWith(m)).length;return `<div>${esc(h.n)}: ${c} / ${len} kun${bar(pct(c,len))}</div>`},'Bu oyda belgi yo‘q.')}</section>
<section><h2>Bajarilgan vazifalar</h2>${list(ts,t=>`<div class="row"><span class="grow">${esc(t.n)}</span><span class="mut">${t.due}</span></div>`,'Bu oyda bajarilgan vazifa yo‘q.')}</section>
<section><h2>Pul yozuvlari</h2>${list(tx,x=>`<div class="row"><span class="grow">${x.cat} <small class="mut">${x.d} ${esc(x.note)}</small></span><b class="${x.type==='in'?'ok':x.type==='tr'?'mut':'bad'}">${som(x.sum)}</b></div>`,'Bu oyda yozuv yo‘q.')}</section>`},
money(){const c=money(),cat={};S.tx.filter(x=>x.type==='out'&&x.d.startsWith(c.m)).forEach(x=>cat[x.cat]=(cat[x.cat]||0)+x.sum);
const o=a=>a.map(x=>`<option>${x}</option>`).join('');
return `<section><h2>Balans</h2><div class="big">${som(c.all)}</div><span class="ok">Oy daromadi: ${som(c.i)}</span> · <span class="bad">Oy xarajati: ${som(c.o)}</span></section>
<section><form data-f="tx" class="row"><select name="c"><optgroup label="Xarajat">${o(['Oziq-ovqat','Transport','Kafe va restoran','Sog‘liq','Kiyim','Ta’lim','Ko‘ngilochar','Uy va kommunal','Obunalar','Boshqa xarajat'])}</optgroup><optgroup label="Daromad">${o(['Ish haqi','Qo‘shimcha daromad','Freelance','Biznes','Cashback','Boshqa daromad'])}</optgroup></select><select name="acc" aria-label="Karta">${opts()}</select><input type="number" name="sum" min="1" placeholder="Summa" required><input type="date" name="d" value="${today()}" required><input name="note" class="grow" placeholder="Izoh"><button class="go">Saqlash</button></form></section>
<section><h2>Kartalarim</h2>${S.cards.map(k=>`<div class="row"><span class="grow">${esc(k.n)}</span><b>${som(bal(k))}</b>${k.id==='cash'||used(k.id)?'':del(k.id)}</div>`).join('')}<form data-f="card" class="row"><input name="n" class="grow" placeholder="Karta nomi, masalan Humo 4417" required><input type="number" name="bal" placeholder="Hozirgi qoldiq"><button class="go">Karta qo‘shish</button></form></section>
<section><h2>O‘tkazma</h2><form data-f="tr" class="row"><select name="acc" aria-label="Qayerdan">${opts()}</select><select name="to" aria-label="Qayerga">${opts()}</select><input type="number" name="sum" min="1" placeholder="Summa" required><button class="go">O‘tkazish</button></form></section>
<section><h2>Oylik xarajatlar</h2>${list(Object.entries(cat).sort((a,b)=>b[1]-a[1]),([k,v])=>`<div>${k}: ${som(v)}${bar(pct(v,c.o))}</div>`,'Bu oy xarajat yo‘q.')}</section>
<section><h2>Amaliyotlar</h2>${list([...S.tx].sort((a,b)=>b.d.localeCompare(a.d)),x=>`<div class="row"><span class="grow">${x.cat} <small class="mut">${x.d} ${esc(x.note)}</small></span><b class="${x.type==='in'?'ok':x.type==='tr'?'mut':'bad'}">${x.type==='in'?'+':x.type==='tr'?'':'−'}${som(x.sum)}</b>${del(x.id)}</div>`,'Hali amaliyot yo‘q.')}</section>`}};
function render(){document.documentElement.dataset.theme=S.theme;$('nav').innerHTML=Object.entries({home:['🏠','Bosh'],habits:['✅','Odatlar'],tasks:['📝','Vazifalar'],week:['📅','Hafta'],money:['💰','Moliya'],history:['🗂️','Tarix']}).map(([k,[i,v]])=>`<button class="${k===tab?'sel':''}" data-a="tab" data-k="${k}"><span>${i}</span>${v}</button>`).join('')+'<button data-a="theme"><span>🌓</span>Rejim</button>';$('app').innerHTML=views[tab]()}
document.addEventListener('click',e=>{const b=e.target.closest('[data-a]');if(!b)return;const{a,k,d}=b.dataset;
 if(a==='del'){if(sure!==k){sure=k;return render()}sure='';const hb=S.habits.find(x=>x.id===k);if(hb){hb.arch=today();return save()}['tasks','tx','cards'].forEach(n=>S[n]=S[n].filter(x=>x.id!==k));return save()}
 sure='';if(a==='tab'){tab=k;return render()}if(a==='wk'){week+=+d;return render()}
 if(a==='mo'){past=Math.min(0,past+ +d);return render()}
 if(a==='quick'){tab=k;render();document.querySelector('main input')?.focus();return}
 if(a==='hab'){const h=S.habits.find(x=>x.id===k);h.log[d]?delete h.log[d]:h.log[d]=1}
 if(a==='theme'){const dark=S.theme?S.theme==='dark':matchMedia('(prefers-color-scheme: dark)').matches;S.theme=dark?'light':'dark'}save()});
document.addEventListener('change',e=>{const{c,k}=e.target.dataset;if(c==='st')S.tasks.find(x=>x.id===k).st=e.target.value;else if(c==='hname'&&e.target.value.trim())S.habits.find(x=>x.id===k).n=e.target.value.trim();else return;save()});
document.addEventListener('submit',e=>{e.preventDefault();const f=e.target,v=Object.fromEntries(new FormData(f)),n=(v.n||'').trim(),t=f.dataset.f;
 if(t==='habit'&&n)S.habits.push({id:id(),n,log:{}});
 else if((t==='task'||t==='quick')&&n)S.tasks.push({id:id(),n,due:t==='quick'?f.dataset.d:v.due,pr:v.pr||'O‘rta',imp:!!v.imp,urg:!!v.urg,st:'Navbatda'});
 else if(t==='card'&&n){if(n.replace(/\D/g,'').length>4){$('msg').textContent='To‘liq karta raqamini yozmang, faqat oxirgi 4 ta raqam.';return}$('msg').textContent='';S.cards.push({id:id(),n,bal:+v.bal||0})}
 else if(t==='tr'&&+v.sum>0){if(v.acc===v.to){$('msg').textContent='Ikki xil kartani tanlang.';return}$('msg').textContent='';const nm=k=>S.cards.find(c=>c.id===k).n;S.tx.push({id:id(),type:'tr',cat:'O‘tkazma',sum:+v.sum,d:today(),note:nm(v.acc)+' → '+nm(v.to),acc:v.acc,to:v.to})}
 else if(t==='tx'&&+v.sum>0)S.tx.push({id:id(),type:f.c.selectedOptions[0].parentNode.label==='Daromad'?'in':'out',cat:v.c,sum:+v.sum,d:v.d,note:v.note,acc:v.acc});
 else return;save()});
render();
window.Telegram?.WebApp?.ready();window.Telegram?.WebApp?.expand();
</script></body></html>

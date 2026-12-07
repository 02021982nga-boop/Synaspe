<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Synapse</title>
<style>
:root{--bg:#f4f5f7;--card:#fff;--card2:#eceef2;--tx:#14161a;--mu:#6b7280;--bl:#2196f3;--bd:#d9dce3;--red:#ef5350;
box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#161616;--card:#222;--card2:#2a2a2a;--tx:#f2f2f2;--mu:#9a9a9a;--bd:#333;color-scheme:dark}}
:root[data-theme="dark"]{--bg:#161616;--card:#222;--card2:#2a2a2a;--tx:#f2f2f2;--mu:#9a9a9a;--bd:#333;color-scheme:dark}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
*{box-sizing:border-box;-webkit-tap-highlight-color:transparent}
body{margin:0;background:var(--bg);color:var(--tx);font:16px/1.4 Roboto,system-ui,sans-serif;padding:0 16px 96px;max-width:640px;margin-inline:auto}
button{font:inherit;color:inherit;cursor:pointer}
.top{display:flex;align-items:center;gap:14px;padding:14px 0 6px}
.plus{width:32px;height:32px;border-radius:50%;background:var(--bl);color:#fff;border:0;font-size:24px;line-height:1}
.top h1{margin:0;font-size:30px;color:var(--bl);flex:1}
.fire{background:var(--card);border:1px solid var(--bd);border-radius:16px;padding:4px 10px;font-weight:700}
.cal{background:none;border:0;font-size:28px;padding:0}
.chips{display:flex;gap:10px;overflow-x:auto;padding:10px 0}
.chip{white-space:nowrap;background:var(--card);border:1px solid var(--bd);border-radius:12px;padding:10px 16px}
.chip.on{background:var(--bl);color:#fff;border-color:var(--bl)}
h2{margin:22px 0 2px;font-size:26px}
h2 b{display:inline-block;min-width:22px;height:22px;border-radius:11px;background:var(--bl);color:#fff;font-size:13px;text-align:center;line-height:22px;vertical-align:top}
.sub{color:var(--mu);margin:0 0 12px;font-size:14px}
.item{display:flex;align-items:center;gap:12px;background:var(--card);border:1px solid var(--bd);border-radius:14px;padding:14px;margin-bottom:10px}
.item .t{flex:1;min-width:0}.item .t div:first-child{font-size:18px;overflow-wrap:anywhere}.item .t div+div{color:var(--mu)}
.ok{width:48px;height:48px;border-radius:12px;border:0;background:var(--card2);font-size:24px;color:var(--bl)}
.del{background:none;border:0;color:var(--mu);font-size:20px;padding:4px}
.empty{text-align:center;color:var(--mu);padding:26px 0}
.big{text-align:center;margin-top:90px}.big p{font-size:20px}
.btn{background:var(--bl);color:#fff;border:0;border-radius:14px;padding:14px 30px;font-weight:700;font-size:17px}
.btn.w{width:100%}.btn[disabled]{background:var(--card2);color:var(--mu)}
.btn.g{background:var(--card2);color:var(--tx)}
nav{position:fixed;left:0;right:0;bottom:0;display:flex;background:var(--bg);border-top:1px solid var(--bd);padding:8px 0 calc(8px + env(safe-area-inset-bottom,0px))}
nav button{flex:1;background:none;border:0;color:var(--mu);font-size:14px}nav button.on{color:var(--bl);font-weight:700}nav span{display:block;font-size:24px}
.ov{position:fixed;inset:0;background:rgba(0,0,0,.55);display:flex;align-items:flex-end;justify-content:center;z-index:9}
.sh{background:var(--bg);width:100%;max-width:640px;max-height:94vh;overflow:auto;border-radius:22px 22px 0 0;padding:20px 16px calc(20px + env(safe-area-inset-bottom,0px))}
.sh h3{margin:0 0 12px;font-size:24px}
label{display:block;margin:14px 0 6px;font-size:16px}
input,textarea,.sel{width:100%;background:var(--card);border:1px solid var(--bd);border-radius:12px;padding:14px;color:var(--tx);font:inherit}
textarea{min-height:90px;resize:vertical}
.sel{text-align:left;display:flex;justify-content:space-between}
.row{display:flex;gap:12px}.row>div{flex:1}
.opt{display:flex;justify-content:space-between;align-items:center;width:100%;background:var(--card);border:1px solid var(--bd);border-radius:12px;padding:16px;margin-bottom:10px;text-align:left}
.rd{width:24px;height:24px;border-radius:50%;border:2px solid var(--tx)}.opt.on .rd{border:7px solid var(--bl)}
.cg{display:grid;grid-template-columns:repeat(7,1fr);text-align:center;gap:4px}
.cg b{padding:8px 0}.d{padding:10px 0;border-radius:50%;position:relative}.d.o{color:var(--mu)}.d.t{background:var(--bl);color:#fff}
.d i{position:absolute;left:50%;bottom:2px;width:5px;height:5px;margin-left:-2.5px;border-radius:50%;background:var(--red)}
.hd{display:flex;justify-content:space-between;align-items:center;margin:8px 0 14px;font-weight:700}
.hd button{background:none;border:0;font-size:26px}
.sc{background:var(--card);border:1px solid var(--bd);border-radius:14px;padding:18px;margin-bottom:12px;text-align:center}
.sc .n{font-size:48px;font-weight:700}
.msg{color:var(--bl);min-height:22px;margin-top:10px}
</style>
<link rel="manifest" href="manifest.webmanifest">
<meta name="theme-color" content="#161616">
<link rel="apple-touch-icon" href="icon-192.png">
</head>
<body>
<div id="app"></div>
<div id="m"></div>
<script>
const $=s=>document.querySelector(s),K='synapse_clone_v1';
const PRE=[[1,4,14,30],[1,7,30,90],[1,4,14,30,60]],ADJ=[0,1,3,7,14,30,60,90,120,200];
let S={cats:[],items:[],custom:[],days:[]},tab='rev',flt=null,D=null,cm=new Date(),DL=null,note='';
try{const r=localStorage.getItem(K);if(r)S=Object.assign(S,JSON.parse(r))}catch(e){}
let SOK=true;const save=()=>{try{localStorage.setItem(K,JSON.stringify(S));SOK=true}catch(e){SOK=false}};
try{window.claude&&claude.use('downloads').then(d=>DL=d).catch(()=>{})}catch(e){}
const uid=()=>Math.random().toString(36).slice(2,10);
const esc=s=>String(s).replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
const iso=d=>d.getFullYear()+'-'+String(d.getMonth()+1).padStart(2,'0')+'-'+String(d.getDate()).padStart(2,'0');
const today=()=>iso(new Date());
const P=s=>new Date(s+'T00:00:00');
const add=(s,n)=>{const d=P(s);d.setDate(d.getDate()+n);return iso(d)};
const diff=(a,b)=>Math.round((P(a)-P(b))/864e5);
const ivLabel=(iv,adj)=>adj?'Default: '+iv.join(', '):iv.join(', ')+' days';
function streak(){const s=new Set(S.days);let d=today();if(!s.has(d))d=add(d,-1);let n=0;while(s.has(d)){n++;d=add(d,-1)}return n}
function best(){let b=0,c=0,p=null;[...new Set(S.days)].sort().forEach(x=>{c=p&&diff(x,p)===1?c+1:1;b=Math.max(b,c);p=x});return b}
function lbl(i){const d=diff(i.due,today());return d==0?'Today':d==1?'Tomorrow':d>1?'In '+d+' days':-d+' day(s) overdue'}
function done(id){const i=S.items.find(x=>x.id==id);if(!i)return;const t=today();if(!S.days.includes(t))S.days.push(t);const n=i.iv[i.step];if(n==null)i.fin=true;else{i.due=add(t,n);i.step++}save();render()}
function card(i,ck){return `<div class="item"><div class="t"><div>${esc(i.topic)}</div><div>${lbl(i)}</div></div>${ck?`<button class="ok" onclick="done('${i.id}')">✓</button>`:''}<button class="del" onclick="askDel('${i.id}')">🗑</button></div>`}
function render(){
 const a=$('#app'),t=today();
 if(tab=='set'){
  a.innerHTML=`<div class="top"><h1>Settings</h1></div>
  <div class="sc"><div class="n">🔥 ${streak()}</div><div>day streak · best ${best()}</div></div>
  <button class="btn w" onclick="exp()">Export items (.json)</button>
  <div style="height:10px"></div>
  <button class="btn g w" onclick="$('#f').click()">Import items from file</button>
  <input id="f" type="file" accept=".json,application/json" hidden onchange="imp(this.files[0]);this.value=''">
  <div class="msg">${esc(note)}</div>
  <p class="sub">Data is saved in this browser only. Export regularly as a backup.</p>`;
 }else{
  const all=S.items.filter(i=>!i.fin),L=all.filter(i=>!flt||(i.cats||[]).includes(flt)).sort((x,y)=>x.due<y.due?-1:1);
  const due=L.filter(i=>i.due<=t),up=L.filter(i=>i.due>t);
  a.innerHTML=`<div class="top"><button class="plus" onclick="openForm()">+</button><h1>Synapse</h1><span class="fire">🔥 ${streak()}</span><button class="cal" onclick="cm=new Date();openCal()">📅</button></div>
  <div class="chips">${S.cats.map(c=>`<button class="chip${flt==c.id?' on':''}" onclick="flt=flt=='${c.id}'?null:'${c.id}';render()">${esc(c.name)}</button>`).join('')}<button class="chip" onclick="askName(n=>{S.cats.push({id:uid(),name:n});save();render()})">Create Category ⊕</button></div>`+
  (!all.length?`<div class="big"><p>⊕<br>No ongoing revisions</p><button class="btn" onclick="openForm()">Get started</button></div>`:
  `<h2>To revise <b>${due.length}</b></h2><p class="sub">All your due revisions will appear here</p>${due.map(i=>card(i,1)).join('')||'<div class="empty">✓✓ All done</div>'}
  <h2>Upcoming</h2><p class="sub">Your future revisions will appear here</p>${up.map(i=>card(i,0)).join('')||'<div class="empty">Nothing upcoming</div>'}`);
 }
 document.querySelectorAll('nav').forEach(n=>n.remove());
 a.insertAdjacentHTML('afterend',`<nav><button class="${tab=='rev'?'on':''}" onclick="tab='rev';render()"><span>📝</span>Revisions</button><button class="${tab=='set'?'on':''}" onclick="tab='set';render()"><span>⚙️</span>Settings</button></nav>`);
}
function modal(h){$('#m').innerHTML=`<div class="ov" onclick="if(event.target==this)closeM()"><div class="sh">${h}</div></div>`}
function closeM(){$('#m').innerHTML=''}
function askName(cb){window._cb=cb;modal(`<h3>New category</h3><input id="nm" maxlength="40" placeholder="Name"><div class="row" style="margin-top:14px"><div><button class="btn g w" onclick="closeM()">Cancel</button></div><div><button class="btn w" onclick="const v=$('#nm').value.trim();if(v){closeM();_cb(v)}">Save</button></div></div>`);setTimeout(()=>$('#nm')&&$('#nm').focus(),50)}
function askDel(id){modal(`<h3>Delete revision?</h3><div class="row"><div><button class="btn g w" onclick="closeM()">Cancel</button></div><div><button class="btn w" onclick="S.items=S.items.filter(x=>x.id!='${id}');save();closeM();render()">Delete</button></div></div>`)}
function openForm(){
 D=D||{topic:'',iv:ADJ.slice(),adj:true,cats:[],rem:'00:00',notes:''};
 const cn=S.cats.filter(c=>D.cats.includes(c.id)).map(c=>c.name).join(', ')||'None';
 modal(`<h3>New Revision</h3>
 <label>Topic</label><input id="tp" maxlength="120" placeholder="E.g. Chapter 1, Mitochondria" value="${esc(D.topic)}" oninput="D.topic=this.value;$('#sv').disabled=!this.value.trim()">
 <div class="row"><div><label>Intervals</label><button class="sel" onclick="openIv()">${esc(ivLabel(D.iv,D.adj))} ›</button></div>
 <div><label>Start date</label><div class="sel" style="color:var(--mu)">Today</div></div></div>
 <div class="row"><div><label>Categories</label><button class="sel" onclick="openCats()">${esc(cn)} ›</button></div>
 <div><label>Reminder</label><input type="time" value="${D.rem}" onchange="D.rem=this.value"></div></div>
 <label>Notes</label><textarea placeholder="Write your notes" oninput="D.notes=this.value">${esc(D.notes)}</textarea>
 <div style="height:16px"></div><button id="sv" class="btn w" ${D.topic.trim()?'':'disabled'} onclick="saveItem()">Save</button>
 <div style="height:8px"></div><button class="btn g w" onclick="D=null;closeM()">Cancel</button>`);
}
function saveItem(){if(!D.topic.trim())return;S.items.push({id:uid(),topic:D.topic.trim(),iv:D.iv,adj:D.adj,cats:D.cats,rem:D.rem||'00:00',notes:D.notes,step:0,due:today(),fin:false});save();D=null;closeM();render()}
function openIv(){
 const o=(iv,adj)=>`<button class="opt${JSON.stringify(D.iv)==JSON.stringify(iv)&&D.adj==adj?' on':''}" onclick="D.iv=${JSON.stringify(iv)};D.adj=${adj};openForm()">${ivLabel(iv,adj)}<span class="rd"></span></button>`;
 modal(`<h3>Intervals</h3>${o(ADJ,true)}<div style="height:8px"></div>${PRE.concat(S.custom).map(v=>o(v,false)).join('')}<button class="opt" onclick="openCustom(3)">Create custom intervals<span>⊕</span></button>`)
}
function openCustom(n,vals){
 vals=vals||[];window._n=n;
 modal(`<h3 style="display:flex;justify-content:space-between">Intervals: ${n}<span><button class="plus" style="background:var(--card2)" onclick="cv(-1)">−</button> <button class="plus" style="background:var(--card2)" onclick="cv(1)">+</button></span></h3>
 ${Array.from({length:n},(_,i)=>`<input class="cvi" type="number" min="1" inputmode="numeric" placeholder="${i+1}${['st','nd','rd'][i]||'th'}" value="${vals[i]||''}" style="margin-bottom:10px">`).join('')}
 <div class="row"><div><button class="btn g w" onclick="openIv()">Cancel</button></div><div><button class="btn w" onclick="saveCustom()">Save</button></div></div>`)
}
function cv(d){const v=[...document.querySelectorAll('.cvi')].map(x=>x.value);openCustom(Math.max(1,Math.min(12,_n+d)),v)}
function saveCustom(){const v=[...document.querySelectorAll('.cvi')].map(x=>parseInt(x.value));if(v.some(x=>!(x>0)))return;S.custom.push(v);D.iv=v;D.adj=false;save();openForm()}
function openCats(){
 modal(`<h3>Categories</h3><p class="sub">Pick one or more categories your revision fits in</p><div class="chips" style="flex-wrap:wrap">${S.cats.map(c=>`<button class="chip${D.cats.includes(c.id)?' on':''}" onclick="tg('${c.id}')">${esc(c.name)}</button>`).join('')}<button class="chip" onclick="askName(n=>{const c={id:uid(),name:n};S.cats.push(c);D.cats.push(c.id);save();openCats()})">Create category ⊕</button></div><div style="height:20px"></div><button class="btn w" onclick="openForm()">Save</button>`)
}
function tg(id){const i=D.cats.indexOf(id);i<0?D.cats.push(id):D.cats.splice(i,1);openCats()}
function openCal(){
 const y=cm.getFullYear(),m=cm.getMonth(),f=new Date(y,m,1).getDay(),n=new Date(y,m+1,0).getDate(),t=today(),due=new Set(S.items.filter(i=>!i.fin).map(i=>i.due));
 let c='';for(let k=0;k<f;k++){const d=new Date(y,m,k-f+1);c+=`<div class="d o">${d.getDate()}</div>`}
 for(let d=1;d<=n;d++){const s=iso(new Date(y,m,d));c+=`<div class="d${s==t?' t':''}">${d}${due.has(s)?'<i></i>':''}</div>`}
 modal(`<button class="del" onclick="closeM()">✕</button><div class="hd"><button onclick="cm=new Date(${y},${m-1},1);openCal()">‹</button>${cm.toLocaleString('en',{month:'long',year:'numeric'})}<button onclick="cm=new Date(${y},${m+1},1);openCal()">›</button></div><div class="cg">${['Sun','Mon','Tue','Wed','Thu','Fri','Sat'].map(x=>`<b>${x}</b>`).join('')}${c}</div>`)
}
function exp(){
 const data=JSON.stringify({v:1,cats:S.cats,items:S.items,custom:S.custom,days:S.days},null,1);
 if(!DL){const a=document.createElement('a');a.href=URL.createObjectURL(new Blob([data],{type:'application/json'}));a.download='synapse-backup-'+today()+'.json';document.body.appendChild(a);a.click();a.remove();note='Exported '+S.items.length+' item(s).';return render()}
 DL.save({filename:'synapse-backup-'+today()+'.json',data}).then(()=>{note='Exported '+S.items.length+' item(s).';render()}).catch(e=>{note=e&&e.code=='declined'?'Download cancelled.':'Export failed.';render()})
}
function imp(file){
 if(!file)return;const r=new FileReader();
 r.onload=()=>{try{
  const j=JSON.parse(r.result);if(!j||!Array.isArray(j.items))throw 0;
  const map={};(j.cats||[]).forEach(c=>{const nm=String(c.name||'').slice(0,40);if(!nm)return;let e=S.cats.find(x=>x.name==nm);if(!e){e={id:uid(),name:nm};S.cats.push(e)}map[c.id]=e.id});
  let n=0;j.items.forEach(i=>{const id=String(i.id||uid());if(S.items.some(x=>x.id==id)||!i.topic)return;
   const iv=Array.isArray(i.iv)?i.iv.map(Number).filter(x=>x>0):ADJ;
   S.items.push({id,topic:String(i.topic).slice(0,120),iv:iv.length?iv:ADJ,adj:!!i.adj,cats:(i.cats||[]).map(c=>map[c]).filter(Boolean),rem:String(i.rem||'00:00'),notes:String(i.notes||''),step:+i.step||0,due:/^\d{4}-\d\d-\d\d$/.test(i.due)?i.due:today(),fin:!!i.fin});n++});
  (j.days||[]).forEach(d=>{if(/^\d{4}-\d\d-\d\d$/.test(d)&&!S.days.includes(d))S.days.push(d)});
  (j.custom||[]).forEach(v=>{if(Array.isArray(v)&&v.every(x=>x>0)&&!S.custom.some(c=>JSON.stringify(c)==JSON.stringify(v)))S.custom.push(v.map(Number))});
  save();note='Added '+n+' new item(s).'}catch(e){note='Invalid file. Nothing was changed.'}render()};
 r.readAsText(file)
}
render();
</script>
<style>
button{transition:transform .12s,filter .12s,background .2s}button:active{transform:scale(.92);filter:brightness(1.15)}
.ov{animation:fi .2s}.sh{animation:su .28s cubic-bezier(.2,.9,.3,1)}
@keyframes fi{from{opacity:0}}@keyframes su{from{transform:translateY(60%);opacity:0}}@keyframes pop{from{transform:scale(.94);opacity:0}}
#app{animation:fi .25s}.item{animation:pop .3s ease both;cursor:pointer;transition:transform .25s,opacity .25s}.item.out{transform:translateX(110%);opacity:0}
.ok{background:#2e7d32;color:#fff}.del{color:#ef5350}.plus{box-shadow:0 2px 8px rgba(33,150,243,.5)}
.btn{background:linear-gradient(135deg,#2196f3,#1976d2);box-shadow:0 3px 10px rgba(33,150,243,.35)}
.rowb{display:flex;align-items:center;gap:12px;width:100%;background:var(--card);border:1px solid var(--bd);border-radius:14px;padding:12px 14px;margin-bottom:10px;text-align:left}
.ic{width:44px;height:44px;border-radius:12px;display:grid;place-items:center;font-size:22px;flex:none}.ar{margin-left:auto;color:var(--bl);font-size:22px}
.circ{width:48px;height:48px;border-radius:50%;border:0;font-size:22px;flex:none}
.coral{background:#f87171;color:#111;font-weight:700;border-radius:14px;border:0;padding:14px;flex:1;font-size:17px}
.tabs{display:flex;border-bottom:1px solid var(--bd);margin-bottom:12px}.tabs button{flex:1;background:none;border:0;padding:12px;border-bottom:2px solid transparent;color:var(--mu)}.tabs button.on{color:var(--tx);font-weight:700;border-color:var(--tx)}
.badge{display:inline-block;background:#5a2f2f;color:#fff;border-radius:12px;padding:4px 12px;font-size:14px;margin-top:6px}
.d{cursor:pointer;transition:background .2s}.d.s{outline:2px solid var(--bl)}.dt{position:absolute;left:0;right:0;bottom:1px;display:flex;justify-content:center;gap:3px}.dt i{position:static;margin:0}
.sk{position:fixed;inset:0;z-index:99;background:rgba(0,0,0,.84);display:flex;flex-direction:column;align-items:center;justify-content:center;animation:fi .25s;overflow:hidden;color:#fff;text-align:center}
.sf{font-size:120px;animation:drop .6s cubic-bezier(.2,1.6,.4,1),flm 1.1s .6s ease-in-out infinite alternate}
@keyframes flm{from{transform:scale(1) rotate(-4deg)}to{transform:scale(1.15) rotate(4deg)}}@keyframes drop{from{transform:translateY(-60vh) scale(.3);opacity:0}}
.sn{font-size:110px;font-weight:900;line-height:1;color:var(--c);text-shadow:0 0 30px var(--c)}.sn.bump{animation:bmp .5s cubic-bezier(.2,1.8,.4,1)}@keyframes bmp{from{transform:scale(.4)}60%{transform:scale(1.35)}}
.st{font-size:24px;font-weight:700;margin-top:6px}.sk-h{margin-top:28px;color:#aaa;font-size:14px}
.cf{position:absolute;left:50%;top:60%;width:9px;height:14px;border-radius:2px;animation:cfx 1.8s ease-out both}@keyframes cfx{to{transform:translate(var(--x),var(--y)) rotate(var(--r));opacity:0}}
@media (prefers-reduced-motion:reduce){*{animation:none!important;transition:none!important}}
</style>
<script>
/* override layer: redefines functions above */
let sel=null;
const ORD=n=>n+(n%100>10&&n%100<14?'th':['th','st','nd','rd'][n%10>3?0:n%10]);
const fd=s=>{const d=P(s);return d.toLocaleString('en',{month:'long'})+' '+ORD(d.getDate())},fdy=s=>fd(s)+', '+P(s).getFullYear();
function sync(i){const p=i.sched.find(x=>!x.done);i.fin=!p;if(p)i.due=p.d}
function norm(i){if(!Array.isArray(i.sched)){const b=i.due||today();i.start=b;i.sched=[{d:b,done:false}].concat((i.iv||ADJ).slice(i.step||0).map(n=>({d:add(b,n),done:false})))}i.start=i.start||i.sched[0].d;sync(i);return i}
function applyTheme(){const t=S.theme;if(t=='Dark'||t=='Light')document.documentElement.setAttribute('data-theme',t.toLowerCase());else document.documentElement.removeAttribute('data-theme')}
function done(id,el){const go=()=>{const i=S.items.find(x=>x.id==id);if(!i)return;const t=today();if(!S.days.includes(t))S.days.push(t);const p=i.sched.find(x=>!x.done);if(p)p.done=true;sync(i);save();render()};const c=el&&el.closest('.item');if(c){c.classList.add('out');setTimeout(go,260)}else go()}
function card(i,ck){return `<div class="item" onclick="openItem('${i.id}')"><div class="t"><div>${esc(i.topic)}</div><div>${lbl(i)}</div></div>${ck?`<button class="ok" onclick="event.stopPropagation();done('${i.id}',this)">✓</button>`:''}</div>`}
function setHTML(){const r=(c,i,t,s,f)=>`<button class="rowb" onclick="${f}"><span class="ic" style="background:${c}">${i}</span><span><div>${t}</div><div class="sub" style="margin:0">${s}</div></span><span class="ar">›</span></button>`;
return `<div class="top"><h1 style="color:var(--tx)">Settings</h1></div><div class="sc" style="background:linear-gradient(135deg,#1e88e5,#7e57c2);color:#fff;border:0"><div class="n">🔥 ${streak()}</div><div>day streak · best ${best()}</div></div><p class="sub">App</p>${r('#37474f','🌙','Theme',S.theme||'System','openTheme()')}${r('#43a047','🏁','Finished',S.items.filter(i=>i.fin).length+' completed','openFin()')}${r('#e53935','🔔','Notifications',S.notif?'On':'Off','toggleNotif()')}<p class="sub">Backup</p>${r('#fb8c00','⬇️','Export items','Download a .json file','exp()')}${r('#8e24aa','⬆️','Import items','Add items from a .json file',"$('#f').click()")}<input id="f" type="file" accept=".json,application/json" hidden onchange="imp(this.files[0]);this.value=''"><div class="msg">${esc(note)}</div><p class="sub">Data is saved in this browser only. Export regularly.</p>`}
const _r=render;render=function(){S.items.forEach(i=>{if(!i.sched)norm(i)});_r();if(tab=='set')$('#app').innerHTML=setHTML()};
function openTheme(){modal(`<h3>Theme</h3>${['System','Dark','Light'].map(x=>`<button class="opt${(S.theme||'System')==x?' on':''}" onclick="S.theme='${x}';save();applyTheme();render();openTheme()">${x}<span class="rd"></span></button>`).join('')}`)}
function openFin(){const L=S.items.filter(i=>i.fin);modal(`<h3>Finished</h3>${L.map(i=>`<div class="item"><div class="t"><div>${esc(i.topic)}</div><div>Completed</div></div><button class="del" onclick="askDel('${i.id}')">🗑</button></div>`).join('')||'<div class="empty">Nothing finished yet</div>'}`)}
function openItem(id,sn){const i=S.items.find(x=>x.id==id);if(!i)return;modal(`<div style="display:flex;align-items:center;gap:12px;margin-bottom:16px"><div style="flex:1;font-size:20px;overflow-wrap:anywhere">${esc(i.topic)}</div><button class="del" onclick="closeM()">✕</button></div><div style="display:flex;gap:10px;align-items:center"><button class="coral" onclick="openItem('${id}',!${!!sn})">See notes</button><button class="circ" style="background:#26a69a;color:#fff" onclick="openSched('${id}','all')">📅</button><button class="circ" style="background:#ffa726" onclick="editItem('${id}')">✏️</button><button class="circ" style="background:#ef5350" onclick="askDel('${id}')">🗑</button></div>${sn?`<p style="white-space:pre-wrap;overflow-wrap:anywhere;margin-top:16px">${esc(i.notes||'No notes')}</p>`:''}`)}
function openSched(id,tb){const i=S.items.find(x=>x.id==id);if(!i)return;const t=today(),L=i.sched.filter(x=>tb=='all'||(tb=='up')==!x.done);modal(`<h3>Schedule</h3><div class="tabs">${[['all','All'],['up','Upcoming'],['dn','Completed']].map(([k,n])=>`<button class="${tb==k?'on':''}" onclick="openSched('${id}','${k}')">${n}</button>`).join('')}</div>${L.map(x=>{const d=diff(x.d,t);return `<div class="item"><span class="ic" style="background:#5a2f2f">📅</span><div class="t"><div>${fdy(x.d)}</div><span class="badge">${x.done?'Completed':d==0?'Today':d==1?'Tomorrow':d>1?'In '+d+' days':-d+' day(s) ago'}</span></div></div>`}).join('')||'<div class="empty">Nothing here</div>'}`)}
function editItem(id){const i=S.items.find(x=>x.id==id);D={id,topic:i.topic,iv:i.iv.slice(),adj:!!i.adj,cats:(i.cats||[]).slice(),rem:i.rem||'00:00',notes:i.notes||''};openForm()}
const _of=openForm;openForm=function(){_of();if(D&&D.id){const h=document.querySelector('.sh h3');if(h)h.textContent='Edit'}};
function saveItem(){if(!D.topic.trim())return;const t=today();if(D.id){const i=S.items.find(x=>x.id==D.id);if(i){const ch=JSON.stringify(i.iv)!=JSON.stringify(D.iv),dc=i.sched.filter(x=>x.done).length;Object.assign(i,{topic:D.topic.trim(),iv:D.iv,adj:D.adj,cats:D.cats,rem:D.rem||'00:00',notes:D.notes});if(ch)i.sched=[i.start].concat(D.iv.map(n=>add(i.start,n))).map((d,k)=>({d,done:k<dc}));sync(i)}}else{const i={id:uid(),topic:D.topic.trim(),iv:D.iv,adj:D.adj,cats:D.cats,rem:D.rem||'00:00',notes:D.notes,start:t,sched:[t].concat(D.iv.map(n=>add(t,n))).map(d=>({d,done:false}))};sync(i);S.items.push(i)}save();D=null;closeM();render()}
function openCal(){sel=sel||today();const y=cm.getFullYear(),m=cm.getMonth(),f=new Date(y,m,1).getDay(),n=new Date(y,m+1,0).getDate(),t=today(),cnt={};S.items.forEach(i=>i.sched.forEach(x=>{if(!x.done)cnt[x.d]=(cnt[x.d]||0)+1}));let c='';for(let k=0;k<f;k++)c+=`<div class="d o">${new Date(y,m,k-f+1).getDate()}</div>`;for(let d=1;d<=n;d++){const s=iso(new Date(y,m,d)),q=Math.min(cnt[s]||0,3);c+=`<div class="d${s==t?' t':''}${s==sel?' s':''}" onclick="sel='${s}';openCal()">${d}${q?`<span class="dt">${'<i></i>'.repeat(q)}</span>`:''}</div>`}
const L=S.items.filter(i=>i.sched.some(x=>!x.done&&x.d==sel));modal(`<button class="del" onclick="closeM()">✕</button><div class="hd"><button onclick="cm=new Date(${y},${m-1},1);openCal()">‹</button>${cm.toLocaleString('en',{month:'long',year:'numeric'})}<button onclick="cm=new Date(${y},${m+1},1);openCal()">›</button></div><div class="cg">${['Sun','Mon','Tue','Wed','Thu','Fri','Sat'].map(x=>`<b>${x}</b>`).join('')}${c}</div><div style="margin-top:16px">${L.map(i=>`<div class="item" onclick="openItem('${i.id}')"><div class="t"><div>${esc(i.topic)}</div><div>${fd(sel)}</div></div></div>`).join('')||'<div class="empty">No revisions</div>'}</div>`)}
function imp(file){if(!file)return;const r=new FileReader();r.onload=()=>{try{const j=JSON.parse(r.result);if(!j||!Array.isArray(j.items))throw 0;const map={},rx=/^\d{4}-\d\d-\d\d$/;(j.cats||[]).forEach(c=>{const nm=String(c.name||'').slice(0,40);if(!nm)return;let e=S.cats.find(x=>x.name==nm);if(!e){e={id:uid(),name:nm};S.cats.push(e)}map[c.id]=e.id});let n=0;j.items.forEach(i=>{const id=String(i.id||uid());if(S.items.some(x=>x.id==id)||!i.topic)return;const iv=Array.isArray(i.iv)?i.iv.map(Number).filter(x=>x>0):ADJ,o={id,topic:String(i.topic).slice(0,120),iv:iv.length?iv:ADJ,adj:!!i.adj,cats:(i.cats||[]).map(c=>map[c]).filter(Boolean),rem:String(i.rem||'00:00'),notes:String(i.notes||''),step:+i.step||0,due:rx.test(i.due)?i.due:today()};if(Array.isArray(i.sched)&&i.sched.length&&i.sched.every(x=>x&&rx.test(x.d))){o.sched=i.sched.map(x=>({d:x.d,done:!!x.done}));o.start=rx.test(i.start)?i.start:o.sched[0].d}S.items.push(norm(o));n++});(j.days||[]).forEach(d=>{if(rx.test(d)&&!S.days.includes(d))S.days.push(d)});(j.custom||[]).forEach(v=>{if(Array.isArray(v)&&v.every(x=>x>0)&&!S.custom.some(c=>JSON.stringify(c)==JSON.stringify(v)))S.custom.push(v.map(Number))});save();note='Added '+n+' new item(s).'}catch(e){note='Invalid file. Nothing was changed.'}render()};r.readAsText(file)}
const DEF=ADJ,mk=(b,iv)=>[...new Set([b].concat(iv.map(n=>add(b,n))))].sort().map(d=>({d,done:false}));
function saveItem(){if(!D.topic.trim())return;const t=today();if(D.id){const i=S.items.find(x=>x.id==D.id);if(i){const ch=JSON.stringify(i.iv)!=JSON.stringify(D.iv),dc=i.sched.filter(x=>x.done).length;Object.assign(i,{topic:D.topic.trim(),iv:D.iv,adj:D.adj,cats:D.cats,rem:D.rem||'00:00',notes:D.notes});if(ch)i.sched=mk(i.start,D.iv).map((x,k)=>({d:x.d,done:k<dc}));sync(i)}}else{const i={id:uid(),topic:D.topic.trim(),iv:D.iv,adj:D.adj,cats:D.cats,rem:D.rem||'00:00',notes:D.notes,start:t,sched:mk(t,D.iv)};sync(i);S.items.push(i)}save();D=null;closeM();render()}
function saveCustom(){const v=[...document.querySelectorAll('.cvi')].map(x=>x.value.trim()===''?NaN:Number(x.value));if(v.some(x=>!Number.isInteger(x)||x<0)){const sh=document.querySelector('.sh');let e=sh.querySelector('#ce');if(!e){e=document.createElement('div');e.id='ce';e.className='msg';e.style.color='#ef5350';sh.insertBefore(e,sh.querySelector('.row'))}e.textContent='Fill every field with a whole number (0 or more).';return}const same=JSON.stringify(v)==JSON.stringify(DEF);if(!same&&!S.custom.some(c=>JSON.stringify(c)==JSON.stringify(v)))S.custom.push(v);D.iv=v;D.adj=same;save();openForm()}
const _oc=openCustom;openCustom=function(n,v){if(!v&&n==3){n=DEF.length;v=DEF.slice()}_oc(n,v);document.querySelectorAll('.cvi').forEach((x,i)=>{x.min=0;if(v&&v[i]!=null&&v[i]!=='')x.value=v[i]})};
const _r2=render;render=function(){_r2();if(!SOK)$('#app').insertAdjacentHTML('afterbegin','<div class="msg" style="color:#ef5350">Cannot save data in this view. Export your items or use the installed app.</div>')};
const tier=n=>n>=100?{f:'hue-rotate(15deg) saturate(1.6) brightness(1.25)',c:'#ffd54f'}:n>=50?{f:'hue-rotate(270deg)',c:'#d05ce3'}:n>=10?{f:'hue-rotate(190deg)',c:'#29b6f6'}:{f:'none',c:'#ffa726'};
/* streak: a day with no due revision counts; a day is lost only if a due revision was not ticked that day */
function sinfo(){const t=today(),miss=new Set();let pend=false;S.items.forEach(i=>i.sched.forEach(x=>{if(!x.done){if(x.d<t)miss.add(x.d);else if(x.d==t)pend=true}else if(x.doneOn&&x.doneOn>x.d)miss.add(x.d)}));let cur=0,b=0;for(let d=S.since||t,k=0;d<=t&&k<4000;d=add(d,1),k++){if(d==t){if(!pend)cur++}else if(miss.has(d))cur=0;else cur++;b=Math.max(b,cur)}return{n:cur,best:b,ok:!pend}}
function streak(){return sinfo().n}function best(){return sinfo().best}
function chk(){const s=sinfo(),t=today();if(s.ok&&s.n>0&&S.shown!=t){S.shown=t;save();showStreak(s.n)}}
function showStreak(n){const T=tier(n),ms=n==10||n==50||n==100,o=document.createElement('div');o.className='sk';o.style.setProperty('--c',T.c);o.innerHTML=`<div class='sf' style='filter:${T.f}'>🔥</div><div class='sn'>${n>1?n-1:n}</div><div class='st'>day streak${ms?' - milestone!':''}</div><div class='sk-h'>tap to continue</div>`+(ms?Array.from({length:28},(_,i)=>`<i class='cf' style='--x:${Math.round((Math.random()*2-1)*45)}vw;--y:${-Math.round(20+Math.random()*60)}vh;--r:${Math.round(Math.random()*720)}deg;background:hsl(${i*13},90%,60%);animation-delay:${(Math.random()*.3).toFixed(2)}s'></i>`).join(''):'');o.onclick=()=>o.remove();document.body.appendChild(o);if(n>1)setTimeout(()=>{const e=o.querySelector('.sn');if(e){e.textContent=n;e.classList.add('bump')}},650);setTimeout(()=>o.remove(),3800)}
function done(id,el){const go=()=>{const i=S.items.find(x=>x.id==id);if(!i)return;const t=today(),p=i.sched.find(x=>!x.done);if(p){p.done=true;p.doneOn=t}sync(i);save();render();chk()};const c=el&&el.closest('.item');if(c){c.classList.add('out');setTimeout(go,260)}else go()}
function paint(){const n=streak(),h=`<span style='filter:${tier(n).f}'>🔥</span> ${n}`,e=document.querySelector('.fire'),m=document.querySelector('.sc .n');if(e)e.innerHTML=h;if(m)m.innerHTML=h}
/* notifications: fire while the app is open; background delivery is best effort (see sw.js) */
function notifOK(){return 'Notification' in window&&Notification.permission=='granted'&&S.notif}
async function notify(txt){try{const r=navigator.serviceWorker&&await navigator.serviceWorker.getRegistration();if(r)return r.showNotification('Synapse',{body:txt,icon:'icon-192.png',tag:'synapse-due'});new Notification('Synapse',{body:txt})}catch(e){}}
function dueCheck(){if(!notifOK())return;const t=today(),n=new Date(),hm=('0'+n.getHours()).slice(-2)+':'+('0'+n.getMinutes()).slice(-2);S.nt=S.nt||{};let c=0;S.items.forEach(i=>{if(!i.fin&&i.due<=t&&(i.rem||'00:00')<=hm&&S.nt[i.id]!=t){S.nt[i.id]=t;c++}});if(c){save();notify(c+' revision(s) to review today')}}
async function toggleNotif(){if(!('Notification' in window)){note='Notifications are not supported in this view.';return render()}if(S.notif){S.notif=false;save();note='Notifications off.'}else{const p=await Notification.requestPermission();if(p=='granted'){S.notif=true;save();note='Notifications on.';dueCheck()}else note='Permission was not granted.'}render()}
function pushDue(){try{if(!window.caches)return;caches.open('synapse-data').then(c=>c.put('due.json',new Response(JSON.stringify({on:!!S.notif,dates:S.items.filter(i=>!i.fin).map(i=>i.due)})))).catch(()=>{});navigator.serviceWorker&&navigator.serviceWorker.ready.then(r=>r.periodicSync&&r.periodicSync.register('due',{minInterval:43200000})).catch(()=>{})}catch(e){}}
S.items.forEach(norm);if(!S.since)S.since=[...S.items.map(i=>i.start),...S.days,today()].sort()[0];applyTheme();save();
const _r3=render;render=function(){_r3();paint();pushDue()};
setInterval(dueCheck,30000);document.addEventListener('visibilitychange',()=>{if(!document.hidden){dueCheck();chk()}});
render();dueCheck();setTimeout(chk,400);
</script>
<script>if('serviceWorker' in navigator)navigator.serviceWorker.register('sw.js').catch(()=>{})</script>
</body>
</html>
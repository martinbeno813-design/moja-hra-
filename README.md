from pathlib import Path

html = r'''<!doctype html>
<html lang="sk">
<head>
<meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>Orbitálne stredisko 3D</title>
<style>
*{box-sizing:border-box}body{margin:0;background:#07111d;color:#eaf3ff;font:14px system-ui,Arial;overflow:hidden}
#view{position:fixed;inset:0}canvas{display:block}
.panel{position:fixed;background:rgba(7,17,29,.88);border:1px solid #36516a;border-radius:12px;padding:12px;backdrop-filter:blur(8px);box-shadow:0 8px 30px #0006}
#top{top:10px;left:10px;right:10px;display:flex;gap:10px;align-items:center;flex-wrap:wrap}
#left{top:82px;left:10px;width:220px;max-height:calc(100vh - 94px);overflow:auto}
#right{top:82px;right:10px;width:235px}
#bottom{bottom:12px;left:50%;transform:translateX(-50%);display:flex;gap:8px;align-items:center;white-space:nowrap}
h3{margin:0 0 9px;font-size:15px;color:#8fd4ff}button{background:#18344c;color:#eaf3ff;border:1px solid #426581;border-radius:7px;padding:8px 10px;cursor:pointer;margin:2px}button:hover{background:#245272}button.active{background:#176c91;border-color:#78d5ff}
.part{display:flex;justify-content:space-between;align-items:center;width:100%;margin:4px 0;text-align:left}
small,.muted{color:#9db2c5}.stat{display:flex;justify-content:space-between;margin:6px 0}.bar{height:7px;background:#1a2c3b;border-radius:8px;overflow:hidden;margin:4px 0 8px}.bar i{display:block;height:100%;background:#56c7ff;width:0}
#help{position:fixed;bottom:12px;left:12px;max-width:320px;font-size:12px;color:#c2d4e5;background:#07111dcc;padding:9px;border-radius:9px}
#message{color:#ffd27d;min-width:120px}#buildnote{font-size:12px;color:#b9ccdc;line-height:1.45}
@media(max-width:700px){#left{width:175px}#right{width:175px;top:auto;bottom:70px}#help{display:none}#top{font-size:12px}}
</style>
</head>
<body>
<div id="view"></div>
<div id="top" class="panel">
 <b>🚀 ORBITÁLNE STREDISKO 3D</b>
 <button id="buildBtn" class="active">Montáž rakety</button><button id="launchBtn">Štart</button><button id="resetBtn">Reset</button>
 <span id="message">Priprav raketu na štart.</span>
 <span style="margin-left:auto">Čas: <b id="clock">06:00</b> · Deň <b id="day">1</b> / 365</span>
 <button id="timeBtn">Čas ×1</button>
</div>
<div id="left" class="panel">
 <h3>Dielňa – súčiastky</h3>
 <div class="muted">Vyber diel. Pridá sa na vrch zostavenej rakety.</div>
 <button class="part" data-part="capsule">👨‍🚀 Kabína <small>1 200 kg</small></button>
 <button class="part" data-part="probe">🛰️ Sonda <small>180 kg</small></button>
 <button class="part" data-part="tankS">Palivová nádrž S <small>250 kg</small></button>
 <button class="part" data-part="tankM">Palivová nádrž M <small>650 kg</small></button>
 <button class="part" data-part="tankL">Palivová nádrž L <small>1 400 kg</small></button>
 <button class="part" data-part="engineS">Motor A-1 <small>ťah 90 kN</small></button>
 <button class="part" data-part="engineM">Motor A-2 <small>ťah 240 kN</small></button>
 <button class="part" data-part="engineL">Motor A-3 <small>ťah 620 kN</small></button>
 <button class="part" data-part="booster">Pomocný stupeň <small>ťah 400 kN</small></button>
 <button class="part" data-part="fairing">Aerodynamický kryt <small>80 kg</small></button>
 <button class="part" data-part="solar">Solárny panel <small>35 kg</small></button>
 <button class="part" data-part="wing">Riadiace krídelká <small>45 kg</small></button>
 <button class="part" data-part="strut">Spojovacia vzpera <small>20 kg</small></button>
 <button id="symmetry">Symetria: 1×</button><button id="remove">Odobrať vrchný diel</button>
 <div id="buildnote">Tip: Na štart potrebuješ kabínu s posádkou, nádrž a motor. Panely sa vo vesmíre rozložia.</div>
</div>
<div id="right" class="panel">
 <h3>Telemetria</h3>
 <div class="stat"><span>Výška</span><b id="alt">0 m</b></div>
 <div class="stat"><span>Rýchlosť</span><b id="speed">0 m/s</b></div>
 <div class="stat"><span>Palivo</span><b id="fuel">0 kg</b></div><div class="bar"><i id="fuelbar"></i></div>
 <div class="stat"><span>Hmotnosť</span><b id="mass">0 kg</b></div>
 <div class="stat"><span>Gravitácia</span><b id="grav">9,81 m/s²</b></div>
 <div class="stat"><span>Teplota plášťa</span><b id="heat">20 °C</b></div>
 <div class="stat"><span>Stav</span><b id="status">Na rampe</b></div>
 <hr style="border-color:#29465d">
 <div class="muted">Riadenie počas letu</div>
 <div>W/S – sklon rakety</div><div>A/D – otáčanie</div><div>Shift / Ctrl – plyn</div><div>Medzerník – zapáliť motor</div><div>J – odhodiť stupeň</div><div>X – vypnúť motor</div><div>P – pauza</div>
</div>
<div id="bottom" class="panel">
 <button id="ignite">🔥 ZAPÁLIŤ</button><button id="stage">Oddeliť stupeň</button><button id="deploy">Rozložiť panely</button><span>Plyn</span><input id="throttle" type="range" min="0" max="100" value="0" style="width:110px"><b id="thval">0%</b>
</div>
<div id="help">Najprv poskladaj raketu v dielni. Potom stlač Štart. Kamera: ťahaj myšou, kolieskom približuj. Vo vzduchu sa pri vysokej rýchlosti zahrieva plášť.</div>
<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r152/three.min.js"></script>
<script>
(()=>{
const mount=document.getElementById('view');
const scene=new THREE.Scene();scene.background=new THREE.Color(0x87b9d8);scene.fog=new THREE.Fog(0x87b9d8,1800,9000);
const camera=new THREE.PerspectiveCamera(55,innerWidth/innerHeight,.1,100000);camera.position.set(28,24,44);
const renderer=new THREE.WebGLRenderer({antialias:true});renderer.setSize(innerWidth,innerHeight);renderer.setPixelRatio(Math.min(devicePixelRatio,2));renderer.shadowMap.enabled=true;renderer.shadowMap.type=THREE.PCFSoftShadowMap;renderer.toneMapping=THREE.ACESFilmicToneMapping;mount.appendChild(renderer.domElement);
scene.add(new THREE.HemisphereLight(0xb9dcff,0x35402b,1.3));const sun=new THREE.DirectionalLight(0xffedcc,2.4);sun.position.set(-80,120,60);sun.castShadow=true;scene.add(sun);
const mat=(c,r=.7,m=0)=>new THREE.MeshStandardMaterial({color:c,roughness:r,metalness:m});
const groundMat=mat(0x42633d), waterMat=mat(0x174d78,.25,.25), metal=mat(0x9caab5,.28,.8), white=mat(0xe4e9ec,.4,.35), black=mat(0x18232c,.5,.5), orange=mat(0xff7a19,.35,.2);
const ground=new THREE.Mesh(new THREE.PlaneGeometry(20000,20000),groundMat);ground.rotation.x=-Math.PI/2;ground.position.y=-1;ground.receiveShadow=true;scene.add(ground);
const water=new THREE.Mesh(new THREE.PlaneGeometry(12000,12000),waterMat);water.rotation.x=-Math.PI/2;water.position.set(450,-.6,-550);scene.add(water);
// hills and distant mountains
for(let i=0;i<100;i++){let h=12+Math.random()*65,r=25+Math.random()*65;let g=new THREE.ConeGeometry(r,h,6);let o=new THREE.Mesh(g,mat(i%3?0x526b4c:0x68735e));o.position.set((Math.random()-.5)*1800,h/2-2,(Math.random()-.5)*1800);o.rotation.y=Math.random()*6;o.castShadow=true;scene.add(o)}
// launch centre buildings, runway and tower
const pad=new THREE.Mesh(new THREE.CylinderGeometry(11,13,1.2,32),mat(0x596875,.7,.5));pad.position.set(0,.1,0);pad.receiveShadow=true;scene.add(pad);
function box(w,h,d,x,y,z,material){let o=new THREE.Mesh(new THREE.BoxGeometry(w,h,d),material);o.position.set(x,y,z);o.castShadow=true;o.receiveShadow=true;scene.add(o);return o}
box(34,8,24,-42,4,-35,mat(0x9aa9ad));box(18,16,14,-75,8,-35,mat(0x607b8b));box(3,38,3,-15,19,-5,metal);box(2,2,2,-15,39,-5,orange);
for(let i=0;i<5;i++)box(3,5,1,-50+i*7,4.5,-22,mat(0x29465a));
const runway=box(18,.2,160,40,.1,-80,mat(0x303b43));for(let i=0;i<15;i++)box(.6,.05,5,40,.23,-10-i*10,white);
// clouds
const cloudMat=new THREE.MeshStandardMaterial({color:0xffffff,transparent:true,opacity:.76,roughness:1});
for(let i=0;i<26;i++){let group=new THREE.Group();for(let j=0;j<7;j++){let s=new THREE.Mesh(new THREE.SphereGeometry(8+Math.random()*9,12,8),cloudMat);s.position.set((j-3)*10,Math.random()*5,Math.random()*8);group.add(s)}group.position.set((Math.random()-.5)*1800,90+Math.random()*90,(Math.random()-.5)*1800);scene.add(group)}
// sky moon/planet
const skyMoon=new THREE.Mesh(new THREE.SphereGeometry(18,24,18),mat(0xc9c9b9));skyMoon.position.set(-600,500,-1500);scene.add(skyMoon);
// rocket parts definitions
const defs={
 capsule:{name:'Kabína',mass:1200,fuel:0,h:3,r:1.5,type:'capsule'},
 probe:{name:'Sonda',mass:180,fuel:0,h:1.4,r:1.1,type:'probe'},
 tankS:{name:'Nádrž S',mass:250,fuel:900,h:3.2,r:1.45,type:'tank'},
 tankM:{name:'Nádrž M',mass:650,fuel:2400,h:4.5,r:1.7,type:'tank'},
 tankL:{name:'Nádrž L',mass:1400,fuel:5200,h:6,r:2,type:'tank'},
 engineS:{name:'Motor A-1',mass:180,fuel:0,h:2.1,r:1.2,thrust:90,type:'engine'},
 engineM:{name:'Motor A-2',mass:390,fuel:0,h:2.6,r:1.65,thrust:240,type:'engine'},
 engineL:{name:'Motor A-3',mass:780,fuel:0,h:3.2,r:2,thrust:620,type:'engine'},
 booster:{name:'Pomocný stupeň',mass:500,fuel:1800,h:5,r:1.25,thrust:400,type:'booster'},
 fairing:{name:'Aerodynamický kryt',mass:80,fuel:0,h:2.5,r:2.1,type:'fairing'},
 solar:{name:'Solárny panel',mass:35,fuel:0,h:.3,r:2.8,type:'solar'},
 wing:{name:'Riadiace krídelká',mass:45,fuel:0,h:.4,r:2.4,type:'wing'},
 strut:{name:'Spojovacia vzpera',mass:20,fuel:0,h:.4,r:1.8,type:'strut'}
};
let parts=[],rocket=new THREE.Group();scene.add(rocket);let flight=false,launched=false,ignited=false,paused=false,panels=false,stageCount=0,sym=1;
let altitude=0,velocity=0,fuel=0,mass=0,heat=20,throttle=0,vertical=0,horizontal=0,clock=6,day=1,timeScale=1,crashed=false;
function makePart(key){let d=defs[key],g=new THREE.Group();let body;
if(d.type==='capsule'){body=new THREE.Mesh(new THREE.CylinderGeometry(.9,1.5,d.h,12),white);body.position.y=d.h/2;let win=new THREE.Mesh(new THREE.SphereGeometry(.48,16,12),mat(0x4ca3c7,.12,.6));win.position.set(0,d.h*.65,1.02);g.add(win)}
else if(d.type==='probe'){body=new THREE.Mesh(new THREE.CylinderGeometry(.65,1,d.h,12),metal);body.position.y=d.h/2}
else if(d.type==='tank'){body=new THREE.Mesh(new THREE.CylinderGeometry(d.r,d.r,d.h,16),white);body.position.y=d.h/2;let band=new THREE.Mesh(new THREE.CylinderGeometry(d.r*1.02,d.r*1.02,.18,16),orange);band.position.y=d.h*.18;g.add(band)}
else if(d.type==='engine'||d.type==='booster'){body=new THREE.Mesh(new THREE.CylinderGeometry(d.r*.65,d.r,d.h,16),metal);body.position.y=d.h/2;let nozzle=new THREE.Mesh(new THREE.CylinderGeometry(d.r*.38,d.r*.7,.9,16),black);nozzle.position.y=-.45;g.add(nozzle)}
else if(d.type==='fairing'){body=new THREE.Mesh(new THREE.ConeGeometry(d.r,d.h,16),white);body.position.y=d.h/2}
else if(d.type==='solar'){body=new THREE.Mesh(new THREE.BoxGeometry(.2,.3,2.8),mat(0x174a91,.25,.6));body.position.y=.2;for(let x of [-1.4,1.4]){let p=new THREE.Mesh(new THREE.BoxGeometry(.08,.35,1.2),metal);p.position.set(0,.2,x);g.add(p)}}
else {body=new THREE.Mesh(new THREE.BoxGeometry(d.r*2,.4,.35),orange);body.position.y=.2}
g.add(body);g.userData={key};g.traverse(o=>{if(o.isMesh){o.castShadow=true;o.receiveShadow=true}});return g}
function rebuild(){rocket.clear();let y=0;parts.forEach(p=>{let d=defs[p.key];p.obj=makePart(p.key);p.obj.position.y=y;rocket.add(p.obj);p.y=y;y+=d.h});rocket.position.set(0,1,0);fuel=parts.reduce((s,p)=>s+defs[p.key].fuel,0);mass=parts.reduce((s,p)=>s+defs[p.key].mass+defs[p.key].fuel,0);updateUI()}
function addPart(k){if(flight)return;parts.push({key:k});rebuild();msg(defs[k].name+' pridaný.')}
function updateUI(){document.getElementById('fuel').textContent=Math.round(fuel)+' kg';document.getElementById('mass').textContent=Math.round(mass)+' kg';document.getElementById('fuelbar').style.width=(fuel/Math.max(1,parts.reduce((s,p)=>s+defs[p.key].fuel,0))*100)+'%'}
function msg(t){document.getElementById('message').textContent=t}
document.querySelectorAll('[data-part]').forEach(b=>b.onclick=()=>addPart(b.dataset.part));
document.getElementById('symmetry').onclick=()=>{sym=sym===1?2:sym===2?4:1;document.getElementById('symmetry').textContent='Symetria: '+sym+'×';msg('Symetria nastavena na '+sym+'× (panely a krídelká).')};
document.getElementById('remove').onclick=()=>{if(parts.length){parts.pop();rebuild()}};
function launch(){if(launched)return;if(!parts.some(p=>['capsule','probe'].includes(p.key))){msg('Najprv pridaj kabínu alebo sondu.');return}if(!parts.some(p=>defs[p.key].thrust)){msg('Raketa potrebuje aspoň jeden motor.');return}if(!parts.some(p=>defs[p.key].fuel)){msg('Raketa potrebuje palivovú nádrž.');return}flight=true;launched=true;document.getElementById('buildBtn').classList.remove('active');msg('Raketa je na štartovacej rampe. Čaká na zážih.');}
document.getElementById('launchBtn').onclick=launch;document.getElementById('buildBtn').onclick=()=>{if(!launched){flight=false;msg('Režim montáže.')}};
document.getElementById('ignite').onclick=ignite;function ignite(){if(!flight){launch();if(!flight)return}if(!parts.some(p=>['capsule','probe'].includes(p.key))){msg('Bez posádky/sondy štart zablokovaný.');return}ignited=true;msg('Motory zapálené!');}
document.getElementById('stage').onclick=stage;function stage(){if(!flight||parts.length<2)return;let idx=parts.findIndex(p=>['engine','booster'].includes(defs[p.key].type));if(idx<0)idx=parts.length-1;let gone=parts.splice(Math.max(0,idx-1),Math.min(2,parts.length));gone.forEach(p=>{rocket.remove(p.obj)});rebuild();stageCount++;msg('Stupeň '+stageCount+' oddelený.');}
document.getElementById('deploy').onclick=()=>{panels=true;parts.filter(p=>p.key==='solar').forEach(p=>{let panel=new THREE.Mesh(new THREE.BoxGeometry(8,.12,2.8),mat(0x164c9a,.2,.7));panel.position.set(4,p.y+1,0);rocket.add(panel)});msg('Solárne panely rozložené.');};
document.getElementById('resetBtn').onclick=()=>{parts=[];flight=launched=ignited=crashed=panels=false;altitude=velocity=heat=0;heat=20;vertical=horizontal=0;throttle=0;document.getElementById('throttle').value=0;rebuild();rocket.position.set(0,1,0);rocket.rotation.set(0,0,0);msg('Nová raketa – dielňa pripravená.')};
document.getElementById('timeBtn').onclick=()=>{timeScale=timeScale===1?10:timeScale===10?100:1;document.getElementById('timeBtn').textContent='Čas ×'+timeScale};
document.getElementById('throttle').oninput=e=>{throttle=+e.target.value/100;document.getElementById('thval').textContent=e.target.value+'%'};
const keys={};addEventListener('keydown',e=>{keys[e.key.toLowerCase()]=true;if(e.code==='Space'){e.preventDefault();ignite()}if(e.key.toLowerCase()==='j')stage();if(e.key.toLowerCase()==='x'){ignited=false;msg('Motory vypnuté.')}if(e.key.toLowerCase()==='p')paused=!paused});
addEventListener('keyup',e=>keys[e.key.toLowerCase()]=false);
let yaw=0,pitch=0;
function getStats(){let maxFuel=parts.reduce((s,p)=>s+defs[p.key].fuel,0);document.getElementById('alt').textContent=Math.max(0,Math.round(altitude))+' m';document.getElementById('speed').textContent=Math.round(Math.abs(velocity))+' m/s';document.getElementById('grav').textContent=(9.81*Math.pow(6371000/(6371000+Math.max(0,altitude)),2)).toFixed(2)+' m/s²';document.getElementById('heat').textContent=Math.round(heat)+' °C';document.getElementById('status').textContent=crashed?'Havarovaná':altitude>100000?'Vesmír':flight?'Let':'Na rampe';document.getElementById('fuel').textContent=Math.round(fuel)+' kg';document.getElementById('fuelbar').style.width=(maxFuel?fuel/maxFuel*100:0)+'%';document.getElementById('mass').textContent=Math.round(mass)+' kg'}
function update(dt){if(!paused){clock+=dt*timeScale/3600*24;if(clock>=24){clock-=24;day++;if(day>365)day=1}document.getElementById('clock').textContent=String(Math.floor(clock)).padStart(2,'0')+':'+String(Math.floor((clock%1)*60)).padStart(2,'0');document.getElementById('day').textContent=day;
let sunAngle=clock/24*Math.PI*2;sun.position.set(Math.cos(sunAngle)*250,Math.max(15,Math.sin(sunAngle)*180),Math.sin(sunAngle)*250);sun.intensity=Math.max(.12,Math.sin(sunAngle)*2.5+.25);scene.background=new THREE.Color().setHSL(.56, .42, .12+Math.max(0,Math.sin(sunAngle))*.42);
if(flight&&!crashed){if(keys.w)pitch=Math.min(.75,pitch+dt*.65);if(keys.s)pitch=Math.max(-.75,pitch-dt*.65);if(keys.a)yaw+=dt*.6;if(keys.d)yaw-=dt*.6;if(keys.shift)throttle=Math.min(1,throttle+dt*.35);if(keys.control)throttle=Math.max(0,throttle-dt*.35);
if(ignited&&fuel>0){let thrust=parts.reduce((s,p)=>s+(defs[p.key].thrust||0),0)*1000*throttle;let burn=parts.reduce((s,p)=>s+((defs[p.key].thrust||0)>0?({engineS:1.8,engineM:4,engineL:8,booster:5}[p.key]||0):0),0)*throttle*dt;fuel=Math.max(0,fuel-burn);mass=Math.max(300,mass-burn);let grav=9.81*Math.pow(6371000/(6371000+altitude),2);velocity+=(thrust/Math.max(mass,1)-grav*Math.cos(pitch))*dt; if(fuel<=0){ignited=false;msg('Palivo sa minulo.');}}
else velocity-=9.81*Math.cos(pitch)*dt;
velocity*=Math.max(.92,1-dt*(altitude<50000?.002:.0001));altitude+=velocity*Math.cos(pitch)*dt;if(altitude<0){altitude=0;if(velocity<-8){crashed=true;ignited=false;msg('Náraz na zem! Raketa je poškodená.')}velocity=0}
rocket.position.y=1+altitude/12;rocket.rotation.z=pitch;rocket.rotation.y=yaw;
let air= Math.max(0,1-altitude/80000),speed=Math.abs(velocity);heat=Math.max(20,heat+(speed*speed*.000003*air-heat*.012)*dt);if(heat>650){msg('⚠️ Plášť sa prehrieva!');if(heat>1100&&Math.random()<dt*.5){crashed=true;ignited=false;msg('Raketa sa rozpadla v atmosfére.')}}}
}getStats()}
let drag=false,lastX=0,lastY=0,camYaw=.55,camPitch=.32,dist=65;renderer.domElement.addEventListener('pointerdown',e=>{drag=true;lastX=e.clientX;lastY=e.clientY;renderer.domElement.setPointerCapture(e.pointerId)});renderer.domElement.addEventListener('pointerup',()=>drag=false);renderer.domElement.addEventListener('pointermove',e=>{if(drag){camYaw-=(e.clientX-lastX)*.006;camPitch=Math.max(-.1,Math.min(1.25,camPitch+(e.clientY-lastY)*.005));lastX=e.clientX;lastY=e.clientY}});renderer.domElement.addEventListener('wheel',e=>{dist=Math.max(12,Math.min(250,dist+e.deltaY*.06))});
let prev=performance.now();function loop(now){let dt=Math.min(.04,(now-prev)/1000);prev=now;update(dt);let target=flight?rocket.position:new THREE.Vector3(0,6,0);camera.position.set(target.x+Math.sin(camYaw)*Math.cos(camPitch)*dist,target.y+Math.sin(camPitch)*dist,target.z+Math.cos(camYaw)*Math.cos(camPitch)*dist);camera.lookAt(target.x,target.y+3,target.z);renderer.render(scene,camera);requestAnimationFrame(loop)}requestAnimationFrame(loop);
addEventListener('resize',()=>{camera.aspect=innerWidth/innerHeight;camera.updateProjectionMatrix();renderer.setSize(innerWidth,innerHeight)});
rebuild();
})();
</script>
</body></html>'''
path = Path("/mnt/data/orbitalne_stredisko_3d.html")
path.write_text(html, encoding="utf-8")
print(f"Vytvorená hra: {path} ({path.stat().st_size:,} bajtov)")                                                                                                                                                                                                                                                      vies co spusti to ty

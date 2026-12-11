<!DOCTYPE html>
<html lang="tr">
<head>
<meta charset="utf-8">
<title>T-800 Görüş</title>
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
<link href="https://fonts.googleapis.com/css2?family=Share+Tech+Mono&display=swap" rel="stylesheet">
<style>
:root{--ink:#fff;--bg:#000}
html,body{height:100%;margin:0;background:var(--bg);overflow:hidden;color:var(--ink);font-family:'Share Tech Mono',ui-monospace,Menlo,Consolas,monospace}
#stage{position:fixed;inset:0;background:var(--bg)}
#v{position:absolute;inset:0;width:100%;height:100%;object-fit:cover;filter:grayscale(1) contrast(1.35) brightness(1.1)}
#red{position:absolute;inset:0;background:#ff1414;mix-blend-mode:multiply;pointer-events:none}
#c{position:absolute;inset:0;width:100%;height:100%;pointer-events:none}
#pt,#pb,#pl,#pr{position:fixed;visibility:hidden;pointer-events:none}
#pt{top:0;left:0;padding-top:env(safe-area-inset-top,0px)}
#pb{bottom:0;left:0;padding-bottom:env(safe-area-inset-bottom,0px)}
#pl{top:0;left:0;padding-left:env(safe-area-inset-left,0px)}
#pr{top:0;right:0;padding-right:env(safe-area-inset-right,0px)}
#intro{position:fixed;inset:0;background:var(--bg);display:flex;flex-direction:column;align-items:center;justify-content:center;gap:18px;padding:24px;text-align:center}
#intro[hidden]{display:none}
#intro h1{font-weight:400;font-size:26px;letter-spacing:.12em;margin:0}
#intro p{margin:0;max-width:34ch;font-size:14px;line-height:1.5;opacity:.8}
button{font:inherit;color:var(--ink);background:none;border:1px solid var(--ink);padding:12px 22px;font-size:15px;letter-spacing:.08em}
button:focus-visible{outline:2px solid var(--ink);outline-offset:3px}
#err{color:var(--ink);font-size:13px;max-width:34ch;line-height:1.4}
#flip{position:fixed;right:calc(env(safe-area-inset-right,0px) + 12px);bottom:calc(env(safe-area-inset-bottom,0px) + 40px);padding:6px 10px;font-size:12px;border-color:rgba(255,255,255,.7)}
#flip[hidden]{display:none}
</style>
</head>
<body>
<div id="stage"><video id="v" playsinline muted autoplay></video><div id="red"></div><canvas id="c"></canvas></div>
<div id="pt"></div><div id="pb"></div><div id="pl"></div><div id="pr"></div>
<button id="flip" hidden>Kamerayı çevir</button>
<div id="intro">
  <h1>T-800 GÖRÜŞ</h1>
  <p>Telefonu yan çevir. Kameranı açar, dünyayı kırmızı vizörden gösterir ve nesnelerin sınırlarını beyaz çizer. Görüntü cihazdan çıkmaz.</p>
  <button id="go">Vizörü başlat</button>
  <div id="err"></div>
</div>
<script>
const $=id=>document.getElementById(id);
const v=$('v'),c=$('c'),x=c.getContext('2d');
const o=document.createElement('canvas');o.width=64;o.height=48;
const ox=o.getContext('2d',{willReadFrequently:true});
const ec=document.createElement('canvas'),ex=ec.getContext('2d',{willReadFrequently:true});
const oc=document.createElement('canvas'),oc2=oc.getContext('2d');
let W,H,prev=null,stream=null,facing='environment',on=false,aiStarted=false;
let mot=0,box=null,boxT=0,threat=0,hdg=null,bright=.5,area0=0,trend=0,hex='',lastHex=0;
let model=null,ai='LOADING',dets=[],busy=false,lastDet=0,nid=0,EW=192,EH=108;
function rs(){const d=Math.min(devicePixelRatio||1,2);W=innerWidth;H=innerHeight;c.width=W*d;c.height=H*d;x.setTransform(d,0,0,d,0,0)}
addEventListener('resize',rs);rs();

const RH={person:1.7,chair:.9,couch:.9,bed:.6,'dining table':.75,tv:.6,laptop:.25,'cell phone':.15,bottle:.25,cup:.1,book:.22,keyboard:.15,mouse:.06,clock:.3,vase:.3,'potted plant':.5,car:1.5,bicycle:1,backpack:.45,umbrella:.9,knife:.2,scissors:.18,'wine glass':.2,bowl:.08,remote:.18,sink:.3,refrigerator:1.7,oven:.6,toilet:.4,cat:.3,dog:.5};
const VEH=['car','truck','bus','motorcycle','bicycle','train','airplane','boat'],WPN=['knife','scissors','baseball bat'];
const typ=k=>k==='person'?'HUMAN':VEH.includes(k)?'VEHICLE':WPN.includes(k)?'WEAPON?':k==='motion'?'UNKNOWN':'OBJECT';

function ld(src){return new Promise((res,rej)=>{const s=document.createElement('script');s.src=src;s.onload=res;s.onerror=rej;document.head.appendChild(s)})}
async function loadAI(){
  try{
    await ld('https://cdn.jsdelivr.net/npm/@tensorflow/tfjs@4.22.0/dist/tf.min.js');
    await ld('https://cdn.jsdelivr.net/npm/@tensorflow-models/coco-ssd@2.2.3/dist/coco-ssd.min.js');
    model=await cocoSsd.load({base:'lite_mobilenet_v2'});ai='ONLINE';
  }catch(e){ai='OFFLINE'}
}

async function start(){
  try{
    if(stream)stream.getTracks().forEach(t=>t.stop());
    stream=await navigator.mediaDevices.getUserMedia({video:{facingMode:{ideal:facing},width:{ideal:1280},height:{ideal:720}},audio:false});
    v.srcObject=stream;await v.play();
    $('intro').hidden=true;$('flip').hidden=false;on=true;prev=null;
    if(!aiStarted){aiStarted=true;loadAI()}
  }catch(e){
    $('err').textContent='Kamera açılamadı ('+(e&&e.name||'hata')+'). Safari için Ayarlar > Safari > Kamera iznini kontrol et.';
  }
}
$('go').onclick=async()=>{
  try{if(typeof DeviceOrientationEvent!=='undefined'&&DeviceOrientationEvent.requestPermission)await DeviceOrientationEvent.requestPermission()}catch(e){}
  try{if(document.documentElement.requestFullscreen)await document.documentElement.requestFullscreen();if(screen.orientation&&screen.orientation.lock)await screen.orientation.lock('landscape')}catch(e){}
  start();
};
$('flip').onclick=()=>{facing=facing==='environment'?'user':'environment';start()};
addEventListener('deviceorientation',e=>{
  if(e.webkitCompassHeading!=null)hdg=e.webkitCompassHeading;
  else if(e.alpha!=null&&e.absolute)hdg=(360-e.alpha)%360;
});

function analyze(now){
  if(v.readyState<2)return;
  ox.drawImage(v,0,0,64,48);
  const d=ox.getImageData(0,0,64,48).data,g=new Uint8Array(3072);let sum=0;
  for(let i=0;i<3072;i++){g[i]=d[i*4]*.3+d[i*4+1]*.59+d[i*4+2]*.11;sum+=g[i]}
  bright=sum/3072/255;
  const cols=new Uint8Array(64),rows=new Uint8Array(48);let n=0;
  if(prev)for(let i=0;i<3072;i++)if(Math.abs(g[i]-prev[i])>26){cols[i%64]++;rows[(i/64)|0]++;n++}
  prev=g;
  mot+=(Math.min(n/600,1)-mot)*.2;
  if(n>30){
    let x0=64,x1=-1,y0=48,y1=-1;
    for(let i=0;i<64;i++)if(cols[i]>1){if(i<x0)x0=i;if(i>x1)x1=i}
    for(let i=0;i<48;i++)if(rows[i]>1){if(i<y0)y0=i;if(i>y1)y1=i}
    if(x1>x0&&y1>y0){
      const nb=[x0/64,y0/48,(x1+1)/64,(y1+1)/48];
      box=box?box.map((p,i)=>p+(nb[i]-p)*.35):nb;boxT=now;
      const a=(box[2]-box[0])*(box[3]-box[1]);trend+=((a-area0)*8-trend)*.2;area0=a;
    }
  }
  if(box&&now-boxT>900)box=null;
}

function detect(now){
  if(!model||busy||now-lastDet<120||v.readyState<2)return;
  busy=true;lastDet=now;
  model.detect(v,10,.45).then(r=>{
    const nd=r.map(p=>({cls:p.class,sc:p.score,x:p.bbox[0],y:p.bbox[1],w:p.bbox[2],h:p.bbox[3]}));
    nd.forEach(q=>{
      const pv=dets.find(p=>p.cls===q.cls&&Math.hypot(p.x+p.w/2-q.x-q.w/2,p.y+p.h/2-q.y-q.h/2)<Math.max(p.w,p.h)*.6);
      if(pv){q.id=pv.id;['x','y','w','h'].forEach(k=>{q[k]=pv[k]+(q[k]-pv[k])*.55})}else q.id=++nid;
    });
    dets=nd;
  }).catch(()=>{}).finally(()=>{busy=false});
}

function map(){const vw=v.videoWidth||640,vh=v.videoHeight||480,s=Math.max(W/vw,H/vh);return{vw,vh,s,ox:(vw*s-W)/2,oy:(vh*s-H)/2}}

function edges(m,t){
  const eh=Math.round(EW*m.vh/m.vw);
  if(ec.height!==eh||ec.width!==EW){EH=eh;ec.width=oc.width=EW;ec.height=oc.height=EH}
  ex.drawImage(v,0,0,EW,EH);
  const d=ex.getImageData(0,0,EW,EH).data,n=EW*EH,g=new Float32Array(n),cov=new Uint8Array(n);
  for(let i=0;i<n;i++)g[i]=d[i*4]*.3+d[i*4+1]*.59+d[i*4+2]*.11;
  dets.forEach(q=>{
    const x0=Math.max(0,Math.floor((q.x-q.w*.03)/m.vw*EW)),x1=Math.min(EW-1,Math.ceil((q.x+q.w*1.03)/m.vw*EW));
    const y0=Math.max(0,Math.floor((q.y-q.h*.03)/m.vh*EH)),y1=Math.min(EH-1,Math.ceil((q.y+q.h*1.03)/m.vh*EH));
    for(let yy=y0;yy<=y1;yy++)for(let xx=x0;xx<=x1;xx++)cov[yy*EW+xx]=1;
  });
  const band=((((t*.22)%1)*H+m.oy)/(m.vh*m.s))*EH;
  const out=oc2.createImageData(EW,EH),od=out.data;
  for(let yy=1;yy<EH-1;yy++)for(let xx=1;xx<EW-1;xx++){
    const i=yy*EW+xx;
    const gx=g[i-EW+1]+2*g[i+1]+g[i+EW+1]-g[i-EW-1]-2*g[i-1]-g[i+EW-1];
    const gy=g[i+EW-1]+2*g[i+EW]+g[i+EW+1]-g[i-EW-1]-2*g[i-EW]-g[i-EW+1];
    const a=Math.min(1,Math.max(0,(Math.sqrt(gx*gx+gy*gy)-70)/140));
    if(!a)continue;
    const base=cov[i]?1:Math.abs(yy-band)<EH*.05?.7:.14;
    const j=i*4;od[j]=od[j+1]=od[j+2]=255;od[j+3]=a*base*255;
  }
  oc2.putImageData(out,0,0);
}

function T(s,px,py,sz,al){x.font=sz+'px "Share Tech Mono",ui-monospace,monospace';x.textAlign=al||'left';x.fillText(s,px,py)}
function seed(n){const s=Math.sin(n*12.9898)*43758.5453;return s-Math.floor(s)}

function draw(now){
  const t=now/1000;
  x.clearRect(0,0,W,H);
  if(!on)return;
  if(H>W){
    x.globalAlpha=.94;x.fillStyle='#000';x.fillRect(0,0,W,H);
    x.globalAlpha=1;x.fillStyle='#fff';
    T('TELEFONU YAN ÇEVİR',W/2,H/2,18,'center');
    T('Ekran dönüş kilidi kapalı olmalı',W/2,H/2+26,12,'center');
    return;
  }
  const st=$('pt').offsetHeight,sb=$('pb').offsetHeight,sl=$('pl').offsetWidth,sr=$('pr').offsetWidth;
  const L=sl+12,R=W-sr-12,m=map();

  /* edges */
  x.shadowBlur=0;x.globalAlpha=1;
  if(v.readyState>=2){edges(m,t);x.imageSmoothingEnabled=true;x.drawImage(oc,-m.ox,-m.oy,m.vw*m.s,m.vh*m.s)}
  x.fillStyle='#fff';x.strokeStyle='#fff';x.lineWidth=1;
  x.shadowColor='rgba(0,0,0,.55)';x.shadowBlur=3;

  /* targets */
  const tg=dets.map(q=>({
    k:q.cls.toUpperCase(),cls:q.cls,sc:q.sc,id:q.id,
    x:q.x*m.s-m.ox,y:q.y*m.s-m.oy,w:q.w*m.s,h:q.h*m.s,
    d:Math.min(60,Math.max(.3,(RH[q.cls]||.5)*.866*m.vh/q.h))
  }));
  if(!tg.length&&box&&ai!=='ONLINE'){
    const bh=(box[3]-box[1])*m.vh;
    tg.push({k:'MOTION',cls:'motion',id:7,x:box[0]*m.vw*m.s-m.ox,y:box[1]*m.vh*m.s-m.oy,w:(box[2]-box[0])*m.vw*m.s,h:bh*m.s,d:Math.min(40,Math.max(.6,1.8/Math.max(bh/m.vh,.04)))});
  }
  const rank=q=>(q.cls==='person'?3:WPN.includes(q.cls)?2:1)*1e6+q.w*q.h;
  tg.sort((a,b)=>rank(b)-rank(a));
  const p=tg[0];
  let want=3;
  if(p){
    const base={HUMAN:25,'WEAPON?':55,VEHICLE:15,OBJECT:5}[typ(p.cls)]||12;
    want=Math.min(99,base+mot*55+(trend>0?10:0));
  }
  threat+=(want-threat)*.06;
  const lock=threat>65&&!!p;

  x.globalAlpha=.9;
  tg.forEach(q=>{
    const Ln=Math.min(q.w,q.h)*.2+6;
    x.beginPath();
    [[q.x,q.y,1,1],[q.x+q.w,q.y,-1,1],[q.x,q.y+q.h,1,-1],[q.x+q.w,q.y+q.h,-1,-1]].forEach(([a,b,dx,dy])=>{x.moveTo(a+dx*Ln,b);x.lineTo(a,b);x.lineTo(a,b+dy*Ln)});
    x.stroke();
    x.globalAlpha=1;
    T(q.k+(q.sc?' '+Math.round(q.sc*100)+'%':'')+'  '+q.d.toFixed(1)+' M',Math.max(L,q.x),Math.max(st+48,q.y-8),11);
    x.globalAlpha=.9;
  });

  /* scan line */
  x.globalAlpha=.3;const sy=((t*.22)%1)*H;x.fillRect(0,sy,W,1);
  x.globalAlpha=.07;x.fillRect(0,sy-26,W,26);

  /* reticle */
  x.globalAlpha=.85;const cx=W/2,cy=H/2;
  x.beginPath();x.arc(cx,cy,20,0,7);
  x.moveTo(cx-34,cy);x.lineTo(cx-10,cy);x.moveTo(cx+10,cy);x.lineTo(cx+34,cy);
  x.moveTo(cx,cy-34);x.lineTo(cx,cy-10);x.moveTo(cx,cy+10);x.lineTo(cx,cy+34);x.stroke();
  x.globalAlpha=.7;T('X '+(cx|0)+' Y '+(cy|0),cx,cy+52,9,'center');
  if(lock&&((now/350)|0)%2===0){x.globalAlpha=1;T('TARGET LOCK',cx,cy-48,15,'center')}

  /* top bar */
  x.globalAlpha=1;
  const mode=lock?'LOCKED':p?'ACQUIRE':'SEARCH',cpu=38+Math.round(12*Math.sin(t*1.3)+mot*30);
  T('MODE '+mode,L,st+18,11);
  T('CPU '+cpu+'%',W*.28,st+18,11);
  T('PWR '+(97-((t/30)|0)%3)+'%',W*.42,st+18,11);
  T('AI '+ai,W*.56,st+18,11);
  T('OBJ '+tg.length,W*.7,st+18,11);
  T('TGT AUTO',R,st+18,11,'right');
  x.globalAlpha=.75;
  const dt=new Date();
  T(dt.toISOString().slice(0,10)+' '+dt.toTimeString().slice(0,8)+'.'+String(dt.getMilliseconds()).padStart(3,'0').slice(0,2),L,st+35,10);

  /* radar */
  const rx=L+46,ry=st+112,r=44;
  x.globalAlpha=.85;x.beginPath();x.arc(rx,ry,r,0,7);x.moveTo(rx+r/2,ry);x.arc(rx,ry,r/2,0,7);
  x.moveTo(rx-r,ry);x.lineTo(rx+r,ry);x.moveTo(rx,ry-r);x.lineTo(rx,ry+r);x.stroke();
  const a=t*2.2;x.globalAlpha=.9;x.beginPath();x.moveTo(rx,ry);x.lineTo(rx+Math.cos(a)*r,ry+Math.sin(a)*r);x.stroke();
  for(let i=1;i<9;i++){x.globalAlpha=.1*(9-i)/9;x.beginPath();x.moveTo(rx,ry);x.arc(rx,ry,r,a-i*.07-.07,a-i*.07);x.closePath();x.fill()}
  tg.forEach(q=>{
    const ang=(((q.x+q.w/2)/W-.5)*1.05)-Math.PI/2,rr=Math.min(1,q.d/12)*r;
    x.globalAlpha=1;x.beginPath();x.arc(rx+Math.cos(ang)*rr,ry+Math.sin(ang)*rr,q===p?3:2,0,7);x.fill();
  });
  const hd=hdg!=null?hdg:(270+Math.sin(t*.2)*18+360)%360;
  const dirs=['N','NE','E','SE','S','SW','W','NW'];
  x.globalAlpha=1;T('HDG '+String(Math.round(hd)%360).padStart(3,'0')+' '+dirs[Math.round(hd/45)%8],L,ry+r+16,11);
  x.globalAlpha=.85;
  T('LIGHT '+(bright<.3?'LOW':bright<.65?'MED':'HIGH')+' '+Math.round(bright*100)+'%',L,ry+r+32,10);
  T('TEMP '+(21+Math.round(Math.sin(t*.1)*2))+' C EST',L,ry+r+46,10);

  /* right panel */
  const rl=['TARGET ANALYSIS'];
  if(p){
    const id=1000+((p.id||1)*37)%9000;
    const beh=!p.cls.length?'':p.cls!=='person'&&mot<.08?'STATIONARY':trend>.02?'APPROACHING':trend<-.02?'RETREATING':mot>.5?'EVASIVE':'OBSERVING';
    rl.push('ID    T-'+id,'CLASS '+p.k,'TYPE  '+typ(p.cls),'RANGE '+p.d.toFixed(1)+' M EST');
    if(p.sc)rl.push('CONF  '+Math.round(p.sc*100)+'%');
    rl.push('THREAT '+Math.round(threat)+'%','PRED  '+beh);
    if(p.cls==='person')rl.push('FACE  '+Math.round(seed(id)*60+20)+'% MATCH','HR    '+Math.round(74+9*Math.sin(t*1.7)+seed(id)*10)+' BPM EST');
    rl.push('MOTION '+Math.round(mot*100)+'%');
  }else rl.push('NO TARGET','SCANNING...');
  const ry0=st+62;
  rl.forEach((s,i)=>{x.globalAlpha=i?.95:1;T(s,R,ry0+i*15,i?11:12,'right')});
  x.globalAlpha=.6;x.beginPath();x.moveTo(R-(rl[0].length*7.2),ry0+5);x.lineTo(R,ry0+5);x.stroke();

  /* bottom bar */
  const by=H-sb-14,sc=(t*7)%100;
  x.globalAlpha=1;T('SCAN '+sc.toFixed(0).padStart(2,'0')+'%',L,by,11);
  x.globalAlpha=.8;x.beginPath();x.moveTo(L+66,by-4);x.lineTo(L+186,by-4);x.stroke();x.fillRect(L+66,by-6,1.2*sc,4);
  if(now-lastHex>90){lastHex=now;let s='';for(let i=0;i<48;i++)s+=((Math.random()*256)|0).toString(16).toUpperCase().padStart(2,'0')+' ';hex=s}
  x.globalAlpha=.6;T(hex,L,by-20,9);
}
function loop(now){analyze(now);detect(now);draw(now);requestAnimationFrame(loop)}
requestAnimationFrame(loop);
</script>
</body>
</html>

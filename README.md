import { useState, useRef, useEffect } from "react";

const C = {
  bg: "#f0f2f5", sidebar: "#ffffff", panel: "#efeae2",
  card: "#f0f2f5", cardHover: "#e8eaed",
  accent: "#25a56a", accentDark: "#1a8a55",
  bubbleOut: "#d9fdd3", bubbleIn: "#ffffff",
  text: "#111b21", textMuted: "#667781", textDim: "#adb5bd",
  border: "#e9edef", online: "#25a56a", away: "#f0ad00",
  red: "#ea0038", callBg: "#1f2c34",
};

const EMOJI_LIST = ["😊","😂","❤️","👍","🔥","😍","🥺","😭","✨","🎉","😎","🤔","👏","😅","💯","🙌","🎊","💪","🫶","✌️"];

const initContacts = [
  { id:1, name:"Aria Voss", avatar:"AV", color:"#7c6af7", status:"online",
    lastMsg:"sounds good 👋", time:"now", unread:2,
    hasStatus:true, statusExpiry: Date.now() + 60000,
    msgs:[
      {id:1,from:"them",text:"hey! did you see the new update?",time:"10:02 AM",enc:true},
      {id:2,from:"me",text:"not yet, what's in it?",time:"10:04 AM",enc:true},
      {id:3,from:"them",text:"tons of new features! 🔥",time:"10:04 AM",enc:true},
      {id:4,from:"me",text:"nice, checking it out now",time:"10:06 AM",enc:true},
      {id:5,from:"them",text:"sounds good 👋",time:"10:07 AM",enc:true},
    ]},
  { id:2, name:"Dev Circle 🛠️", avatar:"DC", color:"#f78166", isGroup:true,
    memberCount:48, maxMembers:555,
    status:"48 members", lastMsg:"Ryo: PR is ready", time:"2m", unread:5, hasStatus:false,
    members:["Ryo","Leena","Sam","Priya","Alex","Jordan","Casey","Morgan","Riley","Taylor"],
    msgs:[
      {id:1,from:"them",name:"Ryo",text:"just pushed the new branch",time:"9:45 AM",enc:true},
      {id:2,from:"them",name:"Leena",text:"looks clean, I'll review after lunch",time:"9:47 AM",enc:true},
      {id:3,from:"me",text:"same, let's sync on the API changes too",time:"9:50 AM",enc:true},
      {id:4,from:"them",name:"Ryo",text:"PR is ready for review",time:"10:10 AM",enc:true},
    ]},
  { id:3, name:"Milo Chen", avatar:"MC", color:"#58a6ff", status:"away",
    lastMsg:"I'll ping you when I'm free", time:"18m", unread:0,
    hasStatus:true, statusExpiry: Date.now() + 40000,
    msgs:[
      {id:1,from:"me",text:"hey, free for a quick call?",time:"9:30 AM",enc:true},
      {id:2,from:"them",text:"in a meeting rn",time:"9:31 AM",enc:true},
      {id:3,from:"them",text:"I'll ping you when I'm free",time:"9:31 AM",enc:true},
    ]},
  { id:4, name:"Zara Osei", avatar:"ZO", color:"#f0883e", status:"online",
    lastMsg:"the designs are 🔥 btw", time:"1h", unread:0, hasStatus:false,
    msgs:[
      {id:1,from:"them",text:"hey can you review my figma file?",time:"8:00 AM",enc:true},
      {id:2,from:"me",text:"sure, send the link",time:"8:05 AM",enc:true},
      {id:3,from:"them",text:"here → figma.com/file/xyz",time:"8:06 AM",enc:true},
      {id:5,from:"them",text:"the designs are 🔥 btw",time:"9:00 AM",enc:true},
    ]},
  { id:5, name:"Night Owls 🦉", avatar:"NO", color:"#d2a8ff", isGroup:true,
    memberCount:312, maxMembers:555,
    status:"312 members", lastMsg:"Sami: anyone up?", time:"11pm", unread:12, hasStatus:false,
    members:["Sami","Jo","Alex","Riley","Morgan","Casey","Drew","Quinn","Blake","Sage"],
    msgs:[
      {id:1,from:"them",name:"Sami",text:"can't sleep again 😭",time:"11:30 PM",enc:true},
      {id:2,from:"them",name:"Jo",text:"same lol, coding at midnight",time:"11:31 PM",enc:true},
      {id:3,from:"me",text:"same club 🙋",time:"11:45 PM",enc:true},
      {id:4,from:"them",name:"Sami",text:"anyone up?",time:"12:01 AM",enc:true},
    ]},
];

function nowTime(){ return new Date().toLocaleTimeString([],{hour:"2-digit",minute:"2-digit"}); }

function Avatar({name,color,size=40}){
  return <div style={{width:size,height:size,borderRadius:"50%",background:color+"22",border:`2px solid ${color}44`,display:"flex",alignItems:"center",justifyContent:"center",fontSize:size*0.33,fontWeight:700,color,flexShrink:0,fontFamily:"monospace"}}>{name}</div>;
}

function OnlineDot({status}){
  if(status==="offline") return null;
  return <div style={{width:11,height:11,borderRadius:"50%",background:status==="online"?C.online:C.away,border:"2px solid #fff",position:"absolute",bottom:0,right:0}}/>;
}

function LockIcon({size=10,color=C.textDim}){
  return <svg width={size} height={size} viewBox="0 0 24 24" fill={color} style={{flexShrink:0,display:"inline-block"}}>
    <path d="M12 1C9.24 1 7 3.24 7 6v2H5a2 2 0 00-2 2v10a2 2 0 002 2h14a2 2 0 002-2V10a2 2 0 00-2-2h-2V6c0-2.76-2.24-5-5-5zm0 2c1.66 0 3 1.34 3 3v2H9V6c0-1.66 1.34-3 3-3zm0 9a2 2 0 110 4 2 2 0 010-4z"/>
  </svg>;
}

// ── Status Bar ─────────────────────────────────────────────────────────────
function StatusBar({contacts, onView}){
  const [tick,setTick] = useState(0);
  useEffect(()=>{ const t=setInterval(()=>setTick(x=>x+1),1000); return()=>clearInterval(t); },[]);
  const active = contacts.filter(c=>c.hasStatus && c.statusExpiry > Date.now());

  return <div style={{padding:"10px 14px",borderBottom:`1px solid ${C.border}`,display:"flex",gap:14,alignItems:"center",overflowX:"auto",background:"#fff",flexShrink:0}}>
    {/* My status */}
    <div style={{display:"flex",flexDirection:"column",alignItems:"center",gap:3,cursor:"pointer",flexShrink:0}}>
      <div style={{position:"relative"}}>
        <Avatar name="ME" color={C.accent} size={46}/>
        <div style={{position:"absolute",bottom:0,right:0,width:16,height:16,borderRadius:"50%",background:C.accent,border:"2px solid #fff",display:"flex",alignItems:"center",justifyContent:"center",fontSize:10,color:"#fff",fontWeight:900}}>+</div>
      </div>
      <span style={{fontSize:10,color:C.textMuted,whiteSpace:"nowrap"}}>My Status</span>
    </div>

    {active.map(c=>{
      const secsLeft = Math.max(0,Math.ceil((c.statusExpiry - Date.now())/1000));
      const pct = (secsLeft/60)*360;
      const r=20, circ=2*Math.PI*r;
      const dash=(pct/360)*circ;
      return <div key={c.id} onClick={()=>onView(c)} style={{display:"flex",flexDirection:"column",alignItems:"center",gap:3,cursor:"pointer",flexShrink:0}}>
        <div style={{position:"relative",width:48,height:48}}>
          <svg style={{position:"absolute",inset:0,transform:"rotate(-90deg)"}} width={48} height={48}>
            <circle cx={24} cy={24} r={r} fill="none" stroke="#e0e0e0" strokeWidth={2.5}/>
            <circle cx={24} cy={24} r={r} fill="none" stroke={c.color} strokeWidth={2.5}
              strokeDasharray={`${dash} ${circ}`}/>
          </svg>
          <div style={{position:"absolute",inset:3}}><Avatar name={c.avatar} color={c.color} size={42}/></div>
        </div>
        <span style={{fontSize:10,color:C.textMuted,whiteSpace:"nowrap"}}>{c.name.split(" ")[0]} · {secsLeft}s</span>
      </div>;
    })}
    {active.length===0 && <span style={{fontSize:12,color:C.textDim}}>No active statuses</span>}
  </div>;
}

// ── Status Viewer ──────────────────────────────────────────────────────────
function StatusViewer({contact, onClose}){
  const [secs,setSecs] = useState(Math.max(0,Math.ceil((contact.statusExpiry-Date.now())/1000)));
  useEffect(()=>{
    const t=setInterval(()=>{
      const s=Math.max(0,Math.ceil((contact.statusExpiry-Date.now())/1000));
      setSecs(s); if(s===0) onClose();
    },500);
    return()=>clearInterval(t);
  },[contact,onClose]);
  const STATUS_MSGS=["Just checking in 👀","Working hard 💻","Living my best life ✨","Available to chat 💬","Coffee break ☕"];
  const pct=((60-secs)/60)*100;
  const r=34, circ=2*Math.PI*r;
  return <div style={{position:"fixed",inset:0,background:"rgba(0,0,0,0.85)",zIndex:1000,display:"flex",alignItems:"center",justifyContent:"center"}} onClick={onClose}>
    <div style={{background:"#fff",borderRadius:24,padding:32,width:340,textAlign:"center",boxShadow:"0 20px 60px rgba(0,0,0,0.3)"}} onClick={e=>e.stopPropagation()}>
      <div style={{position:"relative",display:"inline-block",marginBottom:12}}>
        <svg width={80} height={80} style={{position:"absolute",inset:0,transform:"rotate(-90deg)"}}>
          <circle cx={40} cy={40} r={r} fill="none" stroke="#eee" strokeWidth={4}/>
          <circle cx={40} cy={40} r={r} fill="none" stroke={contact.color} strokeWidth={4}
            strokeDasharray={`${(pct/100)*circ} ${circ}`} style={{transition:"stroke-dasharray 0.5s"}}/>
        </svg>
        <div style={{position:"relative",zIndex:1,padding:8}}><Avatar name={contact.avatar} color={contact.color} size={64}/></div>
      </div>
      <div style={{fontWeight:700,fontSize:18,color:C.text}}>{contact.name}</div>
      <div style={{color:C.textMuted,fontSize:13,margin:"6px 0 16px"}}>{STATUS_MSGS[contact.id%STATUS_MSGS.length]}</div>
      <div style={{background:"#f0faf5",borderRadius:10,padding:"10px 16px",color:C.accentDark,fontSize:13,marginBottom:16}}>
        ⏱ Expires in <b>{secs}s</b>
      </div>
      <button onClick={onClose} style={{padding:"10px 32px",background:contact.color,border:"none",borderRadius:10,color:"#fff",fontWeight:600,cursor:"pointer",fontSize:14}}>Close</button>
    </div>
  </div>;
}

// ── Call Screen ────────────────────────────────────────────────────────────
function CallScreen({contact, type, onEnd}){
  const [dur,setDur]=useState(0);
  const [muted,setMuted]=useState(false);
  const [speaker,setSpeaker]=useState(true);
  const [camOff,setCamOff]=useState(false);
  useEffect(()=>{ const t=setInterval(()=>setDur(d=>d+1),1000); return()=>clearInterval(t); },[]);
  const fmt=s=>`${String(Math.floor(s/60)).padStart(2,"0")}:${String(s%60).padStart(2,"0")}`;
  const isVideo=type==="video";

  const BTN=(icon,label,act,active,danger)=>(
    <div style={{display:"flex",flexDirection:"column",alignItems:"center",gap:6}}>
      <button onClick={act} style={{width:56,height:56,borderRadius:"50%",background:danger?C.red:active?"#ffffff55":"rgba(255,255,255,0.2)",border:"1.5px solid rgba(255,255,255,0.3)",fontSize:22,cursor:"pointer",display:"flex",alignItems:"center",justifyContent:"center",transition:"all 0.2s"}}>{icon}</button>
      <span style={{color:"rgba(255,255,255,0.7)",fontSize:10}}>{label}</span>
    </div>
  );

  return <div style={{position:"fixed",inset:0,background:isVideo?"linear-gradient(135deg,#1a1a2e,#16213e)":C.callBg,zIndex:2000,display:"flex",flexDirection:"column",alignItems:"center",justifyContent:"space-between",padding:"60px 40px 50px"}}>
    <div style={{textAlign:"center"}}>
      <div style={{fontSize:12,color:"rgba(255,255,255,0.6)",marginBottom:12,display:"flex",alignItems:"center",justifyContent:"center",gap:6}}>
        <LockIcon size={12} color="rgba(255,255,255,0.6)"/> {isVideo?"Video":"Voice"} call · End-to-end encrypted
      </div>
      <Avatar name={contact.avatar} color={contact.color} size={96}/>
      <div style={{color:"#fff",fontSize:24,fontWeight:700,marginTop:14}}>{contact.name}</div>
      <div style={{color:"rgba(255,255,255,0.6)",fontSize:14,marginTop:4}}>{dur<4?"Connecting...":fmt(dur)}</div>
    </div>
    {isVideo && <div style={{position:"absolute",top:60,right:24,width:108,height:140,borderRadius:14,background:"#2d3436",border:"2px solid rgba(255,255,255,0.2)",display:"flex",alignItems:"center",justifyContent:"center",overflow:"hidden"}}>
      {camOff ? <span style={{fontSize:36}}>📷</span>
        : <div style={{width:"100%",height:"100%",background:"linear-gradient(#0984e3,#6c5ce7)",display:"flex",alignItems:"center",justifyContent:"center"}}><Avatar name="ME" color={C.accent} size={52}/></div>}
    </div>}
    <div style={{display:"flex",gap:20,flexWrap:"wrap",justifyContent:"center"}}>
      {BTN(muted?"🔇":"🎤",muted?"Unmute":"Mute",()=>setMuted(m=>!m),muted,false)}
      {BTN(speaker?"🔊":"🔈","Speaker",()=>setSpeaker(s=>!s),!speaker,false)}
      {isVideo && BTN(camOff?"📷":"📸",camOff?"Cam On":"Cam Off",()=>setCamOff(c=>!c),camOff,false)}
      {BTN("💬","Chat",onEnd,false,false)}
      {BTN("📵","End Call",onEnd,false,true)}
    </div>
  </div>;
}

// ── Create Group Modal ─────────────────────────────────────────────────────
function CreateGroupModal({onClose, onCreate}){
  const [name,setName]=useState("");
  const [count,setCount]=useState(2);
  const MAX=555;
  return <div style={{position:"fixed",inset:0,background:"rgba(0,0,0,0.5)",zIndex:500,display:"flex",alignItems:"center",justifyContent:"center"}} onClick={onClose}>
    <div style={{background:"#fff",borderRadius:20,padding:30,width:360,boxShadow:"0 20px 60px rgba(0,0,0,0.2)"}} onClick={e=>e.stopPropagation()}>
      <h3 style={{margin:"0 0 4px",color:C.text}}>Create New Group</h3>
      <p style={{margin:"0 0 20px",fontSize:12,color:C.textMuted}}>Maximum <b>{MAX}</b> members per group</p>
      <div style={{marginBottom:14}}>
        <label style={{fontSize:12,color:C.textMuted,display:"block",marginBottom:4}}>Group Name</label>
        <input value={name} onChange={e=>setName(e.target.value)} placeholder="Enter group name..."
          style={{width:"100%",padding:"10px 14px",border:`1.5px solid ${C.border}`,borderRadius:10,fontSize:14,outline:"none",boxSizing:"border-box"}}
          onFocus={e=>e.target.style.borderColor=C.accent} onBlur={e=>e.target.style.borderColor=C.border}/>
      </div>
      <div style={{marginBottom:20}}>
        <label style={{fontSize:12,color:C.textMuted,display:"block",marginBottom:6}}>
          Members: <b style={{color:C.accent}}>{count}</b> / {MAX}
        </label>
        <input type="range" min={2} max={MAX} value={count} onChange={e=>setCount(+e.target.value)}
          style={{width:"100%",accentColor:C.accent}}/>
        <div style={{display:"flex",justifyContent:"space-between",fontSize:11,color:C.textDim,marginTop:2}}>
          <span>2</span><span>{MAX} max</span>
        </div>
      </div>
      <div style={{background:"#f0faf5",borderRadius:10,padding:"10px 14px",marginBottom:20,display:"flex",gap:8,alignItems:"center"}}>
        <LockIcon size={12} color={C.accentDark}/>
        <span style={{fontSize:12,color:C.accentDark}}>Group messages are end-to-end encrypted</span>
      </div>
      <div style={{display:"flex",gap:10}}>
        <button onClick={onClose} style={{flex:1,padding:"10px",border:`1.5px solid ${C.border}`,borderRadius:10,background:"none",cursor:"pointer",fontSize:14,color:C.textMuted}}>Cancel</button>
        <button onClick={()=>{if(name.trim()) onCreate(name.trim(),count);}} disabled={!name.trim()}
          style={{flex:1,padding:"10px",border:"none",borderRadius:10,background:name.trim()?C.accent:"#ccc",color:"#fff",cursor:name.trim()?"pointer":"default",fontSize:14,fontWeight:600}}>
          Create Group
        </button>
      </div>
    </div>
  </div>;
}

// ── Group Info Modal ───────────────────────────────────────────────────────
function GroupInfoModal({contact, onClose}){
  const MAX=555;
  const pct=Math.round((contact.memberCount/MAX)*100);
  return <div style={{position:"fixed",inset:0,background:"rgba(0,0,0,0.5)",zIndex:500,display:"flex",alignItems:"center",justifyContent:"center"}} onClick={onClose}>
    <div style={{background:"#fff",borderRadius:20,padding:28,width:340,boxShadow:"0 20px 60px rgba(0,0,0,0.2)",maxHeight:"80vh",overflowY:"auto"}} onClick={e=>e.stopPropagation()}>
      <div style={{textAlign:"center",marginBottom:20}}>
        <Avatar name={contact.avatar} color={contact.color} size={64}/>
        <h3 style={{margin:"10px 0 2px",color:C.text}}>{contact.name}</h3>
        <div style={{fontSize:12,color:C.textMuted}}>Group · {contact.memberCount} of {MAX} members</div>
      </div>
      <div style={{marginBottom:20}}>
        <div style={{display:"flex",justifyContent:"space-between",fontSize:12,color:C.textMuted,marginBottom:6}}>
          <span>Capacity</span>
          <span style={{color:contact.memberCount>=MAX?C.red:C.accent,fontWeight:600}}>{contact.memberCount}/{MAX}</span>
        </div>
        <div style={{height:7,background:"#eee",borderRadius:10,overflow:"hidden"}}>
          <div style={{height:"100%",width:`${pct}%`,background:contact.memberCount>=500?C.red:C.accent,borderRadius:10}}/>
        </div>
        {contact.memberCount>=MAX&&<div style={{fontSize:11,color:C.red,marginTop:4}}>⚠️ Group is full</div>}
      </div>
      <div style={{background:"#f0faf5",borderRadius:10,padding:"10px 14px",marginBottom:16,display:"flex",gap:8,alignItems:"center"}}>
        <LockIcon size={12} color={C.accentDark}/>
        <span style={{fontSize:12,color:C.accentDark}}>End-to-end encrypted. Only members can read messages.</span>
      </div>
      <div style={{fontSize:13,fontWeight:600,color:C.text,marginBottom:10}}>Members shown:</div>
      {contact.members?.map((m,i)=>(
        <div key={i} style={{display:"flex",alignItems:"center",gap:10,padding:"7px 0",borderBottom:`1px solid ${C.border}`}}>
          <Avatar name={m.slice(0,2).toUpperCase()} color={["#7c6af7","#f78166","#58a6ff","#f0883e","#3fb950"][i%5]} size={32}/>
          <span style={{fontSize:13,color:C.text}}>{m}</span>
          {i===0&&<span style={{marginLeft:"auto",fontSize:10,color:C.accent,fontWeight:700}}>ADMIN</span>}
        </div>
      ))}
      <div style={{fontSize:12,color:C.textDim,textAlign:"center",margin:"10px 0"}}>
        + {Math.max(0,contact.memberCount-(contact.members?.length||0))} more members
      </div>
      <button onClick={onClose} style={{width:"100%",padding:"10px",border:`1.5px solid ${C.border}`,borderRadius:10,background:"none",cursor:"pointer",fontSize:14,color:C.textMuted}}>Close</button>
    </div>
  </div>;
}

// ── Location Picker ────────────────────────────────────────────────────────
function LocationPicker({onSend, onClose}){
  const [loading,setLoading]=useState(false);
  const [loc,setLoc]=useState(null);
  const [err,setErr]=useState("");

  const fetchLoc=()=>{
    setLoading(true); setErr("");
    navigator.geolocation.getCurrentPosition(
      p=>{ setLoc({lat:p.coords.latitude,lng:p.coords.longitude}); setLoading(false); },
      ()=>{ setLoc({lat:28.6139,lng:77.2090}); setLoading(false); setErr("Using New Delhi as default. Enable GPS for real location."); }
    );
  };

  return <div style={{position:"fixed",inset:0,background:"rgba(0,0,0,0.5)",zIndex:500,display:"flex",alignItems:"center",justifyContent:"center"}} onClick={onClose}>
    <div style={{background:"#fff",borderRadius:20,padding:26,width:340,boxShadow:"0 20px 60px rgba(0,0,0,0.2)"}} onClick={e=>e.stopPropagation()}>
      <h3 style={{margin:"0 0 4px",color:C.text}}>📍 Share Location</h3>
      <p style={{margin:"0 0 16px",fontSize:12,color:C.textMuted}}>Your location is encrypted before sending</p>
      {!loc && <button onClick={fetchLoc} disabled={loading}
        style={{width:"100%",padding:"12px",background:C.accent,border:"none",borderRadius:12,color:"#fff",fontSize:14,fontWeight:600,cursor:"pointer"}}>
        {loading?"📡 Getting location...":"📡 Get My Location"}
      </button>}
      {err&&<div style={{margin:"10px 0",fontSize:11,color:C.away}}>ℹ️ {err}</div>}
      {loc&&<>
        <div style={{borderRadius:12,overflow:"hidden",border:`1px solid ${C.border}`,marginBottom:12}}>
          <iframe
            src={`https://www.openstreetmap.org/export/embed.html?bbox=${loc.lng-0.01},${loc.lat-0.01},${loc.lng+0.01},${loc.lat+0.01}&layer=mapnik&marker=${loc.lat},${loc.lng}`}
            width="100%" height="160" style={{border:"none",display:"block"}} title="map" loading="lazy"/>
        </div>
        <div style={{fontSize:12,color:C.textMuted,marginBottom:14}}>📍 {loc.lat.toFixed(5)}, {loc.lng.toFixed(5)}</div>
        <div style={{display:"flex",gap:10}}>
          <button onClick={onClose} style={{flex:1,padding:"10px",border:`1.5px solid ${C.border}`,borderRadius:10,background:"none",cursor:"pointer",fontSize:14,color:C.textMuted}}>Cancel</button>
          <button onClick={()=>{ onSend(loc); onClose(); }}
            style={{flex:1,padding:"10px",border:"none",borderRadius:10,background:C.accent,color:"#fff",cursor:"pointer",fontSize:14,fontWeight:600}}>
            Send 🔒
          </button>
        </div>
      </>}
    </div>
  </div>;
}

// ── Location Bubble ────────────────────────────────────────────────────────
function LocationBubble({lat, lng, isMe}){
  return <div style={{borderRadius:12,overflow:"hidden",border:`1px solid ${isMe?"#b2dfb0":"#ddd"}`,width:220}}>
    <iframe src={`https://www.openstreetmap.org/export/embed.html?bbox=${lng-0.01},${lat-0.01},${lng+0.01},${lat+0.01}&layer=mapnik&marker=${lat},${lng}`}
      width="220" height="130" style={{border:"none",display:"block"}} title="loc" loading="lazy"/>
    <div style={{padding:"7px 10px",background:isMe?C.bubbleOut:C.bubbleIn,display:"flex",alignItems:"center",gap:7}}>
      <span>📍</span>
      <div>
        <div style={{fontSize:12,fontWeight:600,color:C.text}}>Shared Location</div>
        <div style={{fontSize:10,color:C.textMuted}}>{lat.toFixed(4)}, {lng.toFixed(4)}</div>
      </div>
    </div>
  </div>;
}

// ── Emoji Picker ───────────────────────────────────────────────────────────
function EmojiPicker({onPick, onClose}){
  return <div style={{position:"absolute",bottom:58,left:0,background:"#fff",border:`1px solid ${C.border}`,borderRadius:14,padding:12,boxShadow:"0 8px 30px rgba(0,0,0,0.15)",zIndex:100,display:"flex",flexWrap:"wrap",gap:4,width:248}}>
    {EMOJI_LIST.map(e=><button key={e} onClick={()=>{onPick(e);onClose();}}
      style={{background:"none",border:"none",fontSize:20,cursor:"pointer",padding:5,borderRadius:7,transition:"background 0.1s",lineHeight:1}}
      onMouseEnter={ev=>ev.target.style.background="#f0f0f0"}
      onMouseLeave={ev=>ev.target.style.background="none"}>{e}</button>)}
  </div>;
}

// ── Attach Menu ────────────────────────────────────────────────────────────
function AttachMenu({onLocation, onClose}){
  const items=[
    {icon:"📷",label:"Camera",act:onClose},
    {icon:"🖼️",label:"Gallery",act:onClose},
    {icon:"📄",label:"Document",act:onClose},
    {icon:"🎵",label:"Audio",act:onClose},
    {icon:"📍",label:"Location",act:()=>{ onLocation(); onClose(); }},
    {icon:"👤",label:"Contact",act:onClose},
  ];
  return <div style={{position:"absolute",bottom:58,left:44,background:"#fff",border:`1px solid ${C.border}`,borderRadius:14,padding:10,boxShadow:"0 8px 30px rgba(0,0,0,0.15)",zIndex:100,minWidth:160}}>
    {items.map((item,i)=>(
      <button key={i} onClick={item.act}
        style={{display:"flex",alignItems:"center",gap:10,background:"none",border:"none",cursor:"pointer",padding:"8px 12px",borderRadius:8,fontSize:13,color:C.text,width:"100%",textAlign:"left",transition:"background 0.1s"}}
        onMouseEnter={e=>e.currentTarget.style.background="#f5f5f5"}
        onMouseLeave={e=>e.currentTarget.style.background="none"}>
        <span style={{fontSize:18}}>{item.icon}</span>{item.label}
      </button>
    ))}
  </div>;
}

// ── Chat Panel ─────────────────────────────────────────────────────────────
function ChatPanel({contact, onCall, onGroupInfo}){
  const [messages,setMessages]=useState(contact.msgs);
  const [input,setInput]=useState("");
  const [typing,setTyping]=useState(false);
  const [showEmoji,setShowEmoji]=useState(false);
  const [showAttach,setShowAttach]=useState(false);
  const [showLocation,setShowLocation]=useState(false);
  const bottomRef=useRef(null);
  const groupNames=contact.members||[];

  useEffect(()=>{ setMessages(contact.msgs); setInput(""); setTyping(false); },[contact]);
  useEffect(()=>{ bottomRef.current?.scrollIntoView({behavior:"smooth"}); },[messages,typing]);

  const simulateReply=()=>{
    setTyping(true);
    setTimeout(()=>{
      const replies=["that makes sense!","got it 👍","haha yeah totally","interesting!","on it!","sounds great! 🔥","noted 👌","love that idea ✨","💯","sure thing!"];
      const msg={id:Date.now(),from:"them",enc:true,
        name:contact.isGroup?groupNames[Math.floor(Math.random()*groupNames.length)]:undefined,
        text:replies[Math.floor(Math.random()*replies.length)],time:nowTime()};
      setMessages(p=>[...p,msg]);
      setTyping(false);
    },1200+Math.random()*1500);
  };

  const send=()=>{
    if(!input.trim()) return;
    setMessages(p=>[...p,{id:Date.now(),from:"me",text:input.trim(),time:nowTime(),enc:true}]);
    setInput("");
    simulateReply();
  };

  const sendLocation=(loc)=>{
    setMessages(p=>[...p,{id:Date.now(),from:"me",time:nowTime(),enc:true,location:loc}]);
    simulateReply();
  };

  return <div style={{flex:1,display:"flex",flexDirection:"column",background:"#efeae2",height:"100%",
    backgroundImage:`url("data:image/svg+xml,%3Csvg width='60' height='60' viewBox='0 0 60 60' xmlns='http://www.w3.org/2000/svg'%3E%3Cg fill='none'%3E%3Cg fill='%23000' fill-opacity='0.025'%3E%3Cpath d='M36 34v-4h-2v4h-4v2h4v4h2v-4h4v-2h-4zm0-30V0h-2v4h-4v2h4v4h2V6h4V4h-4zM6 34v-4H4v4H0v2h4v4h2v-4h4v-2H6zM6 4V0H4v4H0v2h4v4h2V6h4V4H6z'/%3E%3C/g%3E%3C/g%3E%3C/svg%3E")`
  }} onClick={()=>{setShowEmoji(false);setShowAttach(false);}}>

    {/* Header */}
    <div style={{padding:"10px 16px",borderBottom:`1px solid ${C.border}`,display:"flex",alignItems:"center",gap:12,background:"#f0f2f5",flexShrink:0}}>
      <div style={{position:"relative",flexShrink:0,cursor:contact.isGroup?"pointer":"default"}} onClick={contact.isGroup?()=>onGroupInfo(contact):undefined}>
        <Avatar name={contact.avatar} color={contact.color} size={42}/>
        {!contact.isGroup&&<OnlineDot status={contact.status}/>}
      </div>
      <div style={{flex:1,cursor:contact.isGroup?"pointer":"default"}} onClick={contact.isGroup?()=>onGroupInfo(contact):undefined}>
        <div style={{color:C.text,fontWeight:700,fontSize:15}}>{contact.name}</div>
        <div style={{color:C.textMuted,fontSize:12,display:"flex",alignItems:"center",gap:4}}>
          <LockIcon size={10} color={C.accent}/>
          <span>{contact.isGroup?`${contact.memberCount}/${contact.maxMembers} members · encrypted`:typing?"typing...":contact.status==="online"?"online":contact.status==="away"?"away":"last seen recently"}</span>
        </div>
      </div>
      <div style={{display:"flex",gap:2}}>
        {[
          {icon:"📹",tip:"Video Call",act:()=>onCall("video",contact)},
          {icon:"📞",tip:"Voice Call",act:()=>onCall("voice",contact)},
          {icon:"🔍",tip:"Search",act:()=>{}},
          {icon:"⋮",tip:"More",act:()=>{}},
        ].map((btn,i)=>(
          <button key={i} title={btn.tip} onClick={btn.act}
            style={{background:"none",border:"none",cursor:"pointer",color:C.textMuted,fontSize:18,padding:"6px 8px",borderRadius:8,transition:"color 0.15s"}}
            onMouseEnter={e=>e.target.style.color=C.accent}
            onMouseLeave={e=>e.target.style.color=C.textMuted}>{btn.icon}</button>
        ))}
      </div>
    </div>

    {/* Encryption notice */}
    <div style={{margin:"10px auto",maxWidth:380,background:"#fef9e7",border:"1px solid #f0e68c",borderRadius:8,padding:"7px 14px",display:"flex",alignItems:"center",gap:7,flexShrink:0}}>
      <LockIcon size={11} color="#7a6d00"/>
      <span style={{fontSize:11.5,color:"#7a6d00"}}>Messages are end-to-end encrypted. No one outside this chat can read them.</span>
    </div>

    {/* Messages */}
    <div style={{flex:1,overflowY:"auto",padding:"4px 60px 8px"}}>
      {messages.map((msg,i)=>{
        const isMe=msg.from==="me";
        const prev=messages[i-1];
        const showName=!isMe&&contact.isGroup&&msg.name&&prev?.from!=="them";
        return <div key={msg.id} style={{display:"flex",flexDirection:"column",alignItems:isMe?"flex-end":"flex-start",marginTop:prev?.from!==msg.from?10:2}}>
          {showName&&<span style={{color:contact.color,fontSize:11.5,fontWeight:600,marginLeft:12,marginBottom:2}}>{msg.name}</span>}
          <div style={{maxWidth:"65%",padding:msg.location?"0":"9px 14px",background:isMe?C.bubbleOut:C.bubbleIn,borderRadius:isMe?"12px 12px 4px 12px":"12px 12px 12px 4px",boxShadow:"0 1px 2px rgba(0,0,0,0.12)"}}>
            {msg.location
              ? <LocationBubble lat={msg.location.lat} lng={msg.location.lng} isMe={isMe}/>
              : <>
                  <p style={{margin:0,color:C.text,fontSize:14,lineHeight:1.55,wordBreak:"break-word"}}>{msg.text}</p>
                  <div style={{display:"flex",alignItems:"center",justifyContent:"flex-end",gap:4,marginTop:3}}>
                    {msg.enc&&<LockIcon size={9} color={C.textDim}/>}
                    <span style={{color:C.textDim,fontSize:10.5}}>{msg.time}</span>
                    {isMe&&<span style={{color:C.accent,fontSize:11,fontWeight:700}}>✓✓</span>}
                  </div>
                </>
            }
          </div>
        </div>;
      })}
      {typing&&<div style={{display:"flex",marginTop:10}}>
        <div style={{padding:"10px 16px",background:C.bubbleIn,borderRadius:"12px 12px 12px 4px",boxShadow:"0 1px 2px rgba(0,0,0,0.1)",display:"flex",gap:4,alignItems:"center"}}>
          {[0,1,2].map(i=><div key={i} style={{width:7,height:7,borderRadius:"50%",background:C.textMuted,animation:`bounce 1.2s ${i*0.2}s infinite`}}/>)}
        </div>
      </div>}
      <div ref={bottomRef}/>
    </div>

    {/* Input bar */}
    <div style={{padding:"10px 16px",background:"#f0f2f5",borderTop:`1px solid ${C.border}`,display:"flex",alignItems:"center",gap:8,flexShrink:0,position:"relative"}}>
      {showEmoji&&<EmojiPicker onPick={e=>setInput(i=>i+e)} onClose={()=>setShowEmoji(false)}/>}
      {showAttach&&<AttachMenu onLocation={()=>setShowLocation(true)} onClose={()=>setShowAttach(false)}/>}
      <button onClick={()=>{setShowEmoji(s=>!s);setShowAttach(false);}}
        style={{background:"none",border:"none",fontSize:22,cursor:"pointer",color:C.textMuted,padding:4,borderRadius:8,flexShrink:0,transition:"color 0.15s"}}
        onMouseEnter={e=>e.target.style.color=C.accent} onMouseLeave={e=>e.target.style.color=C.textMuted}>😊</button>
      <button onClick={()=>{setShowAttach(s=>!s);setShowEmoji(false);}}
        style={{background:"none",border:"none",fontSize:20,cursor:"pointer",color:C.textMuted,padding:4,borderRadius:8,flexShrink:0,transition:"color 0.15s"}}
        onMouseEnter={e=>e.target.style.color=C.accent} onMouseLeave={e=>e.target.style.color=C.textMuted}>📎</button>
      <input value={input} onChange={e=>setInput(e.target.value)}
        onKeyDown={e=>{if(e.key==="Enter"&&!e.shiftKey){e.preventDefault();send();}}}
        placeholder="Type a message..."
        style={{flex:1,padding:"10px 16px",background:"#fff",border:`1px solid ${C.border}`,borderRadius:24,fontSize:14,outline:"none",transition:"border 0.2s"}}
        onFocus={e=>e.target.style.borderColor=C.accent}
        onBlur={e=>e.target.style.borderColor=C.border}/>
      <button onClick={send}
        style={{width:42,height:42,borderRadius:"50%",background:input.trim()?C.accent:"#ccc",border:"none",cursor:input.trim()?"pointer":"default",display:"flex",alignItems:"center",justifyContent:"center",fontSize:17,transition:"background 0.2s",flexShrink:0,color:"#fff",fontWeight:700}}>
        ➤
      </button>
    </div>
    {showLocation&&<LocationPicker onSend={sendLocation} onClose={()=>setShowLocation(false)}/>}
  </div>;
}

// ── Sidebar ────────────────────────────────────────────────────────────────
function Sidebar({contacts, active, onSelect, search, setSearch, onNewGroup}){
  const filtered=contacts.filter(c=>c.name.toLowerCase().includes(search.toLowerCase()));
  return <div style={{flex:1,display:"flex",flexDirection:"column",height:"100%",background:C.sidebar}}>
    <div style={{padding:"14px 16px 10px",borderBottom:`1px solid ${C.border}`,background:"#f0f2f5",flexShrink:0}}>
      <div style={{display:"flex",alignItems:"center",justifyContent:"space-between",marginBottom:12}}>
        <span style={{color:C.text,fontWeight:800,fontSize:20}}>Chatbox</span>
        <div style={{display:"flex",gap:2}}>
          <button onClick={onNewGroup} title="New Group"
            style={{background:"none",border:"none",cursor:"pointer",color:C.textMuted,fontSize:18,padding:"5px 7px",borderRadius:8,transition:"color 0.15s"}}
            onMouseEnter={e=>e.target.style.color=C.accent} onMouseLeave={e=>e.target.style.color=C.textMuted}>👥</button>
          <button style={{background:"none",border:"none",cursor:"pointer",color:C.textMuted,fontSize:18,padding:"5px 7px",borderRadius:8}}>✏️</button>
          <button style={{background:"none",border:"none",cursor:"pointer",color:C.textMuted,fontSize:18,padding:"5px 7px",borderRadius:8}}>⋮</button>
        </div>
      </div>
      <div style={{position:"relative"}}>
        <span style={{position:"absolute",left:12,top:"50%",transform:"translateY(-50%)",color:C.textDim,fontSize:13}}>🔍</span>
        <input value={search} onChange={e=>setSearch(e.target.value)} placeholder="Search or start new chat"
          style={{width:"100%",padding:"8px 12px 8px 34px",background:"#fff",border:`1px solid ${C.border}`,borderRadius:24,fontSize:13,outline:"none",boxSizing:"border-box"}}
          onFocus={e=>e.target.style.borderColor=C.accent} onBlur={e=>e.target.style.borderColor=C.border}/>
      </div>
    </div>
    <div style={{flex:1,overflowY:"auto"}}>
      {filtered.map(c=>(
        <div key={c.id} onClick={()=>onSelect(c)}
          style={{padding:"10px 16px",display:"flex",alignItems:"center",gap:12,cursor:"pointer",transition:"background 0.12s",background:active?.id===c.id?C.cardHover:"none",borderBottom:`1px solid ${C.border}`}}
          onMouseEnter={e=>{if(active?.id!==c.id)e.currentTarget.style.background="#f5f5f5";}}
          onMouseLeave={e=>{if(active?.id!==c.id)e.currentTarget.style.background="none";}}>
          <div style={{position:"relative",flexShrink:0}}>
            {c.hasStatus&&c.statusExpiry>Date.now()
              ? <div style={{position:"relative"}}><div style={{position:"absolute",inset:-3,borderRadius:"50%",border:`2.5px solid ${c.color}`,zIndex:1}}/><Avatar name={c.avatar} color={c.color} size={46}/></div>
              : <Avatar name={c.avatar} color={c.color} size={46}/>}
            {!c.isGroup&&<OnlineDot status={c.status}/>}
          </div>
          <div style={{flex:1,minWidth:0}}>
            <div style={{display:"flex",justifyContent:"space-between",alignItems:"center"}}>
              <span style={{color:C.text,fontWeight:600,fontSize:14}}>{c.name}</span>
              <span style={{color:c.unread>0?C.accent:C.textDim,fontSize:11,flexShrink:0}}>{c.time}</span>
            </div>
            <div style={{display:"flex",justifyContent:"space-between",alignItems:"center",marginTop:2}}>
              <div style={{display:"flex",alignItems:"center",gap:3,minWidth:0}}>
                <LockIcon size={9} color={C.textDim}/>
                <span style={{color:C.textMuted,fontSize:12.5,whiteSpace:"nowrap",overflow:"hidden",textOverflow:"ellipsis",maxWidth:165}}>{c.lastMsg}</span>
              </div>
              {c.unread>0&&<div style={{background:C.accent,color:"#fff",borderRadius:10,fontSize:10.5,fontWeight:700,minWidth:18,height:18,display:"flex",alignItems:"center",justifyContent:"center",padding:"0 5px",flexShrink:0}}>{c.unread}</div>}
            </div>
          </div>
        </div>
      ))}
    </div>
  </div>;
}

// ── Empty State ────────────────────────────────────────────────────────────
function EmptyState({onNewGroup}){
  const features=[{icon:"🔒",label:"E2E Encrypted"},{icon:"📍",label:"Location Share"},{icon:"📞",label:"Voice & Video"},{icon:"👥",label:"Groups ≤555"},{icon:"⏱",label:"1-min Status"}];
  return <div style={{flex:1,display:"flex",flexDirection:"column",alignItems:"center",justifyContent:"center",background:"#f0f2f5",gap:16,padding:40}}>
    <div style={{fontSize:64}}>💬</div>
    <h2 style={{color:C.text,margin:0,fontSize:22,fontWeight:800}}>Chatbox</h2>
    <p style={{color:C.textMuted,margin:0,textAlign:"center",maxWidth:340,lineHeight:1.7,fontSize:14}}>
      Send and receive messages, share live locations,<br/>and make encrypted calls. Select a chat to begin.
    </p>
    <div style={{display:"flex",gap:10,flexWrap:"wrap",justifyContent:"center",marginTop:4}}>
      {features.map((f,i)=>(
        <div key={i} style={{background:"#fff",borderRadius:12,padding:"12px 16px",textAlign:"center",boxShadow:"0 2px 8px rgba(0,0,0,0.07)"}}>
          <div style={{fontSize:22}}>{f.icon}</div>
          <div style={{fontSize:11,color:C.textMuted,marginTop:4,whiteSpace:"nowrap"}}>{f.label}</div>
        </div>
      ))}
    </div>
    <button onClick={onNewGroup} style={{marginTop:8,padding:"12px 28px",background:C.accent,border:"none",borderRadius:24,color:"#fff",fontSize:14,fontWeight:700,cursor:"pointer"}}>
      👥 Create New Group
    </button>
  </div>;
}

// ── ROOT ───────────────────────────────────────────────────────────────────
export default function App(){
  const [contacts,setContacts]=useState(initContacts);
  const [active,setActive]=useState(null);
  const [search,setSearch]=useState("");
  const [call,setCall]=useState(null);
  const [viewStatus,setViewStatus]=useState(null);
  const [showGroupModal,setShowGroupModal]=useState(false);
  const [groupInfo,setGroupInfo]=useState(null);

  const handleCreateGroup=(name,count)=>{
    const colors=["#7c6af7","#f78166","#58a6ff","#f0883e","#3fb950","#d2a8ff"];
    const g={
      id:Date.now(), name, avatar:name.slice(0,2).toUpperCase(),
      color:colors[Math.floor(Math.random()*colors.length)],
      isGroup:true, memberCount:count, maxMembers:555,
      status:`${count} members`, lastMsg:"Group created 🎉", time:"now", unread:0,
      hasStatus:false,
      members:["You","Alex","Ryo","Leena","Sam"].slice(0,Math.min(5,count)),
      msgs:[{id:1,from:"them",name:"System",
        text:`"${name}" group created with ${count} members. 🔒 All messages are end-to-end encrypted.`,
        time:nowTime(),enc:true}],
    };
    setContacts(p=>[g,...p]);
    setActive(g);
    setShowGroupModal(false);
  };

  return <>
    <style>{`
      @import url('https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700;800&display=swap');
      *{box-sizing:border-box;margin:0;padding:0;font-family:'DM Sans',sans-serif;}
      body{background:#f0f2f5;}
      ::-webkit-scrollbar{width:5px;}
      ::-webkit-scrollbar-track{background:transparent;}
      ::-webkit-scrollbar-thumb{background:#ccc;border-radius:4px;}
      @keyframes bounce{0%,60%,100%{transform:translateY(0)}30%{transform:translateY(-5px)}}
    `}</style>

    {call && <CallScreen contact={call.contact} type={call.type} onEnd={()=>setCall(null)}/>}
    {viewStatus && <StatusViewer contact={viewStatus} onClose={()=>setViewStatus(null)}/>}
    {showGroupModal && <CreateGroupModal onClose={()=>setShowGroupModal(false)} onCreate={handleCreateGroup}/>}
    {groupInfo && <GroupInfoModal contact={groupInfo} onClose={()=>setGroupInfo(null)}/>}

    <div style={{display:"flex",height:"100vh",width:"100vw",overflow:"hidden"}}>
      {/* Left Column */}
      <div style={{width:340,minWidth:280,display:"flex",flexDirection:"column",height:"100%",background:C.sidebar,borderRight:`1px solid ${C.border}`,flexShrink:0}}>
        <StatusBar contacts={contacts} onView={setViewStatus}/>
        <Sidebar contacts={contacts} active={active} onSelect={setActive} search={search} setSearch={setSearch} onNewGroup={()=>setShowGroupModal(true)}/>
      </div>
      {/* Right Column */}
      {active
        ? <ChatPanel key={active.id} contact={active} onCall={(type,c)=>setCall({type,contact:c})} onGroupInfo={setGroupInfo}/>
        : <EmptyState onNewGroup={()=>setShowGroupModal(true)}/>
      }
    </div>
  </>;
}

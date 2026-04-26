<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8"/>
<meta name="viewport" content="width=device-width, initial-scale=1.0"/>
<title>PPT Consultoria — Intranet</title>
<script src="https://unpkg.com/react@18/umd/react.production.min.js"></script>
<script src="https://unpkg.com/react-dom@18/umd/react-dom.production.min.js"></script>
<script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>
<style>
@import url('https://fonts.googleapis.com/css2?family=DM+Sans:wght@300;400;500;600;700&family=DM+Mono:wght@400;500&display=swap');
*{box-sizing:border-box;margin:0;padding:0;}
body{font-family:'DM Sans',sans-serif;background:var(--bg);color:var(--text);}
:root{--primary:#3b82f6;--pd:#3b82f622;--bg:#0d1520;--bg2:#111d2e;--bg3:#172338;--bg4:#1e2d42;--border:rgba(255,255,255,0.07);--b2:rgba(255,255,255,0.13);--text:#e2e8f0;--muted:#94a3b8;--r:10px;}
.sidebar{width:228px;min-width:228px;background:var(--bg2);border-right:1px solid var(--border);display:flex;flex-direction:column;height:100vh;position:fixed;top:0;left:0;z-index:100;}
.main{margin-left:228px;min-height:100vh;background:var(--bg);}
.topbar{height:56px;background:var(--bg2);border-bottom:1px solid var(--border);display:flex;align-items:center;padding:0 26px;gap:14px;position:sticky;top:0;z-index:50;}
.page{padding:28px;}
.nav-item{display:flex;align-items:center;gap:10px;padding:9px 12px;border-radius:9px;cursor:pointer;font-size:13px;color:var(--muted);transition:all .15s;margin:0 8px 2px;}
.nav-item:hover{background:var(--bg3);color:var(--text);}
.nav-item.active{background:var(--pd);color:var(--primary);font-weight:600;}
.nav-item.locked{opacity:.3;cursor:not-allowed;pointer-events:none;}
.nav-label{flex:1;}
.card{background:var(--bg2);border:1px solid var(--border);border-radius:var(--r);padding:20px;}
.csm{background:var(--bg3);border:1px solid var(--border);border-radius:8px;padding:10px 14px;}
.btn{display:inline-flex;align-items:center;gap:6px;padding:8px 16px;border-radius:8px;font-size:13px;font-weight:500;cursor:pointer;border:none;transition:all .15s;font-family:'DM Sans',sans-serif;}
.bp{background:var(--primary);color:#fff;}.bp:hover{filter:brightness(1.15);}
.bg2b{background:transparent;color:var(--muted);border:1px solid var(--b2);}.bg2b:hover{background:var(--bg3);color:var(--text);}
.bd{background:rgba(239,68,68,.12);color:#ef4444;border:1px solid rgba(239,68,68,.2);}
.bsm{padding:5px 11px;font-size:12px;}.bxs{padding:3px 8px;font-size:11px;}
.btn:disabled{opacity:.35;cursor:not-allowed;}
.badge{display:inline-flex;align-items:center;padding:3px 9px;border-radius:20px;font-size:11px;font-weight:600;}
.input,.select,.textarea{width:100%;padding:9px 12px;background:var(--bg3);border:1px solid var(--b2);border-radius:8px;color:var(--text);font-size:13.5px;font-family:'DM Sans',sans-serif;outline:none;transition:border .15s;}
.input:focus,.select:focus,.textarea:focus{border-color:var(--primary);}
.input:disabled,.select:disabled{opacity:.4;cursor:not-allowed;}
.select option{background:var(--bg3);}
.textarea{resize:vertical;min-height:72px;}
.label{font-size:12px;color:var(--muted);margin-bottom:5px;font-weight:500;}
.field{display:flex;flex-direction:column;}
.g2{display:grid;grid-template-columns:1fr 1fr;gap:14px;}
.g3{display:grid;grid-template-columns:1fr 1fr 1fr;gap:12px;}
.modal-ov{position:fixed;inset:0;background:rgba(0,0,0,.75);z-index:2000;display:flex;align-items:center;justify-content:center;padding:20px;backdrop-filter:blur(6px);}
.modal{background:var(--bg2);border:1px solid var(--b2);border-radius:14px;width:100%;max-width:680px;max-height:92vh;overflow-y:auto;padding:28px;}
.modal-sm{max-width:480px;}.modal-lg{max-width:900px;}
.table{width:100%;border-collapse:collapse;font-size:13.5px;}
.table th{text-align:left;padding:10px 14px;color:var(--muted);font-weight:500;font-size:11px;text-transform:uppercase;letter-spacing:.05em;border-bottom:1px solid var(--border);}
.table td{padding:11px 14px;border-bottom:1px solid var(--border);vertical-align:middle;}
.table tr:hover td{background:rgba(255,255,255,.02);}
.kanban-board{display:flex;gap:12px;overflow-x:auto;padding-bottom:16px;}
.kcol{min-width:210px;width:210px;background:var(--bg2);border:1px solid var(--border);border-radius:10px;display:flex;flex-direction:column;}
.kcol-h{padding:10px 12px;border-bottom:1px solid var(--border);font-size:12px;font-weight:600;display:flex;align-items:center;justify-content:space-between;}
.kcol-b{padding:8px;display:flex;flex-direction:column;gap:7px;flex:1;min-height:60px;}
.kcard{background:var(--bg3);border:1px solid var(--border);border-radius:8px;padding:10px;cursor:pointer;transition:all .15s;}
.kcard:hover{background:var(--bg4);transform:translateY(-1px);}
.avatar{display:inline-flex;align-items:center;justify-content:center;border-radius:50%;font-weight:700;color:#fff;flex-shrink:0;}
.tab{padding:8px 16px;font-size:13px;cursor:pointer;border-bottom:2px solid transparent;color:var(--muted);transition:all .15s;background:none;border-top:none;border-left:none;border-right:none;font-family:'DM Sans',sans-serif;white-space:nowrap;}
.tab.active{color:var(--primary);border-bottom-color:var(--primary);}
.pbar{height:4px;background:var(--bg4);border-radius:4px;overflow:hidden;}
.pfill{height:100%;border-radius:4px;transition:width .3s;}
.toast{position:fixed;bottom:28px;right:28px;background:var(--bg3);border:1px solid var(--b2);border-radius:10px;padding:12px 18px;font-size:13.5px;z-index:9999;box-shadow:0 4px 24px rgba(0,0,0,.4);animation:si .2s ease;}
@keyframes si{from{opacity:0;transform:translateY(10px)}to{opacity:1;transform:translateY(0)}}
.sav{width:7px;height:7px;border-radius:50%;background:#4ade80;animation:pulse 1.5s infinite;}
@keyframes pulse{0%,100%{opacity:1}50%{opacity:.3}}
.scrollbar{scrollbar-width:thin;scrollbar-color:var(--bg4) transparent;}
.scrollbar::-webkit-scrollbar{width:5px;height:5px;}
.scrollbar::-webkit-scrollbar-thumb{background:var(--bg4);border-radius:4px;}
.login-wrap{min-height:100vh;display:flex;align-items:center;justify-content:center;background:var(--bg);}
.login-card{background:var(--bg2);border:1px solid var(--b2);border-radius:18px;width:100%;max-width:380px;padding:36px;margin:20px;}
.sdot{width:8px;height:8px;border-radius:50%;display:inline-block;flex-shrink:0;}
.ucard{background:var(--bg2);border:1px solid var(--border);border-radius:12px;padding:18px;transition:border .15s;}
.ucard:hover{border-color:var(--b2);}
.nav-section{font-size:10px;color:var(--muted);padding:10px 20px 4px;text-transform:uppercase;letter-spacing:.08em;}
.cl-logo{width:40px;height:40px;border-radius:8px;object-fit:contain;background:var(--bg3);border:1px solid var(--border);}
.cl-logo-ph{width:40px;height:40px;border-radius:8px;background:var(--bg3);border:1px solid var(--border);display:flex;align-items:center;justify-content:center;font-size:16px;font-weight:700;color:var(--muted);}
@keyframes spin{from{transform:rotate(0)}to{transform:rotate(360deg)}}
</style>
</head>
<body>
<div id="root"></div>
<script type="text/babel">
const {useState,useEffect,useRef}=React;

// ── LOCAL STORAGE ────────────────────────────────────────────────────────────
function lsGet(k){try{const v=localStorage.getItem(k);return v?JSON.parse(v):null;}catch{return null;}}
function lsSet(k,v){try{localStorage.setItem(k,JSON.stringify(v));}catch(e){console.error("lsSet",k,e);}}

// ── DEFAULTS ─────────────────────────────────────────────────────────────────
const MODULOS=[
  {id:"dashboard",label:"Dashboard",icon:"dashboard"},
  {id:"vagas",label:"Vagas",icon:"vagas"},
  {id:"kanban",label:"Kanban",icon:"kanban"},
  {id:"candidatos",label:"Candidatos",icon:"candidatos"},
  {id:"clientes",label:"Clientes",icon:"clientes"},
  {id:"relatorios",label:"Relatórios",icon:"relatorios"},
  {id:"config",label:"Configurações",icon:"config"},
  {id:"usuarios",label:"Usuários",icon:"usuarios"},
];
const NIVEIS=[
  {id:"none",label:"Sem acesso",color:"#64748b"},
  {id:"view",label:"Visualizar",color:"#3b82f6"},
  {id:"edit",label:"Criar/Editar",color:"#10b981"},
  {id:"full",label:"Acesso total",color:"#8b5cf6"},
];
const PERFIS_DEFAULT={
  administrador:{label:"Administrador",cor:"#8b5cf6",perms:{dashboard:"full",vagas:"full",kanban:"full",candidatos:"full",clientes:"full",relatorios:"full",config:"full",usuarios:"full"}},
  gestor:{label:"Gestor",cor:"#3b82f6",perms:{dashboard:"view",vagas:"edit",kanban:"edit",candidatos:"edit",clientes:"edit",relatorios:"view",config:"none",usuarios:"none"}},
  consultor:{label:"Consultor",cor:"#f59e0b",perms:{dashboard:"view",vagas:"edit",kanban:"edit",candidatos:"edit",clientes:"view",relatorios:"none",config:"none",usuarios:"none"}},
  visualizador:{label:"Visualizador",cor:"#64748b",perms:{dashboard:"view",vagas:"view",kanban:"view",candidatos:"view",clientes:"view",relatorios:"none",config:"none",usuarios:"none"}},
};
const DEFAULT_CFG={
  empresa:"PPT Consultoria",slogan:"Recrutamento & Seleção",logoLetras:"PPT",
  corPrimaria:"#3b82f6",corSecundaria:"#4ade80",corTerciaria:"#f59e0b",
  perfis:PERFIS_DEFAULT,
  kanbanColunas:["Nova vaga","Alinhamento","Divulgação","Triagem","Enviados ao cliente","Entrevista cliente","Finalistas","Proposta","Fechada","Congelada","Cancelada"],
  camposVaga:[
    {id:"f1",label:"Título",tipo:"text",obrigatorio:true,fixo:true},
    {id:"f4",label:"Cidade",tipo:"text",obrigatorio:false,fixo:false},
    {id:"f5",label:"Regime",tipo:"select",obrigatorio:false,fixo:false,opcoes:["CLT","PJ","Estágio","Temporário"]},
    {id:"f6",label:"Remuneração",tipo:"number",obrigatorio:false,fixo:false},
    {id:"f8",label:"Descrição",tipo:"textarea",obrigatorio:false,fixo:false},
  ],
  camposCandidato:[
    {id:"c1",label:"Nome",tipo:"text",obrigatorio:true,fixo:true},
    {id:"c2",label:"Email",tipo:"email",obrigatorio:false,fixo:true},
    {id:"c3",label:"Telefone",tipo:"text",obrigatorio:false,fixo:false},
    {id:"c4",label:"Cidade",tipo:"text",obrigatorio:false,fixo:false},
    {id:"c5",label:"Cargo atual",tipo:"text",obrigatorio:false,fixo:false},
    {id:"c6",label:"Pretensão salarial",tipo:"number",obrigatorio:false,fixo:false},
  ],
};
const SEED_USERS=[
  {id:"u1",nome:"Ana Paula",email:"ana@empresa.com",senha:"admin123",perfilId:"administrador",ativo:true,cor:"#8b5cf6",avatar:"AP",cargo:"Diretora"},
  {id:"u2",nome:"Carlos Mendes",email:"carlos@empresa.com",senha:"carlos123",perfilId:"consultor",ativo:true,cor:"#f59e0b",avatar:"CM",cargo:"Consultor Sr."},
  {id:"u3",nome:"Beatriz Lima",email:"bia@empresa.com",senha:"bia123",perfilId:"gestor",ativo:true,cor:"#3b82f6",avatar:"BL",cargo:"Gestora"},
];
const CORES=["#8b5cf6","#3b82f6","#ec4899","#ef4444","#f97316","#f59e0b","#10b981","#06b6d4","#6366f1","#64748b"];

// ── ICONS ────────────────────────────────────────────────────────────────────
function Icon({name,size=18,color="currentColor"}){
  const s={width:size,height:size,display:"inline-block",flexShrink:0};
  const icons={
    dashboard:<svg style={s} viewBox="0 0 24 24" fill="none" stroke={color} strokeWidth="1.8" strokeLinecap="round" strokeLinejoin="round"><rect x="3" y="3" width="7" height="7" rx="1.5"/><rect x="14" y="3" width="7" height="7" rx="1.5"/><rect x="3" y="14" width="7" height="7" rx="1.5"/><rect x="14" y="14" width="7" height="7" rx="1.5"/></svg>,
    vagas:<svg style={s} viewBox="0 0 24 24" fill="none" stroke={color} strokeWidth="1.8" strokeLinecap="round" strokeLinejoin="round"><rect x="2" y="7" width="20" height="14" rx="2"/><path d="M16 7V5a2 2 0 0 0-2-2h-4a2 2 0 0 0-2 2v2"/><line x1="12" y1="12" x2="12" y2="16"/><line x1="10" y1="14" x2="14" y2="14"/></svg>,
    kanban:<svg style={s} viewBox="0 0 24 24" fill="none" stroke={color} strokeWidth="1.8" strokeLinecap="round" strokeLinejoin="round"><rect x="3" y="3" width="5" height="18" rx="1.5"/><rect x="10" y="3" width="5" height="12" rx="1.5"/><rect x="17" y="3" width="5" height="15" rx="1.5"/></svg>,
    candidatos:<svg style={s} viewBox="0 0 24 24" fill="none" stroke={color} strokeWidth="1.8" strokeLinecap="round" strokeLinejoin="round"><circle cx="9" cy="7" r="4"/><path d="M2 21v-2a4 4 0 0 1 4-4h6a4 4 0 0 1 4 4v2"/><path d="M19 8l2 2 4-4" strokeWidth="2"/></svg>,
    clientes:<svg style={s} viewBox="0 0 24 24" fill="none" stroke={color} strokeWidth="1.8" strokeLinecap="round" strokeLinejoin="round"><path d="M3 21V7a2 2 0 0 1 2-2h14a2 2 0 0 1 2 2v14"/><path d="M3 7l9-4 9 4"/><rect x="9" y="13" width="6" height="8"/><rect x="6" y="10" width="3" height="3"/><rect x="15" y="10" width="3" height="3"/></svg>,
    relatorios:<svg style={s} viewBox="0 0 24 24" fill="none" stroke={color} strokeWidth="1.8" strokeLinecap="round" strokeLinejoin="round"><path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z"/><polyline points="14 2 14 8 20 8"/><line x1="8" y1="13" x2="16" y2="13"/><line x1="8" y1="17" x2="13" y2="17"/></svg>,
    config:<svg style={s} viewBox="0 0 24 24" fill="none" stroke={color} strokeWidth="1.8" strokeLinecap="round" strokeLinejoin="round"><circle cx="12" cy="12" r="3"/><path d="M19.4 15a1.65 1.65 0 0 0 .33 1.82l.06.06a2 2 0 0 1-2.83 2.83l-.06-.06a1.65 1.65 0 0 0-1.82-.33 1.65 1.65 0 0 0-1 1.51V21a2 2 0 0 1-4 0v-.09A1.65 1.65 0 0 0 9 19.4a1.65 1.65 0 0 0-1.82.33l-.06.06a2 2 0 0 1-2.83-2.83l.06-.06A1.65 1.65 0 0 0 4.68 15a1.65 1.65 0 0 0-1.51-1H3a2 2 0 0 1 0-4h.09A1.65 1.65 0 0 0 4.6 9a1.65 1.65 0 0 0-.33-1.82l-.06-.06a2 2 0 0 1 2.83-2.83l.06.06A1.65 1.65 0 0 0 9 4.68a1.65 1.65 0 0 0 1-1.51V3a2 2 0 0 1 4 0v.09a1.65 1.65 0 0 0 1 1.51 1.65 1.65 0 0 0 1.82-.33l.06-.06a2 2 0 0 1 2.83 2.83l-.06.06A1.65 1.65 0 0 0 19.4 9a1.65 1.65 0 0 0 1.51 1H21a2 2 0 0 1 0 4h-.09a1.65 1.65 0 0 0-1.51 1z"/></svg>,
    usuarios:<svg style={s} viewBox="0 0 24 24" fill="none" stroke={color} strokeWidth="1.8" strokeLinecap="round" strokeLinejoin="round"><circle cx="9" cy="7" r="4"/><path d="M2 21v-2a4 4 0 0 1 4-4h6a4 4 0 0 1 4 4v2"/><circle cx="19" cy="7" r="2"/><path d="M22 21v-1a3 3 0 0 0-2-2.83"/></svg>,
    logout:<svg style={s} viewBox="0 0 24 24" fill="none" stroke={color} strokeWidth="1.8" strokeLinecap="round" strokeLinejoin="round"><path d="M9 21H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h4"/><polyline points="16 17 21 12 16 7"/><line x1="21" y1="12" x2="9" y2="12"/></svg>,
    lock:<svg style={s} viewBox="0 0 24 24" fill="none" stroke={color} strokeWidth="1.8" strokeLinecap="round" strokeLinejoin="round"><rect x="3" y="11" width="18" height="11" rx="2"/><path d="M7 11V7a5 5 0 0 1 10 0v4"/></svg>,
    eye:<svg style={s} viewBox="0 0 24 24" fill="none" stroke={color} strokeWidth="1.8" strokeLinecap="round" strokeLinejoin="round"><path d="M1 12s4-8 11-8 11 8 11 8-4 8-11 8-11-8-11-8z"/><circle cx="12" cy="12" r="3"/></svg>,
    plus:<svg style={s} viewBox="0 0 24 24" fill="none" stroke={color} strokeWidth="2" strokeLinecap="round"><line x1="12" y1="5" x2="12" y2="19"/><line x1="5" y1="12" x2="19" y2="12"/></svg>,
    edit:<svg style={s} viewBox="0 0 24 24" fill="none" stroke={color} strokeWidth="1.8" strokeLinecap="round" strokeLinejoin="round"><path d="M11 4H4a2 2 0 0 0-2 2v14a2 2 0 0 0 2 2h14a2 2 0 0 0 2-2v-7"/><path d="M18.5 2.5a2.121 2.121 0 0 1 3 3L12 15l-4 1 1-4 9.5-9.5z"/></svg>,
    trash:<svg style={s} viewBox="0 0 24 24" fill="none" stroke={color} strokeWidth="1.8" strokeLinecap="round" strokeLinejoin="round"><polyline points="3 6 5 6 21 6"/><path d="M19 6l-1 14a2 2 0 0 1-2 2H8a2 2 0 0 1-2-2L5 6"/><path d="M10 11v6"/><path d="M14 11v6"/><path d="M9 6V4a1 1 0 0 1 1-1h4a1 1 0 0 1 1 1v2"/></svg>,
    search:<svg style={s} viewBox="0 0 24 24" fill="none" stroke={color} strokeWidth="1.8" strokeLinecap="round" strokeLinejoin="round"><circle cx="11" cy="11" r="8"/><line x1="21" y1="21" x2="16.65" y2="16.65"/></svg>,
    calendar:<svg style={s} viewBox="0 0 24 24" fill="none" stroke={color} strokeWidth="1.8" strokeLinecap="round" strokeLinejoin="round"><rect x="3" y="4" width="18" height="18" rx="2"/><line x1="16" y1="2" x2="16" y2="6"/><line x1="8" y1="2" x2="8" y2="6"/><line x1="3" y1="10" x2="21" y2="10"/></svg>,
    image:<svg style={s} viewBox="0 0 24 24" fill="none" stroke={color} strokeWidth="1.8" strokeLinecap="round" strokeLinejoin="round"><rect x="3" y="3" width="18" height="18" rx="2"/><circle cx="8.5" cy="8.5" r="1.5"/><polyline points="21 15 16 10 5 21"/></svg>,
    warning:<svg style={s} viewBox="0 0 24 24" fill="none" stroke={color} strokeWidth="1.8" strokeLinecap="round" strokeLinejoin="round"><path d="M10.29 3.86L1.82 18a2 2 0 0 0 1.71 3h16.94a2 2 0 0 0 1.71-3L13.71 3.86a2 2 0 0 0-3.42 0z"/><line x1="12" y1="9" x2="12" y2="13"/><line x1="12" y1="17" x2="12.01" y2="17"/></svg>,
    check:<svg style={s} viewBox="0 0 24 24" fill="none" stroke={color} strokeWidth="2.5" strokeLinecap="round" strokeLinejoin="round"><polyline points="20 6 9 17 4 12"/></svg>,
  };
  return icons[name]||null;
}

// ── HELPERS ───────────────────────────────────────────────────────────────────
const hashStr=s=>{let h=0;for(let c of s)h=(h*31+c.charCodeAt(0))>>>0;return h.toString(36);};
function Av({u,size=32}){return <div className="avatar" style={{width:size,height:size,background:u?.cor||"#3b82f6",fontSize:size*.36}}>{u?.avatar||"??"}</div>;}
function Bdg({children,color="#3b82f6"}){return <span className="badge" style={{background:color+"22",color}}>{children}</span>;}
function PBar({value,color}){return <div className="pbar"><div className="pfill" style={{width:value+"%",background:color||"var(--primary)"}}/></div>;}
function Toast({msg,onClose}){useEffect(()=>{const t=setTimeout(onClose,3000);return()=>clearTimeout(t);},[]);return <div className="toast">{msg}</div>;}
function Modal({title,onClose,children,size=""}){
  return <div className="modal-ov" onClick={e=>e.target===e.currentTarget&&onClose()}>
    <div className={"modal scrollbar "+size}>
      <div style={{display:"flex",alignItems:"center",justifyContent:"space-between",marginBottom:20}}>
        <div style={{fontSize:16,fontWeight:700}}>{title}</div>
        <button className="btn bg2b bsm" onClick={onClose}>✕</button>
      </div>
      {children}
    </div>
  </div>;
}
function Logo({cfg,size="md"}){
  const h=size==="sm"?36:size==="lg"?56:44;
  if(cfg?.logoImg)return <img src={cfg.logoImg} alt="Logo" style={{height:h,maxWidth:"100%",objectFit:"contain"}}/>;
  const s=size==="sm"?.52:size==="lg"?1.25:1;
  return <svg width={220*s*.42} height={80*s*.42} viewBox="0 0 220 80" xmlns="http://www.w3.org/2000/svg">
    <circle cx="18" cy="10" r="7" fill={cfg?.corPrimaria||"#3b82f6"}/>
    <path d="M6 32 Q6 20 18 20 Q30 20 30 32 Z" fill={cfg?.corPrimaria||"#3b82f6"}/>
    <circle cx="42" cy="10" r="7" fill={cfg?.corSecundaria||"#4ade80"}/>
    <path d="M30 32 Q30 20 42 20 Q54 20 54 32 Z" fill={cfg?.corSecundaria||"#4ade80"}/>
    <circle cx="18" cy="52" r="7" fill={cfg?.corTerciaria||"#f59e0b"}/>
    <path d="M6 74 Q6 62 18 62 Q30 62 30 74 Z" fill={cfg?.corTerciaria||"#f59e0b"}/>
    <rect x="33" y="48" width="18" height="18" rx="3" fill="#1e2d42"/>
    <polygon points="51,48 51,66 33,66" fill="#1e2d42"/>
    <text x="68" y="58" fontFamily="'DM Sans',sans-serif" fontWeight="800" fontSize="44" fill="#e2e8f0" letterSpacing="-1">{cfg?.logoLetras||"PPT"}</text>
  </svg>;
}

function permLevel(user,cfg,mod){if(!user)return"none";const p=cfg.perfis[user.perfilId];if(!p)return"none";return p.perms[mod]||"none";}
function canView(user,cfg,mod){return permLevel(user,cfg,mod)!=="none";}
function isAdm(user,cfg){return user?.perfilId==="administrador"||permLevel(user,cfg,"usuarios")==="full";}

// ── LOGIN ────────────────────────────────────────────────────────────────────
function LoginPage({cfg,users,onLogin}){
  const [email,setEmail]=useState("");const [senha,setSenha]=useState("");const [show,setShow]=useState(false);
  const go=()=>{const u=users.find(x=>x.email===email.trim().toLowerCase()&&hashStr(x.senha)===hashStr(senha)&&x.ativo);if(u)onLogin(u);else alert("E-mail ou senha incorretos.");};
  return(
    <div className="login-wrap">
      <div className="login-card">
        <div style={{textAlign:"center",marginBottom:28}}><Logo cfg={cfg} size="lg"/><div style={{fontSize:13,color:"var(--muted)",marginTop:8}}>{cfg.slogan}</div></div>
        <div style={{display:"flex",flexDirection:"column",gap:14}}>
          <div className="field"><div className="label">E-mail</div><input className="input" type="email" value={email} onChange={e=>setEmail(e.target.value)} placeholder="seu@email.com" onKeyDown={e=>e.key==="Enter"&&go()}/></div>
          <div className="field"><div className="label">Senha</div>
            <div style={{position:"relative"}}>
              <input className="input" type={show?"text":"password"} value={senha} onChange={e=>setSenha(e.target.value)} onKeyDown={e=>e.key==="Enter"&&go()} style={{paddingRight:42}}/>
              <span onClick={()=>setShow(p=>!p)} style={{position:"absolute",right:12,top:"50%",transform:"translateY(-50%)",cursor:"pointer",color:"var(--muted)"}}><Icon name={show?"lock":"eye"} size={16}/></span>
            </div>
          </div>
          <button className="btn bp" style={{width:"100%",justifyContent:"center",padding:12,marginTop:4}} onClick={go}>Entrar</button>
        </div>
        <div style={{textAlign:"center",fontSize:11,color:"var(--muted)",marginTop:20}}>{cfg.empresa} · Sistema interno</div>
      </div>
    </div>
  );
}

// ── DASHBOARD ────────────────────────────────────────────────────────────────
function Dashboard({vagas,candidatos,clientes,users,cfg}){
  const abertas=vagas.filter(v=>!["Fechada","Cancelada","Congelada"].includes(v.status));
  const atrasadas=vagas.filter(v=>!["Fechada","Cancelada"].includes(v.status)&&v.prazoFecha&&new Date(v.prazoFecha)<new Date());
  return(
    <div className="page">
      <div style={{marginBottom:24}}><div style={{fontSize:17,fontWeight:700}}>Dashboard</div><div style={{fontSize:13,color:"var(--muted)",marginTop:2}}>{cfg.empresa}</div></div>
      {atrasadas.length>0&&<div style={{background:"rgba(239,68,68,.08)",border:"1px solid rgba(239,68,68,.25)",borderRadius:10,padding:"12px 16px",display:"flex",gap:12,alignItems:"center",marginBottom:20}}>
        <Icon name="warning" color="#ef4444" size={20}/><div><div style={{fontSize:13,fontWeight:600,color:"#ef4444"}}>{atrasadas.length} vaga{atrasadas.length>1?"s":""} com prazo vencido</div>
        <div style={{fontSize:12,color:"var(--muted)"}}>{atrasadas.map(v=>v.f1||"sem título").join(", ")}</div></div>
      </div>}
      <div style={{display:"grid",gridTemplateColumns:"repeat(4,1fr)",gap:14,marginBottom:24}}>
        {[{l:"Vagas abertas",v:abertas.length,c:cfg.corPrimaria},{l:"Prazo vencido",v:atrasadas.length,c:"#ef4444"},{l:"Fechadas",v:vagas.filter(v=>v.status==="Fechada").length,c:cfg.corSecundaria},{l:"Candidatos",v:candidatos.length,c:cfg.corTerciaria}].map(s=>(
          <div key={s.l} className="card"><div style={{fontSize:32,fontWeight:700,color:s.c,fontFamily:"DM Mono"}}>{s.v}</div><div style={{fontSize:12,color:"var(--muted)",marginTop:4}}>{s.l}</div></div>
        ))}
      </div>
      <div style={{display:"grid",gridTemplateColumns:"1fr 1fr",gap:16}}>
        <div className="card">
          <div style={{fontSize:13,fontWeight:600,marginBottom:14}}>Vagas por status</div>
          {cfg.kanbanColunas.filter(col=>vagas.some(v=>v.status===col)).map((col,i)=>{
            const c=vagas.filter(v=>v.status===col).length;const cl=`hsl(${i*28},65%,55%)`;
            return <div key={col} style={{marginBottom:10}}><div style={{display:"flex",justifyContent:"space-between",fontSize:12,marginBottom:4}}><span style={{color:cl}}>{col}</span><span style={{color:"var(--muted)"}}>{c}</span></div><PBar value={vagas.length?Math.round(c/vagas.length*100):0} color={cl}/></div>;
          })}
          {vagas.length===0&&<div style={{color:"var(--muted)",fontSize:13,textAlign:"center",padding:20}}>Sem vagas</div>}
        </div>
        <div className="card">
          <div style={{fontSize:13,fontWeight:600,marginBottom:14}}>Equipe</div>
          {users.filter(u=>u.ativo).map(u=>{
            const t=vagas.filter(v=>v.f3===u.id).length;
            return <div key={u.id} style={{display:"flex",alignItems:"center",gap:12,marginBottom:12}}>
              <Av u={u} size={32}/><div style={{flex:1}}><div style={{fontSize:13,fontWeight:500}}>{u.nome}</div><Bdg color={cfg.perfis[u.perfilId]?.cor||"#3b82f6"}>{cfg.perfis[u.perfilId]?.label||u.perfilId}</Bdg></div>
              <div style={{fontSize:22,fontWeight:700,fontFamily:"DM Mono",color:cfg.corPrimaria}}>{t}</div>
            </div>;
          })}
        </div>
      </div>
    </div>
  );
}

// ── VAGAS ────────────────────────────────────────────────────────────────────
function Vagas({vagas,setVagas,clientes,users,cfg,toast,readonly}){
  const [modal,setModal]=useState(null);
  const [form,setForm]=useState({});
  const [search,setSearch]=useState("");
  const [fStatus,setFStatus]=useState("");
  const [aiLoading,setAiLoading]=useState(false);
  const [aiArquivo,setAiArquivo]=useState(null);
  const [aiPreview,setAiPreview]=useState(null);
  const [aiPreencheu,setAiPreencheu]=useState(false);

  const filtered=vagas.filter(v=>(!search||Object.values(v).some(x=>String(x).toLowerCase().includes(search.toLowerCase())))&&(!fStatus||v.status===fStatus));
  const isAtras=v=>v.prazoFecha&&new Date(v.prazoFecha)<new Date()&&!["Fechada","Cancelada"].includes(v.status);
  const diasRestantes=v=>{if(!v.prazoFecha)return null;return Math.ceil((new Date(v.prazoFecha)-new Date())/86400000);};
  const diasJanela=form.dataAbertura&&form.prazoFecha?Math.ceil((new Date(form.prazoFecha)-new Date(form.dataAbertura))/86400000):null;

  const open=v=>{
    setForm(v?{...v}:{status:cfg.kanbanColunas[0],f2:"",f3:"",dataAbertura:new Date().toISOString().slice(0,10)});
    setAiArquivo(null);setAiPreview(null);setAiPreencheu(false);setAiLoading(false);
    setModal(v||"novo");
  };
  const save=()=>{
    if(!form.f1?.trim())return toast("⚠ Título obrigatório");
    const e={...form,id:form.id||"v"+Date.now()};
    setVagas(p=>p.some(v=>v.id===e.id)?p.map(v=>v.id===e.id?e:v):[...p,e]);
    setModal(null);toast("✓ Vaga salva");
  };
  const del=id=>{if(confirm("Excluir vaga?"))setVagas(p=>p.filter(v=>v.id!==id));toast("🗑 Excluída");};

  const onAnexo=e=>{
    const file=e.target.files[0];if(!file)return;
    if(file.size>10*1024*1024)return toast("⚠ Arquivo muito grande (máx 10MB)");
    if(file.type.startsWith("image/")){const url=URL.createObjectURL(file);setAiPreview({url,tipo:"imagem"});}
    else{setAiPreview({url:null,tipo:"pdf",nome:file.name});}
    setAiArquivo(file);
  };

  const lerFormulario=async()=>{
    if(!aiArquivo)return;
    setAiLoading(true);toast("🔍 Analisando formulário com IA...");
    try{
      const camposDesc=cfg.camposVaga.map(c=>`"${c.id}" (${c.label}${c.tipo==="select"?`, opções: ${(c.opcoes||[]).join("/")}`:""})` ).join(", ");
      const clientesDesc=clientes.map(c=>`id="${c.id}" nome="${c.nome}"`).join(", ")||"nenhum";
      const usersDesc=users.map(u=>`id="${u.id}" nome="${u.nome}"`).join(", ")||"nenhum";
      const prompt=`Analise este formulário e extraia dados de vaga. Retorne APENAS JSON válido com: "f1" (título), "f2" (id cliente de: ${clientesDesc}), "f3" (id recrutador de: ${usersDesc}), "status" (uma de: ${cfg.kanbanColunas.join(",")}), "dataAbertura" (YYYY-MM-DD), "prazoFecha" (YYYY-MM-DD), campos: ${camposDesc}. Use "" para não encontrados.`;
      const b64=await new Promise((res,rej)=>{const r=new FileReader();r.onload=ev=>res(ev.target.result.split(",")[1]);r.onerror=rej;r.readAsDataURL(aiArquivo);});
      const contentBlock=aiArquivo.type==="application/pdf"
        ?{type:"document",source:{type:"base64",media_type:"application/pdf",data:b64}}
        :{type:"image",source:{type:"base64",media_type:aiArquivo.type,data:b64}};
      const res=await fetch("https://api.anthropic.com/v1/messages",{method:"POST",headers:{"Content-Type":"application/json"},body:JSON.stringify({model:"claude-sonnet-4-20250514",max_tokens:1000,messages:[{role:"user",content:[contentBlock,{type:"text",text:prompt}]}]})});
      const data=await res.json();
      const txt=data.content?.find(b=>b.type==="text")?.text||"{}";
      const dados=JSON.parse(txt.replace(/```json?|```/g,"").trim());
      if(dados.f1||dados.f4){setForm(p=>({...p,...dados}));setAiPreencheu(true);toast("✓ Campos preenchidos!");}
      else toast("⚠ Não foi possível extrair dados. Preencha manualmente.");
    }catch(err){toast("⚠ Erro: "+err.message);}
    setAiLoading(false);
  };

  return(
    <div className="page">
      <div style={{display:"flex",alignItems:"center",justifyContent:"space-between",marginBottom:22}}>
        <div><div style={{fontSize:17,fontWeight:700}}>Vagas</div><div style={{fontSize:13,color:"var(--muted)",marginTop:2}}>{vagas.length} vagas cadastradas</div></div>
        {!readonly&&<button className="btn bp" onClick={()=>open(null)}><Icon name="plus" size={14} color="#fff"/>Nova vaga</button>}
      </div>
      <div style={{display:"flex",gap:10,marginBottom:18,flexWrap:"wrap"}}>
        <div style={{position:"relative"}}><span style={{position:"absolute",left:10,top:"50%",transform:"translateY(-50%)"}}><Icon name="search" size={14} color="var(--muted)"/></span><input className="input" style={{width:220,paddingLeft:34}} placeholder="Buscar..." value={search} onChange={e=>setSearch(e.target.value)}/></div>
        <select className="select" style={{width:"auto"}} value={fStatus} onChange={e=>setFStatus(e.target.value)}><option value="">Todos os status</option>{cfg.kanbanColunas.map(s=><option key={s}>{s}</option>)}</select>
      </div>
      <div className="card" style={{padding:0,overflow:"hidden"}}>
        <table className="table"><thead><tr><th>Título</th><th>Cliente</th><th>Responsável</th><th>Status</th><th>Abertura</th><th>Prazo</th>{!readonly&&<th></th>}</tr></thead>
          <tbody>{filtered.map(v=>{
            const cl=clientes.find(c=>c.id===v.f2)||{};const u=users.find(u=>u.id===v.f3)||{};const dias=diasRestantes(v);
            return <tr key={v.id}>
              <td><div style={{fontWeight:500}}>{v.f1||"(sem título)"}</div>{isAtras(v)&&<div style={{display:"flex",alignItems:"center",gap:4,marginTop:2}}><Icon name="warning" size={12} color="#ef4444"/><span style={{fontSize:11,color:"#ef4444"}}>Prazo vencido</span></div>}</td>
              <td><div style={{display:"flex",alignItems:"center",gap:8}}>{cl.logo?<img src={cl.logo} alt="" style={{width:22,height:22,borderRadius:4,objectFit:"contain"}}/>:<div style={{width:22,height:22,borderRadius:4,background:"var(--bg3)",display:"flex",alignItems:"center",justifyContent:"center",fontSize:10,fontWeight:700,color:"var(--muted)"}}>{(cl.nome||"?")[0]}</div>}<span style={{color:"var(--muted)",fontSize:13}}>{cl.nome||"—"}</span></div></td>
              <td><div style={{display:"flex",alignItems:"center",gap:6}}>{u.id&&<Av u={u} size={22}/>}<span style={{fontSize:12}}>{u.nome||"—"}</span></div></td>
              <td><Bdg color={`hsl(${cfg.kanbanColunas.indexOf(v.status)*28},65%,55%)`}>{v.status}</Bdg></td>
              <td style={{fontSize:12,color:"var(--muted)"}}>{v.dataAbertura?new Date(v.dataAbertura+"T12:00:00").toLocaleDateString("pt-BR"):"—"}</td>
              <td style={{fontSize:12,color:isAtras(v)?"#ef4444":dias!==null&&dias<=3?"#f59e0b":"var(--muted)"}}>{dias===null?"—":isAtras(v)?`${-dias}d atraso`:`${dias}d`}</td>
              {!readonly&&<td><div style={{display:"flex",gap:4}}><button className="btn bg2b bsm" onClick={()=>open(v)}><Icon name="edit" size={12}/></button><button className="btn bd bsm" onClick={()=>del(v.id)}><Icon name="trash" size={12}/></button></div></td>}
            </tr>;})}
          </tbody>
        </table>
        {filtered.length===0&&<div style={{textAlign:"center",padding:40,color:"var(--muted)"}}>Nenhuma vaga encontrada.</div>}
      </div>

      {modal&&!readonly&&(
        <Modal title={modal==="novo"?"Nova vaga":"Editar vaga"} onClose={()=>setModal(null)} size="modal-lg">
          {/* Banner IA */}
          {aiPreencheu&&<div style={{background:"rgba(74,222,128,.06)",border:"1px solid rgba(74,222,128,.2)",borderRadius:10,padding:"10px 14px",fontSize:12,color:"#4ade80",marginBottom:14,display:"flex",alignItems:"center",justifyContent:"space-between"}}>
            <div style={{display:"flex",alignItems:"center",gap:8}}><Icon name="check" size={14} color="#4ade80"/>IA preencheu os campos — revise e ajuste se necessário</div>
            <button className="btn bxs" style={{background:"transparent",color:"#4ade80",border:"1px solid rgba(74,222,128,.3)"}} onClick={()=>setAiPreencheu(false)}>✕</button>
          </div>}

          {/* Dropzone compacta */}
          <div style={{marginBottom:20}}>
            <div style={{fontSize:12,color:"var(--muted)",marginBottom:8}}>📎 Opcional: suba um formulário de solicitação para preencher automaticamente</div>
            <label style={{display:"flex",alignItems:"center",gap:12,padding:"12px 14px",background:"var(--bg3)",border:`1.5px dashed ${aiArquivo?"var(--primary)":"var(--b2)"}`,borderRadius:10,cursor:"pointer",transition:"all .2s"}}>
              {aiPreview?.tipo==="imagem"?<img src={aiPreview.url} alt="" style={{height:40,width:40,borderRadius:6,objectFit:"contain",flexShrink:0}}/>
               :aiPreview?.tipo==="pdf"?<div style={{fontSize:28,lineHeight:1,flexShrink:0}}>📄</div>
               :<div style={{fontSize:24,lineHeight:1,flexShrink:0}}>📁</div>}
              <div style={{flex:1,minWidth:0}}>
                {aiArquivo?<><div style={{fontSize:13,fontWeight:500,overflow:"hidden",textOverflow:"ellipsis",whiteSpace:"nowrap"}}>{aiArquivo.name}</div><div style={{fontSize:11,color:"var(--muted)"}}>{(aiArquivo.size/1024).toFixed(0)}KB</div></>
                :<><div style={{fontSize:13,color:"var(--muted)"}}>Clique para selecionar imagem ou PDF</div><div style={{fontSize:11,color:"var(--muted)"}}>JPG, PNG, WEBP, PDF · máx 10MB</div></>}
              </div>
              {aiArquivo&&<button className="btn bg2b bxs" onClick={e=>{e.preventDefault();setAiArquivo(null);setAiPreview(null);setAiPreencheu(false);}}>Remover</button>}
              {aiArquivo&&!aiLoading&&<button className="btn bp bsm" onClick={e=>{e.preventDefault();lerFormulario();}}>🤖 Ler</button>}
              {aiLoading&&<div style={{display:"flex",alignItems:"center",gap:6,fontSize:12,color:"var(--muted)",flexShrink:0}}><span style={{animation:"spin 1s linear infinite",display:"inline-block"}}>⟳</span>Analisando...</div>}
              <input type="file" accept="image/jpeg,image/png,image/webp,image/gif,application/pdf" style={{display:"none"}} onChange={onAnexo}/>
            </label>
          </div>

          {/* Formulário manual — sempre visível */}
          <div style={{display:"flex",flexDirection:"column",gap:14}}>
            <div className="field"><div className="label">Título da vaga *</div><input className="input" value={form.f1||""} onChange={e=>setForm(p=>({...p,f1:e.target.value}))}/></div>
            <div className="g2">
              <div className="field"><div className="label">Cliente</div><select className="select" value={form.f2||""} onChange={e=>setForm(p=>({...p,f2:e.target.value}))}><option value="">Selecionar...</option>{clientes.map(c=><option key={c.id} value={c.id}>{c.nome}</option>)}</select></div>
              <div className="field"><div className="label">Responsável</div><select className="select" value={form.f3||""} onChange={e=>setForm(p=>({...p,f3:e.target.value}))}><option value="">Selecionar...</option>{users.map(u=><option key={u.id} value={u.id}>{u.nome}</option>)}</select></div>
            </div>
            <div className="field"><div className="label">Status</div><select className="select" value={form.status||cfg.kanbanColunas[0]} onChange={e=>setForm(p=>({...p,status:e.target.value}))}>{cfg.kanbanColunas.map(s=><option key={s}>{s}</option>)}</select></div>
            <div style={{background:"var(--bg3)",borderRadius:10,padding:14}}>
              <div style={{fontSize:12,fontWeight:600,color:"var(--muted)",marginBottom:12,display:"flex",alignItems:"center",gap:6}}><Icon name="calendar" size={14} color="var(--muted)"/>Datas da vaga</div>
              <div className="g2">
                <div className="field"><div className="label">Data de abertura</div><input className="input" type="date" value={form.dataAbertura||""} onChange={e=>setForm(p=>({...p,dataAbertura:e.target.value}))}/></div>
                <div className="field"><div className="label">Prazo de fechamento</div><input className="input" type="date" value={form.prazoFecha||""} onChange={e=>setForm(p=>({...p,prazoFecha:e.target.value}))}/></div>
              </div>
              {diasJanela!==null&&<div style={{fontSize:12,color:diasJanela<0?"#ef4444":diasJanela<=7?"#f59e0b":"var(--muted)",marginTop:10}}>{diasJanela<0?"⚠ Prazo anterior à abertura":diasJanela===0?"Prazo no mesmo dia":` ${diasJanela} dia${diasJanela!==1?"s":""} de janela`}</div>}
            </div>
            {cfg.camposVaga.filter(c=>c.id!=="f1").map(c=>(
              <div key={c.id} className="field"><div className="label">{c.label}{c.obrigatorio&&<span style={{color:"#ef4444",marginLeft:3}}>*</span>}</div>
                {c.tipo==="textarea"?<textarea className="textarea" value={form[c.id]||""} onChange={e=>setForm(p=>({...p,[c.id]:e.target.value}))}/>
                :c.tipo==="select"?<select className="select" value={form[c.id]||""} onChange={e=>setForm(p=>({...p,[c.id]:e.target.value}))}><option value="">—</option>{(c.opcoes||[]).map(o=><option key={o}>{o}</option>)}</select>
                :<input className="input" type={c.tipo} value={form[c.id]||""} onChange={e=>setForm(p=>({...p,[c.id]:e.target.value}))}/>}
              </div>
            ))}
          </div>
          <div style={{display:"flex",gap:10,justifyContent:"flex-end",marginTop:16}}>
            <button className="btn bg2b" onClick={()=>setModal(null)}>Cancelar</button>
            <button className="btn bp" onClick={save}>Salvar vaga</button>
          </div>
        </Modal>
      )}
    </div>
  );
}

// ── KANBAN ───────────────────────────────────────────────────────────────────
function Kanban({vagas,setVagas,clientes,cfg,toast,readonly}){
  const [drag,setDrag]=useState(null);const [ov,setOv]=useState(null);
  return(
    <div className="page">
      <div style={{marginBottom:22}}><div style={{fontSize:17,fontWeight:700}}>Kanban</div><div style={{fontSize:13,color:"var(--muted)",marginTop:2}}>Arraste para mover entre etapas{readonly?" · somente leitura":""}</div></div>
      <div className="kanban-board scrollbar">
        {cfg.kanbanColunas.map((col,i)=>{
          const colV=vagas.filter(v=>v.status===col);const color=`hsl(${i*28},65%,55%)`;
          return(
            <div key={col} className="kcol" onDragOver={e=>{if(!readonly){e.preventDefault();setOv(col);}}} onDragLeave={()=>setOv(null)} onDrop={()=>{if(readonly||!drag)return;setVagas(p=>p.map(v=>v.id===drag?{...v,status:col}:v));toast(`✓ Movida para ${col}`);setDrag(null);setOv(null);}}
              style={{border:ov===col?`2px dashed ${cfg.corPrimaria}`:"1px solid var(--border)",background:ov===col?cfg.corPrimaria+"11":"var(--bg2)"}}>
              <div className="kcol-h"><div style={{display:"flex",gap:6,alignItems:"center"}}><div style={{width:8,height:8,borderRadius:"50%",background:color}}/><span style={{color,fontSize:11}}>{col}</span></div><span style={{background:"var(--bg4)",borderRadius:10,padding:"1px 7px",fontSize:10,color:"var(--muted)"}}>{colV.length}</span></div>
              <div className="kcol-b">{colV.map(v=>(
                <div key={v.id} className="kcard" draggable={!readonly} onDragStart={()=>setDrag(v.id)} onDragEnd={()=>{setDrag(null);setOv(null);}} style={{opacity:drag===v.id?.4:1,borderLeft:`3px solid ${color}`}}>
                  <div style={{fontSize:12,fontWeight:600,marginBottom:4}}>{v.f1||"(sem título)"}</div>
                  <div style={{fontSize:11,color:"var(--muted)"}}>{clientes.find(c=>c.id===v.f2)?.nome||"—"}</div>
                  {v.prazoFecha&&<div style={{fontSize:10,color:new Date(v.prazoFecha)<new Date()?"#ef4444":"var(--muted)",marginTop:4}}>{new Date(v.prazoFecha+"T12:00:00").toLocaleDateString("pt-BR")}</div>}
                </div>
              ))}</div>
            </div>
          );
        })}
      </div>
    </div>
  );
}

// ── CANDIDATOS ───────────────────────────────────────────────────────────────
function Candidatos({candidatos,setCandidatos,vagas,cfg,toast,readonly}){
  const [modal,setModal]=useState(null);const [form,setForm]=useState({});const [search,setSearch]=useState("");
  const filtered=candidatos.filter(c=>!search||Object.values(c).some(x=>String(x).toLowerCase().includes(search.toLowerCase())));
  const open=c=>{setForm(c?{...c}:{status:"Novo"});setModal(c||"novo");};
  const save=()=>{if(!form.c1?.trim())return toast("⚠ Nome obrigatório");const e={...form,id:form.id||"can"+Date.now()};setCandidatos(p=>p.some(c=>c.id===e.id)?p.map(c=>c.id===e.id?e:c):[...p,e]);setModal(null);toast("✓ Candidato salvo");};
  return(
    <div className="page">
      <div style={{display:"flex",alignItems:"center",justifyContent:"space-between",marginBottom:22}}>
        <div><div style={{fontSize:17,fontWeight:700}}>Candidatos</div><div style={{fontSize:13,color:"var(--muted)",marginTop:2}}>{candidatos.length} cadastrados</div></div>
        {!readonly&&<button className="btn bp" onClick={()=>open(null)}><Icon name="plus" size={14} color="#fff"/>Novo candidato</button>}
      </div>
      <div style={{position:"relative",marginBottom:16,display:"inline-block"}}><span style={{position:"absolute",left:10,top:"50%",transform:"translateY(-50%)"}}><Icon name="search" size={14} color="var(--muted)"/></span><input className="input" style={{width:240,paddingLeft:34}} placeholder="Buscar..." value={search} onChange={e=>setSearch(e.target.value)}/></div>
      <div className="card" style={{padding:0,overflow:"hidden"}}>
        <table className="table"><thead><tr><th>Nome</th><th>Email</th><th>Cargo atual</th><th>Status</th>{!readonly&&<th></th>}</tr></thead>
          <tbody>{filtered.map(c=>(
            <tr key={c.id}><td><div style={{display:"flex",alignItems:"center",gap:8}}><Av u={{avatar:(c.c1||"?").split(" ").map(x=>x[0]).join("").slice(0,2),cor:cfg.corPrimaria}} size={28}/><span style={{fontWeight:500}}>{c.c1||"—"}</span></div></td>
              <td style={{color:"var(--muted)",fontSize:13}}>{c.c2||"—"}</td><td style={{color:"var(--muted)",fontSize:13}}>{c.c5||"—"}</td>
              <td><Bdg color={cfg.corPrimaria}>{c.status||"Novo"}</Bdg></td>
              {!readonly&&<td><button className="btn bg2b bsm" onClick={()=>open(c)}><Icon name="edit" size={12}/></button></td>}
            </tr>
          ))}</tbody>
        </table>
        {filtered.length===0&&<div style={{textAlign:"center",padding:40,color:"var(--muted)"}}>Sem candidatos.</div>}
      </div>
      {modal&&!readonly&&(
        <Modal title={modal==="novo"?"Novo candidato":"Editar candidato"} onClose={()=>setModal(null)}>
          <div style={{display:"flex",flexDirection:"column",gap:12}}>
            {cfg.camposCandidato.map(c=>(
              <div key={c.id} className="field"><div className="label">{c.label}{c.obrigatorio&&<span style={{color:"#ef4444",marginLeft:3}}>*</span>}</div>
                <input className="input" type={c.tipo} value={form[c.id]||""} onChange={e=>setForm(p=>({...p,[c.id]:e.target.value}))}/>
              </div>
            ))}
            <div className="field"><div className="label">Status</div><select className="select" value={form.status||"Novo"} onChange={e=>setForm(p=>({...p,status:e.target.value}))}>{["Novo","Triagem","Entrevista","Enviado","Finalista","Contratado","Reprovado"].map(s=><option key={s}>{s}</option>)}</select></div>
            <div className="field"><div className="label">Vaga vinculada</div><select className="select" value={form.vagaId||""} onChange={e=>setForm(p=>({...p,vagaId:e.target.value}))}><option value="">Sem vínculo</option>{vagas.map(v=><option key={v.id} value={v.id}>{v.f1||"sem título"}</option>)}</select></div>
            <div style={{display:"flex",gap:10,justifyContent:"flex-end",marginTop:8}}><button className="btn bg2b" onClick={()=>setModal(null)}>Cancelar</button><button className="btn bp" onClick={save}>Salvar</button></div>
          </div>
        </Modal>
      )}
    </div>
  );
}

// ── CLIENTES ─────────────────────────────────────────────────────────────────
function Clientes({clientes,setClientes,vagas,cfg,toast,readonly}){
  const [modal,setModal]=useState(null);const [form,setForm]=useState({});
  const ff=(k,v)=>setForm(p=>({...p,[k]:v}));
  const save=()=>{if(!form.nome?.trim())return toast("⚠ Nome obrigatório");const e={...form,id:form.id||"cl"+Date.now()};setClientes(p=>p.some(c=>c.id===e.id)?p.map(c=>c.id===e.id?e:c):[...p,e]);setModal(null);toast("✓ Cliente salvo");};
  const del=id=>{if(confirm("Excluir cliente?"))setClientes(p=>p.filter(c=>c.id!==id));toast("🗑 Excluído");};
  const fmtCNPJ=v=>{const d=v.replace(/\D/g,"").slice(0,14);return d.replace(/^(\d{2})(\d{3})(\d{3})(\d{4})(\d{2})$/,"$1.$2.$3/$4-$5")||d;};
  return(
    <div className="page">
      <div style={{display:"flex",alignItems:"center",justifyContent:"space-between",marginBottom:22}}>
        <div><div style={{fontSize:17,fontWeight:700}}>Clientes</div><div style={{fontSize:13,color:"var(--muted)",marginTop:2}}>{clientes.length} clientes</div></div>
        {!readonly&&<button className="btn bp" onClick={()=>{setForm({});setModal("novo");}}><Icon name="plus" size={14} color="#fff"/>Novo cliente</button>}
      </div>
      <div style={{display:"grid",gridTemplateColumns:"repeat(auto-fill,minmax(260px,1fr))",gap:14}}>
        {clientes.map(c=>{
          const cv=vagas.filter(v=>v.f2===c.id);
          return(
            <div key={c.id} className="card">
              <div style={{display:"flex",justifyContent:"space-between",alignItems:"flex-start",marginBottom:12}}>
                <div style={{display:"flex",alignItems:"center",gap:10}}>
                  {c.logo?<img src={c.logo} alt="" className="cl-logo"/>:<div className="cl-logo-ph">{(c.nome||"?")[0].toUpperCase()}</div>}
                  <div><div style={{fontSize:14,fontWeight:700}}>{c.nome}</div>{c.segmento&&<div style={{fontSize:11,color:"var(--muted)"}}>{c.segmento}</div>}{c.cnpj&&<div style={{fontSize:11,color:"var(--muted)"}}>{c.cnpj}</div>}</div>
                </div>
                {!readonly&&<div style={{display:"flex",gap:4}}><button className="btn bg2b bxs" onClick={()=>{setForm({...c});setModal(c);}}><Icon name="edit" size={12}/></button><button className="btn bd bxs" onClick={()=>del(c.id)}><Icon name="trash" size={12}/></button></div>}
              </div>
              <div style={{display:"flex",gap:8,marginBottom:10}}>
                <div className="csm" style={{flex:1,textAlign:"center"}}><div style={{fontSize:10,color:"var(--muted)"}}>Vagas</div><div style={{fontSize:20,fontWeight:700,color:cfg.corPrimaria}}>{cv.length}</div></div>
                <div className="csm" style={{flex:1,textAlign:"center"}}><div style={{fontSize:10,color:"var(--muted)"}}>Abertas</div><div style={{fontSize:20,fontWeight:700,color:cfg.corTerciaria}}>{cv.filter(v=>!["Fechada","Cancelada"].includes(v.status)).length}</div></div>
              </div>
              {c.cidade&&<div style={{fontSize:12,color:"var(--muted)"}}>📍 {c.cidade}</div>}
              {c.contato&&<div style={{fontSize:12,color:"var(--muted)"}}>👤 {c.contato}</div>}
            </div>
          );
        })}
        {clientes.length===0&&<div style={{textAlign:"center",padding:40,color:"var(--muted)",gridColumn:"1/-1"}}>Nenhum cliente cadastrado.</div>}
      </div>
      {modal&&!readonly&&(
        <Modal title={modal==="novo"?"Novo cliente":"Editar cliente"} onClose={()=>setModal(null)}>
          <div style={{display:"flex",flexDirection:"column",gap:14}}>
            <div style={{display:"flex",alignItems:"center",gap:14}}>
              {form.logo?<img src={form.logo} alt="" style={{width:64,height:64,borderRadius:10,objectFit:"contain",border:"1px solid var(--b2)"}}/>:<div style={{width:64,height:64,borderRadius:10,background:"var(--bg3)",border:"1px dashed var(--b2)",display:"flex",alignItems:"center",justifyContent:"center",color:"var(--muted)"}}><Icon name="image" size={24} color="var(--muted)"/></div>}
              <div style={{flex:1}}>
                <div className="label" style={{marginBottom:6}}>Logo do cliente</div>
                <label style={{display:"inline-flex",alignItems:"center",gap:6,padding:"6px 12px",background:"var(--bg3)",border:"1px solid var(--b2)",borderRadius:8,cursor:"pointer",fontSize:12,color:"var(--muted)"}}>
                  <Icon name="image" size={14} color="var(--muted)"/>{form.logo?"Trocar logo":"Enviar logo"}
                  <input type="file" accept="image/*" style={{display:"none"}} onChange={e=>{const f=e.target.files[0];if(!f)return;const r=new FileReader();r.onload=ev=>ff("logo",ev.target.result);r.readAsDataURL(f);}}/>
                </label>
                {form.logo&&<button className="btn bd bxs" style={{marginLeft:6}} onClick={()=>ff("logo",null)}>Remover</button>}
              </div>
            </div>
            <hr style={{border:"none",borderTop:"1px solid var(--border)"}}/>
            <div className="field"><div className="label">Nome *</div><input className="input" value={form.nome||""} onChange={e=>ff("nome",e.target.value)}/></div>
            <div className="g2">
              <div className="field"><div className="label">CNPJ</div><input className="input" value={form.cnpj||""} onChange={e=>ff("cnpj",fmtCNPJ(e.target.value))} placeholder="00.000.000/0000-00" maxLength={18}/></div>
              <div className="field"><div className="label">Segmento</div><input className="input" value={form.segmento||""} onChange={e=>ff("segmento",e.target.value)}/></div>
            </div>
            <div className="g2">
              <div className="field"><div className="label">Cidade</div><input className="input" value={form.cidade||""} onChange={e=>ff("cidade",e.target.value)}/></div>
              <div className="field"><div className="label">Contato</div><input className="input" value={form.contato||""} onChange={e=>ff("contato",e.target.value)}/></div>
            </div>
            <div className="field"><div className="label">E-mail</div><input className="input" value={form.email||""} onChange={e=>ff("email",e.target.value)}/></div>
            <div style={{display:"flex",gap:10,justifyContent:"flex-end",marginTop:4}}><button className="btn bg2b" onClick={()=>setModal(null)}>Cancelar</button><button className="btn bp" onClick={save}>Salvar</button></div>
          </div>
        </Modal>
      )}
    </div>
  );
}

// ── USUÁRIOS ─────────────────────────────────────────────────────────────────
function PortalUsuarios({cfg,setCfg,users,setUsers,currentUser,toast}){
  const admin=isAdm(currentUser,cfg);const [tab,setTab]=useState("usuarios");
  const [modal,setModal]=useState(null);const [perfilEdit,setPerfilEdit]=useState(null);const [npModal,setNpModal]=useState(false);
  const ef={nome:"",email:"",senha:"",cargo:"",perfilId:"consultor",cor:"#3b82f6",ativo:true};
  const [form,setForm]=useState(ef);const ff=(k,v)=>setForm(p=>({...p,[k]:v}));
  const [npForm,setNpForm]=useState({id:"",label:"",cor:"#3b82f6"});
  const open=u=>{setForm(u?{...u}:ef);setModal(u||"novo");};
  const saveUser=()=>{if(!form.nome?.trim()||!form.email?.trim())return toast("⚠ Nome e e-mail obrigatórios");const av=form.nome.split(" ").map(x=>x[0]).join("").slice(0,2).toUpperCase();const e={...form,avatar:av,id:form.id||"u"+Date.now(),email:form.email.trim().toLowerCase()};setUsers(p=>p.some(u=>u.id===e.id)?p.map(u=>u.id===e.id?e:u):[...p,e]);setModal(null);toast("✓ Usuário salvo");};
  const setPerm=(pid,mod,lv)=>setCfg(p=>({...p,perfis:{...p.perfis,[pid]:{...p.perfis[pid],perms:{...p.perfis[pid].perms,[mod]:lv}}}}));
  const saveNP=()=>{const id=npForm.id.trim().toLowerCase().replace(/\s+/g,"_");if(!id||!npForm.label)return toast("⚠ Preencha ID e nome");if(cfg.perfis[id])return toast("⚠ ID já existe");const perms={};MODULOS.forEach(m=>perms[m.id]="none");setCfg(p=>({...p,perfis:{...p.perfis,[id]:{label:npForm.label,cor:npForm.cor,perms}}}));setNpModal(false);toast("✓ Perfil criado");};
  const TABS=admin?[{id:"usuarios",l:"Usuários"},{id:"perfis",l:"Perfis"},{id:"permissoes",l:"Permissões"}]:[{id:"usuarios",l:"Usuários"}];
  return(
    <div className="page">
      <div style={{marginBottom:22}}><div style={{fontSize:17,fontWeight:700}}>Usuários</div></div>
      <div style={{display:"flex",gap:0,borderBottom:"1px solid var(--border)",marginBottom:24}}>{TABS.map(t=><button key={t.id} className={"tab"+(tab===t.id?" active":"")} onClick={()=>setTab(t.id)}>{t.l}</button>)}</div>
      {tab==="usuarios"&&(
        <div>
          {admin&&<div style={{display:"flex",justifyContent:"flex-end",marginBottom:18}}><button className="btn bp bsm" onClick={()=>open(null)}><Icon name="plus" size={13} color="#fff"/>Novo usuário</button></div>}
          <div style={{display:"grid",gridTemplateColumns:"repeat(auto-fill,minmax(280px,1fr))",gap:14}}>
            {users.map(u=>(
              <div key={u.id} className="ucard" style={{opacity:u.ativo?1:.55}}>
                <div style={{display:"flex",alignItems:"center",gap:12,marginBottom:12}}>
                  <div style={{position:"relative"}}><Av u={u} size={44}/><div className="sdot" style={{position:"absolute",bottom:1,right:1,background:u.ativo?"#4ade80":"#64748b",border:"2px solid var(--bg2)"}}/></div>
                  <div style={{flex:1,minWidth:0}}><div style={{fontSize:14,fontWeight:700,overflow:"hidden",textOverflow:"ellipsis",whiteSpace:"nowrap"}}>{u.nome}</div><div style={{fontSize:12,color:"var(--muted)"}}>{u.cargo||"—"}</div><Bdg color={cfg.perfis[u.perfilId]?.cor||"#64748b"}>{cfg.perfis[u.perfilId]?.label||u.perfilId}</Bdg></div>
                </div>
                <div style={{fontSize:12,color:"var(--muted)",marginBottom:12}}>✉ {u.email}</div>
                {admin&&<div style={{display:"flex",gap:6}}>
                  <button className="btn bg2b bxs" style={{flex:1,justifyContent:"center"}} onClick={()=>open(u)}><Icon name="edit" size={12}/> Editar</button>
                  <button className="btn bg2b bxs" style={{color:u.ativo?"#f59e0b":"#4ade80"}} onClick={()=>{setUsers(p=>p.map(x=>x.id===u.id?{...x,ativo:!x.ativo}:x));toast(u.ativo?"⏸ Desativado":"✓ Reativado");}}>{u.ativo?"⏸":"▶"}</button>
                  {currentUser.id!==u.id&&<button className="btn bd bxs" onClick={()=>{if(confirm(`Excluir "${u.nome}"?`)){setUsers(p=>p.filter(x=>x.id!==u.id));toast("🗑 Excluído");}}}><Icon name="trash" size={12}/></button>}
                </div>}
              </div>
            ))}
          </div>
        </div>
      )}
      {tab==="perfis"&&admin&&(
        <div style={{maxWidth:640}}>
          <div style={{display:"flex",justifyContent:"flex-end",marginBottom:18}}><button className="btn bp bsm" onClick={()=>{setNpForm({id:"",label:"",cor:"#3b82f6"});setNpModal(true);}}><Icon name="plus" size={13} color="#fff"/>Novo perfil</button></div>
          {Object.entries(cfg.perfis).map(([id,p])=>{const qtd=users.filter(u=>u.perfilId===id).length;const ac=Object.values(p.perms).filter(v=>v!=="none").length;return(
            <div key={id} className="card" style={{marginBottom:12,display:"flex",alignItems:"center",gap:14}}>
              <div style={{width:14,height:48,borderRadius:7,background:p.cor,flexShrink:0}}/>
              <div style={{flex:1}}><div style={{display:"flex",alignItems:"center",gap:8,marginBottom:4}}><div style={{fontSize:14,fontWeight:700}}>{p.label}</div><span style={{fontSize:11,color:"var(--muted)",fontFamily:"DM Mono",background:"var(--bg4)",padding:"1px 7px",borderRadius:20}}>{id}</span></div><div style={{fontSize:12,color:"var(--muted)"}}>{qtd} usuário{qtd!==1?"s":""} · {ac}/{MODULOS.length} módulos</div><PBar value={Math.round(ac/MODULOS.length*100)} color={p.cor}/></div>
              <button className="btn bg2b bsm" onClick={()=>setPerfilEdit(id)}>⚙ Permissões</button>
            </div>
          );})}
        </div>
      )}
      {tab==="permissoes"&&admin&&(
        <div style={{overflowX:"auto"}} className="scrollbar">
          <div style={{minWidth:600}}>
            <div style={{display:"grid",gridTemplateColumns:`180px repeat(${Object.keys(cfg.perfis).length},1fr)`,gap:6,marginBottom:8}}>
              <div/>{Object.entries(cfg.perfis).map(([id,p])=><div key={id} style={{textAlign:"center",fontSize:12,fontWeight:600,color:p.cor,padding:"6px 0",background:p.cor+"11",borderRadius:8}}>{p.label}</div>)}
            </div>
            {MODULOS.map(m=>(
              <div key={m.id} style={{display:"grid",gridTemplateColumns:`180px repeat(${Object.keys(cfg.perfis).length},1fr)`,gap:6,marginBottom:4}}>
                <div style={{display:"flex",alignItems:"center",gap:8,fontSize:13}}><Icon name={m.icon} size={15} color="var(--muted)"/>{m.label}</div>
                {Object.entries(cfg.perfis).map(([pid,p])=>{const cur=p.perms[m.id]||"none";const niv=NIVEIS.find(n=>n.id===cur);const cycle=()=>{if(pid==="administrador")return;const idx=NIVEIS.findIndex(n=>n.id===cur);setPerm(pid,m.id,NIVEIS[(idx+1)%NIVEIS.length].id);};return<div key={pid} onClick={cycle} style={{textAlign:"center",padding:"7px 4px",borderRadius:8,fontSize:11,fontWeight:600,cursor:pid==="administrador"?"default":"pointer",background:niv.color+"20",color:niv.color,border:`1px solid ${niv.color}33`,transition:"all .15s",userSelect:"none"}}>{niv.label}</div>;})}
              </div>
            ))}
          </div>
        </div>
      )}
      {modal&&<Modal title={modal==="novo"?"Novo usuário":"Editar usuário"} onClose={()=>setModal(null)}>
        <div style={{display:"flex",flexDirection:"column",gap:14}}>
          <div className="g2"><div className="field"><div className="label">Nome *</div><input className="input" value={form.nome} onChange={e=>ff("nome",e.target.value)}/></div><div className="field"><div className="label">Cargo</div><input className="input" value={form.cargo||""} onChange={e=>ff("cargo",e.target.value)}/></div></div>
          <div className="g2"><div className="field"><div className="label">E-mail *</div><input className="input" type="email" value={form.email} onChange={e=>ff("email",e.target.value)}/></div><div className="field"><div className="label">{modal==="novo"?"Senha *":"Nova senha"}</div><input className="input" type="password" value={form.senha||""} onChange={e=>ff("senha",e.target.value)}/></div></div>
          <div className="g2">
            <div className="field"><div className="label">Perfil</div><select className="select" value={form.perfilId} onChange={e=>ff("perfilId",e.target.value)}>{Object.entries(cfg.perfis).map(([id,p])=><option key={id} value={id}>{p.label}</option>)}</select></div>
            <div className="field"><div className="label">Cor</div><div style={{display:"flex",gap:5,flexWrap:"wrap",marginTop:4}}>{CORES.map(c=><div key={c} onClick={()=>ff("cor",c)} style={{width:26,height:26,borderRadius:7,background:c,cursor:"pointer",border:form.cor===c?"3px solid #fff":"3px solid transparent"}}/>)}</div></div>
          </div>
          <div className="field" style={{flexDirection:"row",alignItems:"center",gap:10}}><input type="checkbox" checked={form.ativo} onChange={e=>ff("ativo",e.target.checked)} style={{width:16,height:16,cursor:"pointer"}}/><label style={{fontSize:13,cursor:"pointer"}}>Usuário ativo</label></div>
          <div style={{display:"flex",gap:10,justifyContent:"flex-end"}}><button className="btn bg2b" onClick={()=>setModal(null)}>Cancelar</button><button className="btn bp" onClick={saveUser}>Salvar</button></div>
        </div>
      </Modal>}
      {perfilEdit&&<Modal title={"Permissões — "+cfg.perfis[perfilEdit]?.label} onClose={()=>setPerfilEdit(null)}>
        {MODULOS.map(m=>{const cur=cfg.perfis[perfilEdit]?.perms[m.id]||"none";return(
          <div key={m.id} style={{display:"flex",alignItems:"center",gap:10,padding:"10px 0",borderBottom:"1px solid var(--border)"}}>
            <Icon name={m.icon} size={16} color="var(--muted)"/><span style={{flex:1,fontSize:13}}>{m.label}</span>
            <div style={{display:"flex",gap:5}}>{NIVEIS.map(n=><div key={n.id} onClick={()=>perfilEdit!=="administrador"&&setPerm(perfilEdit,m.id,n.id)} style={{padding:"5px 11px",borderRadius:6,fontSize:11,fontWeight:600,cursor:perfilEdit==="administrador"?"default":"pointer",background:cur===n.id?n.color:n.color+"14",color:cur===n.id?"#fff":n.color,border:`1px solid ${n.color}44`,transition:"all .15s"}}>{n.label}</div>)}</div>
          </div>
        );})}
        <div style={{marginTop:20,textAlign:"right"}}><button className="btn bp" onClick={()=>{setPerfilEdit(null);toast("✓ Salvo");}}>Fechar</button></div>
      </Modal>}
      {npModal&&<Modal title="Criar perfil" onClose={()=>setNpModal(false)} size="modal-sm">
        <div style={{display:"flex",flexDirection:"column",gap:14}}>
          <div className="field"><div className="label">Nome *</div><input className="input" value={npForm.label} onChange={e=>setNpForm(p=>({...p,label:e.target.value}))}/></div>
          <div className="field"><div className="label">ID interno *</div><input className="input" value={npForm.id} onChange={e=>setNpForm(p=>({...p,id:e.target.value.toLowerCase().replace(/\s+/g,"_")}))} placeholder="ex: trainee"/></div>
          <div className="field"><div className="label">Cor</div><div style={{display:"flex",gap:6,flexWrap:"wrap",marginTop:4}}>{CORES.map(c=><div key={c} onClick={()=>setNpForm(p=>({...p,cor:c}))} style={{width:28,height:28,borderRadius:7,background:c,cursor:"pointer",border:npForm.cor===c?"3px solid #fff":"3px solid transparent"}}/>)}</div></div>
          <div style={{display:"flex",gap:10,justifyContent:"flex-end"}}><button className="btn bg2b" onClick={()=>setNpModal(false)}>Cancelar</button><button className="btn bp" onClick={saveNP}>Criar</button></div>
        </div>
      </Modal>}
    </div>
  );
}

// ── CONFIGURAÇÕES ─────────────────────────────────────────────────────────────
function Config({cfg,setCfg,currentUser,toast}){
  const admin=isAdm(currentUser,cfg);const [novaCol,setNovaCol]=useState("");
  const f=(k,v)=>setCfg(p=>({...p,[k]:v}));
  const CORES2=["#3b82f6","#8b5cf6","#ec4899","#ef4444","#f97316","#f59e0b","#4ade80","#10b981","#06b6d4","#6366f1"];
  return(
    <div className="page">
      <div style={{marginBottom:22}}><div style={{fontSize:17,fontWeight:700}}>Configurações</div></div>
      {!admin&&<div style={{background:"rgba(239,68,68,.07)",border:"1px solid rgba(239,68,68,.18)",borderRadius:10,padding:"12px 16px",fontSize:13,color:"#f87171",marginBottom:20,display:"flex",alignItems:"center",gap:8}}><Icon name="lock" size={14} color="#f87171"/>Apenas administradores podem editar.</div>}
      <div style={{display:"grid",gridTemplateColumns:"1fr 1fr",gap:20}}>
        <div className="card">
          <div style={{fontSize:13,fontWeight:600,marginBottom:14}}>Identidade</div>
          <div style={{display:"flex",flexDirection:"column",gap:12}}>
            <div className="field"><div className="label">Nome da empresa</div><input className="input" value={cfg.empresa} disabled={!admin} onChange={e=>f("empresa",e.target.value)}/></div>
            <div className="g2"><div className="field"><div className="label">Iniciais</div><input className="input" value={cfg.logoLetras} disabled={!admin} onChange={e=>f("logoLetras",e.target.value.slice(0,4).toUpperCase())}/></div><div className="field"><div className="label">Slogan</div><input className="input" value={cfg.slogan} disabled={!admin} onChange={e=>f("slogan",e.target.value)}/></div></div>
            {admin&&<div className="field"><div className="label">Logo personalizada</div>
              <label style={{display:"flex",alignItems:"center",gap:8,padding:"9px 12px",background:"var(--bg3)",border:"1px dashed var(--b2)",borderRadius:8,cursor:"pointer",fontSize:13,color:"var(--muted)"}}>
                <Icon name="image" size={15} color="var(--muted)"/>{cfg.logoImg?"Trocar logo":"Enviar logo"}
                <input type="file" accept="image/*" style={{display:"none"}} onChange={e=>{const file=e.target.files[0];if(!file)return;const r=new FileReader();r.onload=ev=>f("logoImg",ev.target.result);r.readAsDataURL(file);toast("✓ Logo carregada!");}}/>
              </label>
              {cfg.logoImg&&<div style={{marginTop:10,display:"flex",alignItems:"center",gap:10}}><img src={cfg.logoImg} alt="" style={{height:36,maxWidth:120,objectFit:"contain"}}/><button className="btn bd bxs" onClick={()=>f("logoImg",null)}>Remover</button></div>}
            </div>}
          </div>
        </div>
        <div className="card">
          <div style={{fontSize:13,fontWeight:600,marginBottom:14}}>Cores</div>
          {[{k:"corPrimaria",l:"Primária"},{k:"corSecundaria",l:"Secundária"},{k:"corTerciaria",l:"Destaque"}].map(({k,l})=>(
            <div key={k} style={{marginBottom:12}}><div className="label">{l}</div><div style={{display:"flex",gap:5,flexWrap:"wrap"}}>{CORES2.map(c=><div key={c} onClick={()=>admin&&f(k,c)} style={{width:24,height:24,borderRadius:6,background:c,cursor:admin?"pointer":"default",border:cfg[k]===c?"3px solid #fff":"3px solid transparent"}}/>)}</div></div>
          ))}
        </div>
      </div>
      <div className="card" style={{marginTop:16}}>
        <div style={{fontSize:13,fontWeight:600,marginBottom:12}}>Etapas do Pipeline</div>
        {admin&&<div style={{display:"flex",gap:8,marginBottom:12}}><input className="input" value={novaCol} onChange={e=>setNovaCol(e.target.value)} onKeyDown={e=>e.key==="Enter"&&novaCol.trim()&&(f("kanbanColunas",[...cfg.kanbanColunas,novaCol.trim()]),setNovaCol(""))} placeholder="Nova etapa..."/><button className="btn bp" onClick={()=>{if(novaCol.trim()){f("kanbanColunas",[...cfg.kanbanColunas,novaCol.trim()]);setNovaCol("");}}}>+</button></div>}
        <div style={{display:"flex",flexWrap:"wrap",gap:6}}>{cfg.kanbanColunas.map((col,i)=>(
          <div key={i} style={{display:"flex",alignItems:"center",gap:6,padding:"5px 12px",background:"var(--bg3)",borderRadius:20,border:"1px solid var(--b2)",fontSize:12}}>
            <div style={{width:8,height:8,borderRadius:"50%",background:`hsl(${i*28},65%,55%)`}}/>{col}
            {admin&&<span style={{cursor:"pointer",color:"#ef4444",marginLeft:2,fontSize:14}} onClick={()=>f("kanbanColunas",cfg.kanbanColunas.filter((_,idx)=>idx!==i))}>×</span>}
          </div>
        ))}</div>
      </div>
    </div>
  );
}

// ── NAV ───────────────────────────────────────────────────────────────────────
const NAV=[
  {id:"dashboard",label:"Dashboard",icon:"dashboard",mod:"dashboard",group:"principal"},
  {id:"vagas",label:"Vagas",icon:"vagas",mod:"vagas",group:"operacional"},
  {id:"kanban",label:"Kanban",icon:"kanban",mod:"kanban",group:"operacional"},
  {id:"candidatos",label:"Candidatos",icon:"candidatos",mod:"candidatos",group:"operacional"},
  {id:"clientes",label:"Clientes",icon:"clientes",mod:"clientes",group:"operacional"},
  {id:"relatorios",label:"Relatórios",icon:"relatorios",mod:"relatorios",group:"operacional"},
  {id:"usuarios",label:"Usuários",icon:"usuarios",mod:"usuarios",group:"admin"},
  {id:"config",label:"Configurações",icon:"config",mod:"config",group:"admin"},
];

// ── APP ───────────────────────────────────────────────────────────────────────
function App(){
  const [currentUser,setCurrentUser]=useState(null);
  const [page,setPage]=useState("dashboard");
  const [cfg,setCfg]=useState(()=>{ const s=lsGet("pptx:cfg"); return s?{...DEFAULT_CFG,...s,perfis:{...PERFIS_DEFAULT,...(s.perfis||{})}}:DEFAULT_CFG; });
  const [vagas,setVagas]=useState(()=>lsGet("pptx:vagas")||[]);
  const [candidatos,setCandidatos]=useState(()=>lsGet("pptx:cand")||[]);
  const [clientes,setClientes]=useState(()=>lsGet("pptx:clientes")||[]);
  const [users,setUsers]=useState(()=>lsGet("pptx:users")||SEED_USERS);
  const [toastMsg,setToastMsg]=useState("");
  const toast=msg=>setToastMsg(msg);

  // Salva automaticamente sempre que muda
  useEffect(()=>lsSet("pptx:cfg",cfg),[cfg]);
  useEffect(()=>lsSet("pptx:vagas",vagas),[vagas]);
  useEffect(()=>lsSet("pptx:cand",candidatos),[candidatos]);
  useEffect(()=>lsSet("pptx:clientes",clientes),[clientes]);
  useEffect(()=>lsSet("pptx:users",users),[users]);

  const readonly=mod=>permLevel(currentUser,cfg,mod)==="view";
  const groups={principal:NAV.filter(n=>n.group==="principal"),operacional:NAV.filter(n=>n.group==="operacional"),admin:NAV.filter(n=>n.group==="admin")};
  const groupLabels={principal:null,operacional:"Operacional",admin:"Administração"};

  if(!currentUser)return <LoginPage cfg={cfg} users={users} onLogin={u=>{setCurrentUser(u);setPage("dashboard");}}/>;

  return(
    <>
      <div className="sidebar">
        <div style={{padding:"14px 14px 10px",borderBottom:"1px solid var(--border)"}}>
          <Logo cfg={cfg} size="sm"/>
          <div style={{fontSize:10,color:"var(--muted)",marginTop:6,paddingLeft:2}}>{cfg.slogan}</div>
        </div>
        <nav style={{flex:1,padding:"8px 0",overflowY:"auto"}} className="scrollbar">
          {Object.entries(groups).map(([grp,items])=>(
            <div key={grp}>
              {groupLabels[grp]&&<div className="nav-section">{groupLabels[grp]}</div>}
              {items.map(n=>{const ok=canView(currentUser,cfg,n.mod);return(
                <div key={n.id} className={"nav-item"+(page===n.id?" active":"")+(!ok?" locked":"")} onClick={()=>ok&&setPage(n.id)}>
                  <Icon name={n.icon} size={17} color={page===n.id?"var(--primary)":"var(--muted)"}/>
                  <span className="nav-label">{n.label}</span>
                  {!ok&&<Icon name="lock" size={13} color="var(--muted)"/>}
                  {ok&&readonly(n.mod)&&n.id!=="dashboard"&&<Icon name="eye" size={13} color="#3b82f6"/>}
                </div>
              );})}
            </div>
          ))}
        </nav>
        <div style={{padding:"10px 14px",borderTop:"1px solid var(--border)"}}>
          <div style={{display:"flex",alignItems:"center",gap:8,marginBottom:8}}>
            <div style={{position:"relative"}}><Av u={currentUser} size={30}/><div className="sdot" style={{position:"absolute",bottom:0,right:0,background:"#4ade80",border:"2px solid var(--bg2)"}}/></div>
            <div style={{flex:1,minWidth:0}}><div style={{fontSize:12,fontWeight:600,overflow:"hidden",textOverflow:"ellipsis",whiteSpace:"nowrap"}}>{currentUser.nome}</div><Bdg color={cfg.perfis[currentUser.perfilId]?.cor||"#3b82f6"}>{cfg.perfis[currentUser.perfilId]?.label}</Bdg></div>
          </div>
          <button className="btn bg2b bxs" style={{width:"100%",justifyContent:"center",gap:6}} onClick={()=>setCurrentUser(null)}><Icon name="logout" size={13} color="var(--muted)"/>Sair</button>
          <div style={{fontSize:10,color:"#4ade80",marginTop:8,display:"flex",alignItems:"center",gap:5}}><div style={{width:6,height:6,borderRadius:"50%",background:"#4ade80"}}/>Dados salvos localmente</div>
        </div>
      </div>
      <div className="main">
        <div className="topbar">
          <div style={{display:"flex",alignItems:"center",gap:8,flex:1}}>
            <Icon name={NAV.find(n=>n.id===page)?.icon||"dashboard"} size={16} color="var(--muted)"/>
            <span style={{fontSize:14,fontWeight:500,color:"var(--muted)"}}>{NAV.find(n=>n.id===page)?.label}</span>
          </div>
          {readonly(NAV.find(n=>n.id===page)?.mod)&&page!=="dashboard"&&<div style={{fontSize:11,color:"#3b82f6",background:"rgba(59,130,246,.1)",border:"1px solid rgba(59,130,246,.2)",borderRadius:20,padding:"3px 10px",display:"flex",alignItems:"center",gap:5}}><Icon name="eye" size={12} color="#3b82f6"/>Somente leitura</div>}
          <div style={{fontSize:12,color:"var(--muted)"}}>{new Date().toLocaleDateString("pt-BR",{weekday:"short",day:"2-digit",month:"short"})}</div>
        </div>
        {page==="dashboard"&&<Dashboard vagas={vagas} candidatos={candidatos} clientes={clientes} users={users} cfg={cfg}/>}
        {page==="vagas"&&<Vagas vagas={vagas} setVagas={setVagas} clientes={clientes} users={users} cfg={cfg} toast={toast} readonly={readonly("vagas")}/>}
        {page==="kanban"&&<Kanban vagas={vagas} setVagas={setVagas} clientes={clientes} cfg={cfg} toast={toast} readonly={readonly("kanban")}/>}
        {page==="candidatos"&&<Candidatos candidatos={candidatos} setCandidatos={setCandidatos} vagas={vagas} cfg={cfg} toast={toast} readonly={readonly("candidatos")}/>}
        {page==="clientes"&&<Clientes clientes={clientes} setClientes={setClientes} vagas={vagas} cfg={cfg} toast={toast} readonly={readonly("clientes")}/>}
        {page==="relatorios"&&<div className="page"><div style={{fontSize:17,fontWeight:700,marginBottom:8}}>Relatórios</div><div style={{color:"var(--muted)",fontSize:13}}>Em breve.</div></div>}
        {page==="usuarios"&&<PortalUsuarios cfg={cfg} setCfg={setCfg} users={users} setUsers={setUsers} currentUser={currentUser} toast={toast}/>}
        {page==="config"&&<Config cfg={cfg} setCfg={setCfg} currentUser={currentUser} toast={toast}/>}
      </div>
      {toastMsg&&<Toast msg={toastMsg} onClose={()=>setToastMsg("")}/>}
    </>
  );
}

ReactDOM.createRoot(document.getElementById("root")).render(<App/>);
</script>
</body>
</html>

Welcome to the B-tir-ensemble- wiki!
<!DOCTYPE html>
<html lang="fr" data-theme="dark">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Bâtir Ensemble – Investir dans la construction</title>
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;500;600;700;800&display=swap">
<style>
:root{--em:#07080C;--em2:#171A24;--gold:#F6C33F;--gold2:#FFE08A;--gold-ink:#3A2600;--bg:#F1F6F3;--surface:#fff;--ink:#0B2A1F;--muted:#5C7268;--line:#DCE7E0;--ok:#16895C;--red:#CE1126;--warn-bg:#FFF6DD;--warn-ink:#5A4300;color-scheme:light;
box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#07080C;--surface:#12141C;--ink:#F4F5F9;--muted:#98A0B6;--line:#232636;--warn-bg:#2E2610;--warn-ink:#F3DFA6;color-scheme:dark}}
:root[data-theme="dark"]{--bg:#07080C;--surface:#12141C;--ink:#F4F5F9;--muted:#98A0B6;--line:#232636;--warn-bg:#2E2610;--warn-ink:#F3DFA6;color-scheme:dark}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--ink);font:400 16px/1.6 "Plus Jakarta Sans",system-ui,sans-serif}
body::before{content:"";position:fixed;inset:0 0 auto;height:env(safe-area-inset-top,0px);background:var(--em);z-index:30}
h1,h2,h3{margin:0 0 .4em;line-height:1.12;letter-spacing:-.02em;font-weight:800}
h2{font-size:1.6rem}h3{font-size:1.08rem;font-weight:700}
a{color:inherit}
.btn{display:inline-block;background:linear-gradient(135deg,var(--gold2),var(--gold));color:var(--gold-ink);font:800 1rem "Plus Jakarta Sans",sans-serif;border:0;padding:14px 22px;border-radius:12px;cursor:pointer;text-decoration:none;text-align:center;position:relative;overflow:hidden}
.btn::after{content:"";position:absolute;top:0;left:-60%;width:40%;height:100%;background:rgba(255,255,255,.55);transform:skewX(-20deg);animation:shine 3.2s infinite}
@keyframes shine{0%,60%{left:-60%}100%{left:130%}}
.btn.alt{background:transparent;color:inherit;border:2px solid currentColor}.btn.alt::after{display:none}
.btn.full{width:100%;display:block}
.btn:focus-visible,a:focus-visible,input:focus-visible,select:focus-visible,button:focus-visible{outline:3px solid var(--gold);outline-offset:2px}
.notice{background:var(--warn-bg);color:var(--warn-ink);border-radius:14px;padding:14px 16px;font-size:.9rem;margin:16px 0;border:1px solid rgba(242,181,68,.5)}
label{display:block;font-weight:700;margin:14px 0 6px;font-size:.9rem}
input,select{width:100%;padding:13px;border:1.5px solid var(--line);border-radius:12px;background:var(--bg);color:var(--ink);font:inherit;transition:border-color .2s,box-shadow .2s}
input:focus,select:focus{border-color:var(--gold);box-shadow:0 0 0 4px rgba(242,181,68,.25)}
.ok{color:var(--ok);font-weight:600}.err{color:var(--red);font-weight:600}
/* INSCRIPTION */
.auth{min-height:100vh;min-height:100dvh;position:relative;overflow:hidden;background:linear-gradient(130deg,#02281C,#065B3F,#0B7A52,#043D2A);background-size:300% 300%;animation:bgmove 14s ease infinite;display:flex;flex-direction:column;align-items:center;justify-content:center;padding:28px 16px;color:#fff}
@keyframes bgmove{0%,100%{background-position:0 50%}50%{background-position:100% 50%}}
.bill{position:absolute;width:230px;height:108px;border-radius:12px;background:linear-gradient(135deg,#2FA36B,#D8B848 55%,#1C7A52);filter:blur(5px);opacity:.5;animation:fl 12s ease-in-out infinite alternate;display:flex;align-items:center;justify-content:space-between;padding:0 16px;font-weight:800;border:3px solid rgba(255,255,255,.3)}
.bill b{font-size:2rem}.bill small{display:block;font-size:.7rem;letter-spacing:.1em}
.bill i{width:46px;height:46px;border-radius:50%;background:rgba(255,255,255,.35)}
@keyframes fl{from{transform:translateY(0) rotate(var(--r))}to{transform:translateY(-34px) rotate(calc(var(--r) + 7deg))}}
.coin{position:absolute;width:26px;height:26px;border-radius:50%;background:radial-gradient(circle at 30% 30%,#FFF0B3,#E0A62C);opacity:.8;animation:rise 9s linear infinite}
@keyframes rise{from{transform:translateY(110vh)}to{transform:translateY(-20vh)}}
.glass{position:relative;z-index:2;width:100%;max-width:440px;background:rgba(3,30,21,.62);backdrop-filter:blur(14px);-webkit-backdrop-filter:blur(14px);border:1px solid rgba(255,224,138,.35);border-radius:24px;padding:22px;box-shadow:0 24px 60px rgba(0,0,0,.45);animation:pop .6s ease both}
@keyframes pop{from{opacity:0;transform:translateY(24px) scale(.97)}to{opacity:1;transform:none}}
.flagrow{display:flex;align-items:center;gap:10px;margin-bottom:6px}
.flag{width:46px;height:31px;border-radius:5px;overflow:hidden;box-shadow:0 2px 8px rgba(0,0,0,.4);animation:wave 3s ease-in-out infinite;transform-origin:left center}
@keyframes wave{50%{transform:perspective(200px) rotateY(-14deg)}}
.flagrow span{font-size:.82rem;color:#CFE6D9;font-weight:600}
.glass h1{font-size:1.9rem;margin:6px 0 4px;font-weight:800}
.glass h1 em{font-style:normal;background:linear-gradient(90deg,var(--gold2),var(--gold));-webkit-background-clip:text;background-clip:text;color:transparent}
.glass p.lead{color:#CFE6D9;margin:0 0 6px;font-size:.95rem}
.glass label{color:#E6F4EC}
.glass input{background:rgba(255,255,255,.1);border-color:rgba(255,255,255,.22);color:#fff}
.glass input::placeholder{color:#A9C7B8}
.tabs{display:flex;background:rgba(255,255,255,.1);border-radius:12px;padding:4px;margin:14px 0 2px}
.tabs button{flex:1;border:0;background:transparent;color:#CFE6D9;font:700 .92rem inherit;font-family:inherit;padding:10px;border-radius:9px;cursor:pointer}
.tabs button.on{background:var(--gold);color:var(--gold-ink)}
.tel{display:flex;gap:8px}.tel span{display:grid;place-items:center;padding:0 12px;border-radius:12px;background:rgba(255,255,255,.14);font-weight:700}
.str{height:6px;border-radius:6px;background:rgba(255,255,255,.15);margin-top:8px;overflow:hidden}.str b{display:block;height:100%;width:0;transition:width .3s,background .3s}
.chk{display:flex;gap:10px;align-items:flex-start;font-size:.85rem;color:#CFE6D9;margin:14px 0}.chk input{width:20px;height:20px;margin:2px 0 0;accent-color:#F2B544}
.rule{height:5px;display:flex;border-radius:5px;overflow:hidden;margin-top:18px}.rule i{flex:1}
/* APP */
.top{position:sticky;top:env(safe-area-inset-top,0px);background:var(--em);color:#fff;z-index:20}
.wrap{max-width:900px;margin:auto;padding:0 16px}
.bar{display:flex;align-items:center;gap:12px;padding:12px 0}
.burger{width:44px;height:44px;border-radius:12px;border:0;background:rgba(255,255,255,.12);display:grid;place-content:center;gap:5px;cursor:pointer}
.burger i{display:block;width:22px;height:3px;border-radius:3px;background:var(--gold)}
.bar .t{font-weight:800;font-size:1.15rem;flex:1}
.bar .flag{width:34px;height:23px;animation:none}
.ov{position:fixed;inset:0;background:rgba(0,0,0,.55);opacity:0;pointer-events:none;transition:opacity .25s;z-index:40}
.ov.on{opacity:1;pointer-events:auto}
.dr{position:fixed;top:0;bottom:0;left:0;width:min(84vw,330px);background:var(--surface);z-index:50;transform:translateX(-105%);transition:transform .3s;display:flex;flex-direction:column;box-shadow:8px 0 30px rgba(0,0,0,.3);padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px);overflow-y:auto}
.dr.on{transform:none}
.dh{background:linear-gradient(135deg,var(--em),var(--em2));color:#fff;padding:22px 18px}
.dh b{font-size:1.1rem;display:block}.dh small{color:#BFE0CF}
.dr a.it{display:flex;gap:14px;align-items:center;padding:14px 18px;text-decoration:none;font-weight:600;border-bottom:1px solid var(--line)}
.dr a.it span{width:34px;height:34px;border-radius:10px;background:var(--bg);display:grid;place-items:center}
.dc{padding:16px 18px;margin-top:auto;font-size:.9rem}.dc a{display:block;margin-top:8px;font-weight:700}
main{padding:20px 0 110px}
.bal{background:linear-gradient(135deg,var(--em),var(--em2) 70%,#0E7F55);color:#fff;border-radius:22px;padding:22px;position:relative;overflow:hidden;box-shadow:0 14px 34px rgba(4,61,42,.35)}
.bal::after{content:"";position:absolute;right:-40px;top:-40px;width:160px;height:160px;border-radius:50%;background:rgba(242,181,68,.25)}
.bal small{color:#BFE0CF}.bal .v{font-size:2.1rem;font-weight:800;color:var(--gold2)}
.acts{display:grid;grid-template-columns:repeat(3,1fr);gap:10px;margin-top:16px;position:relative;z-index:1}
.acts a{background:rgba(255,255,255,.14);border-radius:14px;padding:12px 6px;text-align:center;text-decoration:none;font-weight:700;font-size:.88rem}
.acts a span{display:block;font-size:1.3rem}
.card{background:var(--surface);border:1px solid var(--line);border-radius:18px;padding:16px;box-shadow:0 8px 22px rgba(4,61,42,.07)}
.sec{margin-top:26px}
.pj{display:grid;gap:12px;margin-top:12px}
.pj .card{display:grid;gap:6px}
.lbl{display:flex;justify-content:space-between;font-size:.86rem;color:var(--muted)}.lbl strong{color:var(--ink)}
.prog{height:9px;background:var(--line);border-radius:9px;overflow:hidden}.prog b{display:block;height:100%;background:linear-gradient(90deg,var(--gold),var(--gold2))}
.kv{display:flex;justify-content:space-between;gap:12px;padding:10px 0;border-top:1px solid var(--line);font-size:.93rem}.kv span:first-child{color:var(--muted)}
.ct{display:grid;gap:10px;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));margin-top:12px}
.ct a{display:flex;gap:12px;align-items:center;background:var(--surface);border:1px solid var(--line);border-radius:16px;padding:14px;text-decoration:none;font-weight:700}
.ct small{display:block;color:var(--muted);font-weight:500}
.back{display:inline-block;margin-bottom:12px;color:var(--muted);text-decoration:none;font-weight:600}
.code{font-size:1.8rem;font-weight:800;letter-spacing:.12em;color:var(--em2);text-align:center;border:2px dashed var(--gold);border-radius:14px;padding:12px;margin:12px 0}
:root[data-theme="dark"] .code{color:var(--gold2)}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]) .code{color:var(--gold2)}}
.pimg{position:relative;aspect-ratio:16/9;background:var(--bg);display:grid;place-items:center;text-align:center;color:var(--muted);font-size:.9rem;margin:-16px -16px 8px;overflow:hidden}
.pimg img{width:100%;height:100%;object-fit:cover;display:block}.pimg svg{width:100%;height:100%;display:block}.tg{position:absolute;top:10px;left:10px;background:rgba(4,61,42,.85);color:#fff;font-size:.72rem;font-weight:700;padding:3px 9px;border-radius:99px}.pimg .i{font-size:1.8rem}
.up{display:block;margin:10px 0 0;padding:12px;border-radius:12px;background:linear-gradient(135deg,var(--gold2),var(--gold));color:var(--gold-ink);font-size:.92rem;font-weight:800;text-align:center;cursor:pointer;position:relative;overflow:hidden}
.up input{position:absolute;inset:0;opacity:0;width:100%;height:100%;cursor:pointer}
.acts button{background:rgba(255,255,255,.14);border:0;color:#fff;font-weight:700;font-size:.88rem;font-family:inherit;border-radius:14px;padding:12px 6px;cursor:pointer}.acts button span{display:block;font-size:1.3rem}
.ai{display:flex;gap:12px;align-items:center;margin-top:14px;padding:14px;border-radius:16px;background:var(--surface);border:1.5px solid var(--gold);text-decoration:none;color:inherit}.ai span{font-size:1.8rem}.ai small{display:block;color:var(--muted)}
.sheet{position:fixed;inset:0;z-index:90;background:rgba(0,0,0,.55);display:flex;align-items:flex-end;justify-content:center}
.sheet>div{background:var(--bg);width:100%;max-width:560px;max-height:90vh;overflow-y:auto;border-radius:24px 24px 0 0;padding:16px 16px calc(24px + env(safe-area-inset-bottom,0px));animation:up .3s ease both}
@keyframes up{from{transform:translateY(100%)}}
.x{float:right;border:0;background:var(--surface);color:var(--ink);width:38px;height:38px;border-radius:50%;font-size:1rem;cursor:pointer}
.chips{display:flex;gap:8px;flex-wrap:wrap;margin-top:8px}.chip{border:1.5px solid var(--line);background:var(--surface);color:var(--ink);border-radius:99px;padding:8px 14px;font-weight:600;font-size:.88rem;font-family:inherit;cursor:pointer}
.chat{display:flex;flex-direction:column;gap:10px;margin:14px 0}.msg{max-width:88%;padding:11px 14px;border-radius:16px;white-space:pre-wrap;font-size:.95rem}.msg.u{align-self:flex-end;background:var(--gold);color:var(--gold-ink);border-bottom-right-radius:4px}.msg.a{align-self:flex-start;background:var(--surface);border:1px solid var(--line);border-bottom-left-radius:4px}
.cin{display:flex;gap:8px;position:sticky;bottom:calc(8px + env(safe-area-inset-bottom,0px))}.cin input{flex:1}.cin button{padding:0 18px}
.fab{position:fixed;right:16px;bottom:calc(88px + env(safe-area-inset-bottom,0px));width:52px;height:52px;border-radius:50%;border:0;background:linear-gradient(135deg,var(--gold2),var(--gold));font-size:1.8rem;cursor:pointer;z-index:35;box-shadow:0 8px 22px rgba(0,0,0,.35);animation:pulse 2.4s infinite}
@keyframes pulse{0%,100%{box-shadow:0 8px 22px rgba(0,0,0,.35),0 0 0 0 rgba(242,181,68,.55)}50%{box-shadow:0 8px 22px rgba(0,0,0,.35),0 0 0 14px rgba(242,181,68,0)}}
.coin{display:flex;justify-content:space-between;align-items:center;width:100%;text-align:left;background:var(--surface);border:1.5px solid var(--line);border-radius:14px;padding:12px 14px;margin-bottom:8px;color:var(--ink);font-family:inherit;font-size:1rem;cursor:pointer}.coin.on{border-color:var(--gold);box-shadow:0 0 0 3px rgba(242,181,68,.25)}.coin small{display:block;color:var(--muted);font-size:.8rem}.coin .pr{text-align:right}.coin .gu{color:var(--ok)}.coin .gd{color:var(--red)}
.tabs2{display:flex;background:var(--surface);border:1px solid var(--line);border-radius:12px;padding:4px}.tabs2 button{flex:1;border:0;background:transparent;color:var(--ink);font-weight:700;font-family:inherit;padding:10px;border-radius:9px;cursor:pointer}.tabs2 button.on{background:var(--gold);color:var(--gold-ink)}
.cx{background:linear-gradient(160deg,#101219,#181B26);color:#E9EEF8;border-radius:22px;padding:18px;box-shadow:0 16px 36px rgba(0,0,0,.3);border:1px solid rgba(242,181,68,.35)}
.cx small{color:#8FA0BC;font-size:.8rem}
.cxh{display:flex;justify-content:space-between;align-items:center;gap:10px}
.cxs{display:grid;grid-template-columns:1fr 1fr;gap:10px;margin:14px 0}.cxs>div{background:rgba(255,255,255,.06);border-radius:14px;padding:12px}.cxs small{display:block}.cxs b{font-size:1.05rem}
.tabs3{display:flex;gap:6px;background:rgba(255,255,255,.06);border-radius:12px;padding:4px}.tabs3 button{flex:1;border:0;background:transparent;color:#B8C4DA;font-weight:700;font-family:inherit;font-size:.88rem;padding:9px 4px;border-radius:9px;cursor:pointer}.tabs3 button.on{background:var(--gold);color:var(--gold-ink)}
.cr{padding:12px 0;border-top:1px solid rgba(255,255,255,.08)}.cr:first-child{border-top:0}
.rw{display:flex;align-items:center;gap:12px}.rw .nm{flex:1;min-width:0}.rw .nm b{display:block}.rw .pr{text-align:right}.rw .pr b{display:block}
.lg{width:40px;height:40px;border-radius:50%;display:grid;place-items:center;font-weight:800;color:#fff;flex:none}
.chg{font-size:.82rem;font-weight:700;padding:2px 8px;border-radius:99px;display:inline-block;margin-top:2px}.chg.gu{background:rgba(46,211,138,.15);color:#2ED38A}.chg.gd{background:rgba(255,107,107,.15);color:#FF7B7B}
.bs{display:flex;gap:8px;margin-top:10px}.bs button,.bb{border:0;border-radius:10px;padding:10px 16px;font-weight:800;font-family:inherit;cursor:pointer}.bs button{flex:1}.bb{background:#2ED38A;color:#04210F}.bsl{background:rgba(255,255,255,.12);color:#fff}
.cxe{color:#8FA0BC;margin:14px 0}.cxn{color:#8FA0BC;font-size:.78rem;margin:14px 0 0}
.chip2{border:1px solid rgba(255,255,255,.18);background:transparent;color:#C9D4E8;border-radius:99px;padding:7px 14px;font-weight:700;font-family:inherit;font-size:.85rem;cursor:pointer}.chip2.on{background:var(--gold);color:var(--gold-ink);border-color:var(--gold)}
.tfs,.ixs,.cs2{display:flex;gap:6px;flex-wrap:wrap;margin-top:12px}
.cinfo{font-size:.8rem;color:#C9D4E8;min-height:3.2em;margin:12px 0 6px;line-height:1.45}
.chw{position:relative;background:rgba(255,255,255,.04);border-radius:14px;padding:6px;overflow:hidden}.chw svg{width:100%;height:auto;display:block;touch-action:pan-y}
.wm{position:absolute;left:50%;top:38%;transform:translate(-50%,-50%) rotate(-12deg);font-size:3.2rem;font-weight:800;color:rgba(255,255,255,.07);pointer-events:none}
.csig{margin:12px 0}.csig div{display:flex;justify-content:space-between;gap:10px;padding:8px 0;border-top:1px solid rgba(255,255,255,.08);font-size:.9rem}.csig span:first-child{color:#8FA0BC}
.anw.full{position:fixed;inset:0;z-index:70;background:#0A0B10;overflow:auto;padding:calc(12px + env(safe-area-inset-top,0px)) 16px calc(16px + env(safe-area-inset-bottom,0px))}
.anw.full .chw{padding:2px}
.top2{display:flex;justify-content:space-between;align-items:center;gap:8px;flex-wrap:wrap}
.hd{position:sticky;top:env(safe-area-inset-top,0px);z-index:20;background:var(--bg)}
.hdi{display:flex;align-items:center;justify-content:space-between;gap:10px;padding:14px 0 10px}
.brand{display:flex;align-items:center;gap:12px;text-decoration:none}.brand>svg{width:46px;height:46px;flex:none}
.brand b{display:block;font-size:1.5rem;line-height:1;font-weight:800;letter-spacing:-.02em}.brand b em{font-style:normal;color:var(--gold)}.brand small{color:var(--muted);font-size:.78rem}
.hdr{display:flex;gap:10px}
.rb{position:relative;width:46px;height:46px;border-radius:50%;border:1px solid var(--line);background:var(--surface);color:#fff;display:grid;place-items:center;cursor:pointer;padding:0}
.rb svg,.tile svg,.tb a svg,.eye svg,.fc h3 svg{stroke:currentColor;fill:none;stroke-width:1.8;stroke-linecap:round;stroke-linejoin:round}
.rb svg{width:22px;height:22px}
.bdg{position:absolute;top:-4px;right:-4px;background:#E5484D;color:#fff;font-style:normal;font-size:.7rem;font-weight:800;min-width:20px;height:20px;border-radius:10px;display:grid;place-items:center;padding:0 5px}
.gcard{position:relative;overflow:hidden;border-radius:24px;padding:20px;background:linear-gradient(120deg,#F8D56B 0%,#E7A91E 55%,#8C5A0A 100%);color:#2A1B00;box-shadow:0 14px 30px rgba(230,170,30,.22);min-height:140px}
.gcard small{font-size:1rem;font-weight:500;color:#3A2600}.gv{font-size:2.1rem;font-weight:800;line-height:1.2}.gs{font-weight:600;margin-top:2px}
.eye{position:absolute;top:14px;left:58%;background:none;border:0;color:#2A1B00;cursor:pointer;width:40px;height:40px;padding:0}.eye svg{width:26px;height:26px}
.garrow{position:absolute;right:8px;bottom:6px;width:42%;max-width:180px;height:auto}
.tiles{display:grid;grid-template-columns:repeat(4,1fr);gap:10px;margin-top:16px}
.tile{background:var(--surface);border:1px solid var(--line);border-radius:18px;padding:14px 2px;color:var(--ink);font-family:inherit;font-weight:600;font-size:.8rem;display:flex;flex-direction:column;align-items:center;gap:8px;text-decoration:none;cursor:pointer}
.tile svg{width:30px;height:30px;color:#fff}.tile.g{color:var(--gold)}
.fc{display:flex;margin-top:16px;border-radius:22px;overflow:hidden;background:var(--surface);border:1px solid var(--line);min-height:176px}
.fc .art{flex:0 0 42%;position:relative;min-height:176px}.fc .art svg{position:absolute;inset:0;width:100%;height:100%}
.fc .tx{flex:1;padding:14px;display:flex;flex-direction:column;gap:8px;justify-content:center;min-width:0}
.fc h3{display:flex;gap:8px;align-items:center;font-size:1.1rem;margin:0}.fc h3 svg{width:28px;height:28px;color:var(--gold);flex:none}
.fc p{margin:0;color:#C5CAD8;font-size:.88rem;line-height:1.35}
.fc .btn{padding:12px 10px;font-size:.92rem;margin-top:2px}
.mi{margin-top:16px;border:1px solid var(--line);background:var(--surface);border-radius:22px;padding:14px 14px 16px}
.mih{display:flex;justify-content:space-between;align-items:center}.mih b{display:flex;gap:10px;align-items:center;font-size:1.05rem}.mih .lk{background:none;border:0;color:var(--gold);font-weight:700;font-family:
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>BLACKWOOD HORROR: BLACK CHRISTMAS</title>
<style>
*{box-sizing:border-box;user-select:none;-webkit-user-select:none}
body,html{margin:0;padding:0;width:100%;height:100%;overflow:hidden;background:#000;font-family:'Courier New',Courier,monospace;color:#fff}
#game-container{position:relative;width:100%;height:100%}
#canvas-container{width:100%;height:100%;cursor:none}
#fullscreen-btn{position:absolute;right:18px;top:18px;z-index:12;display:none;background:rgba(8,8,10,.88);color:#fff;border:1px solid #8b2020;padding:10px 12px;font: bold 11px Courier New,monospace;letter-spacing:1px;cursor:pointer;pointer-events:auto}
body.game-active #fullscreen-btn{display:block}
body:fullscreen,#game-container:fullscreen{width:100vw;height:100dvh;background:#000}
body:fullscreen #canvas-container,#game-container:fullscreen #canvas-container{width:100%;height:100%}
#heartbeat-overlay{position:absolute;inset:0;pointer-events:none;opacity:0;background:radial-gradient(circle,rgba(0,0,0,0) 25%,rgba(200,0,0,0.92) 100%);z-index:2;transition:opacity 0.22s ease}
#ui-overlay{position:absolute;inset:0;pointer-events:none;padding:24px;display:flex;flex-direction:column;justify-content:space-between;z-index:5}
.hud-panel{background:rgba(8,8,10,0.85);border:1px solid rgba(0,255,102,0.3);padding:12px 18px;border-radius:4px;backdrop-filter:blur(4px);max-width:440px}
.hud-title{color:#00ff66;font-weight:bold;font-size:13px;letter-spacing:2px;margin-bottom:6px}
#objective{color:#e0e0e0;font-size:12px;line-height:1.4}
.meter-container{margin-top:8px}
.meter-label{font-size:10px;color:#aaa;letter-spacing:1px;margin-bottom:3px;display:flex;justify-content:space-between}
.meter-bar{width:100%;height:10px;border:1px solid rgba(255,255,255,0.2);background:rgba(0,0,0,0.6);border-radius:2px;overflow:hidden;padding:1px}
#battery-level{width:100%;height:100%;background:#00ff66;transition:width 0.1s linear}
#stamina-bar{border-color:rgba(255,200,0,0.3)}
#stamina-level{width:100%;height:100%;background:#ffcc00;transition:width 0.05s linear}
#crosshair{position:absolute;top:50%;left:50%;width:4px;height:4px;background:rgba(0,255,102,0.8);transform:translate(-50%,-50%);border-radius:50%;pointer-events:none;box-shadow:0 0 6px rgba(0,255,102,0.8);z-index:6}
#interaction-msg{position:absolute;top:58%;left:50%;transform:translate(-50%,-50%);font-size:13px;letter-spacing:1px;font-weight:bold;color:#fff;background:rgba(0,0,0,0.8);padding:8px 16px;border:1px solid rgba(0,255,102,0.4);border-radius:4px;pointer-events:none;opacity:0;transition:opacity 0.15s ease;z-index:6;text-shadow:0 0 4px #000}
.full-screen-menu{position:absolute;inset:0;background:#040406;display:flex;flex-direction:column;justify-content:center;align-items:center;z-index:20;padding:20px;text-align:center}
#pause-screen{position:absolute;inset:0;display:none;flex-direction:column;justify-content:center;align-items:center;gap:14px;padding:20px;text-align:center;background:radial-gradient(ellipse at center,rgba(25,8,8,.96),rgba(0,0,0,.98) 72%);z-index:35;backdrop-filter:blur(5px)}#pause-screen .pause-title{font-size:clamp(32px,6vw,58px);font-weight:900;letter-spacing:7px;color:#eee;text-shadow:0 0 10px #900,0 0 28px #400;margin-bottom:8px}#pause-screen .pause-sub{font-size:11px;letter-spacing:3px;color:#a88;margin-bottom:14px}#pause-screen .btn{min-width:240px} 
.btn{background:#b30000;color:#fff;border:1px solid #ff3333;padding:14px 36px;font-size:13px;letter-spacing:2px;font-family:inherit;font-weight:bold;cursor:pointer;border-radius:4px;transition:all 0.2s ease;text-transform:uppercase}
.btn:hover{background:#e60000;box-shadow:0 0 20px rgba(230,0,0,0.7);transform:translateY(-1px)}
#terminal-ui{position:absolute;top:50%;left:50%;transform:translate(-50%,-50%);width:680px;max-width:94vw;background:#020a03;border:3px solid #00ff66;border-radius:8px;color:#00ff66;padding:20px;display:none;z-index:15;box-shadow:0 0 30px rgba(0,255,102,0.3)}
.crt-header{display:flex;justify-content:space-between;border-bottom:1px dashed #00ff66;padding-bottom:8px;margin-bottom:12px;font-size:13px;letter-spacing:2px}
.crt-body{display:grid;grid-template-columns:1.2fr 1fr;gap:16px}
.cam-monitor{background:#000;border:1px solid #00ff66;height:210px;position:relative;display:flex;flex-direction:column;justify-content:space-between;padding:8px;box-shadow:inset 0 0 15px rgba(0,255,102,0.2);overflow:hidden}
.cam-feed{position:absolute;top:0;left:0;width:100%;height:100%;object-fit:cover;opacity:0.85}
.cam-scanlines{position:absolute;inset:0;background:linear-gradient(rgba(18,16,16,0) 50%,rgba(0,0,0,0.4) 50%);background-size:100% 4px;pointer-events:none}
.cam-label{position:relative;z-index:2;font-size:10px;background:rgba(0,0,0,0.7);padding:2px 6px;display:inline-block;width:fit-content}
.cam-btn-group{display:flex;gap:4px;margin-top:8px}
.cam-btn{background:#002200;border:1px solid #00ff66;color:#00ff66;padding:4px 8px;font-size:10px;cursor:pointer;font-family:inherit;flex:1}
.cam-btn.active{background:#00ff66;color:#000;font-weight:bold}
.console-controls{display:flex;flex-direction:column;justify-content:space-between}
.code-input-group{display:flex;flex-direction:column;gap:8px;margin:10px 0}
input[type=text]{background:#000;border:1px solid #00ff66;color:#00ff66;font-family:inherit;font-size:20px;padding:8px;width:100%;text-align:center;letter-spacing:6px;border-radius:4px;outline:none}
.terminal-btn{background:#00ff66;color:#000;border:none;padding:10px;font-weight:bold;cursor:pointer;font-family:inherit;border-radius:4px;letter-spacing:1px;font-size:11px;margin-bottom:6px}
.terminal-btn:hover{background:#66ffaa}
#gameover-screen{position:absolute;inset:0;background:rgba(5,2,2,0.96);z-index:25;display:none;flex-direction:column;justify-content:center;align-items:center;text-align:center}
.death-title{color:#ff0000;font-size:36px;letter-spacing:4px;margin-bottom:12px;text-shadow:0 0 15px #ff0000}
.death-sub{color:#888;font-size:13px;margin-bottom:28px;max-width:520px;line-height:1.6}
#stance-indicator{position:absolute;bottom:24px;right:24px;font-size:11px;color:#00ff66;background:rgba(8,8,10,0.85);border:1px solid rgba(0,255,102,0.3);padding:6px 12px;border-radius:4px;letter-spacing:1px;pointer-events:none}
.set-row{display:block;font-size:12px;color:#aaa;margin-bottom:14px;letter-spacing:1px}
.set-row input[type=range]{width:100%;margin-top:6px;accent-color:#b30000}
.menu-box{background:rgba(12,12,16,0.92);border:1px solid #2a2a30;border-radius:6px;padding:24px 32px;max-width:620px;width:100%;box-shadow:0 0 35px rgba(0,0,0,0.95)}
.story-text{color:#aaa;font-size:12px;line-height:1.6;margin-bottom:20px;text-align:left;border-left:2px solid #b30000;padding-left:12px}
.controls-grid{display:grid;grid-template-columns:1fr 1fr;gap:8px 16px;font-size:11px;color:#888;text-align:left;margin-bottom:24px;background:rgba(0,0,0,0.5);padding:12px;border-radius:4px}
.controls-grid span{color:#00ff66;font-weight:bold}

/* TITLE SCREEN */
#title-screen.title-screen-horror{isolation:isolate;overflow:auto;justify-content:center;padding:clamp(18px,3vh,36px) 20px 42px;
 background:
  radial-gradient(ellipse at 50% 118%,rgba(230,0,0,.68),transparent 46%),
  radial-gradient(ellipse at 78% 42%,rgba(180,0,0,.4),transparent 30%),
  radial-gradient(ellipse at 4% 88%,rgba(120,0,0,.42),transparent 40%),
  linear-gradient(105deg,#000 0%,#0f0303 49%,#010101 100%);
 animation:titleBgPulse 5.5s ease-in-out infinite}
@keyframes titleBgPulse{0%,100%{filter:brightness(1)}50%{filter:brightness(1.22) saturate(1.3)}}
#title-screen.title-screen-horror:before{content:"";position:fixed;inset:0;z-index:-1;pointer-events:none;
 background:linear-gradient(90deg,rgba(0,0,0,.97),transparent 62%),repeating-linear-gradient(0deg,transparent 0 3px,rgba(255,255,255,.05) 4px)}
#title-screen.title-screen-horror:after{content:"";position:fixed;inset:0;z-index:3;pointer-events:none;
 background:repeating-linear-gradient(118deg,transparent 0 220px,rgba(140,0,0,.06) 221px 222px,transparent 223px 440px);
 mix-blend-mode:screen;animation:scratchShift 7s linear infinite}
@keyframes scratchShift{0%{transform:translate(0,0)}100%{transform:translate(-440px,0)}}

.title-scream{position:fixed;inset:-10%;z-index:0;pointer-events:none;opacity:.13;mix-blend-mode:screen;
 background:radial-gradient(ellipse at 50% 55%,rgba(255,30,0,.55) 0%,transparent 55%);
 animation:screamPulse 3.4s ease-in-out infinite}
@keyframes screamPulse{0%,100%{opacity:.06;transform:scale(1)}50%{opacity:.2;transform:scale(1.05)}}

.title-vignette{position:fixed;inset:0;z-index:2;pointer-events:none;background:radial-gradient(ellipse at center,transparent 12%,rgba(0,0,0,.98) 72%);animation:vigPulse 2.8s ease-in-out infinite}
@keyframes vigPulse{0%,100%{opacity:.85}50%{opacity:1}}
.title-heartbeat{position:fixed;inset:0;z-index:2;pointer-events:none;mix-blend-mode:screen;background:radial-gradient(ellipse at center,transparent 32%,rgba(220,0,0,.7) 100%);animation:hbPulse 0.95s ease-in-out infinite}
@keyframes hbPulse{0%,100%{opacity:.08}16%{opacity:.62}30%{opacity:.14}46%{opacity:.55}60%{opacity:.1}74%{opacity:.48}}
.title-content{width:min(820px,100%);position:relative;z-index:25;pointer-events:auto;margin:auto;animation:contentShake 8s ease-in-out infinite}
@keyframes contentShake{0%,87%,100%{transform:translate(0,0)}
 88%{transform:translate(-3px,2px) skewX(0.6deg)}
 89%{transform:translate(3px,-2px) skewX(-0.6deg)}
 90%{transform:translate(-2px,1px)}
 91%{transform:translate(2px,-1px)}
 92%{transform:translate(-1px,2px)}
 93%{transform:translate(0,0)}}

.title-header{display:flex;flex-direction:column;align-items:center;color:#ded8cf;font-family:Impact,'Arial Narrow',sans-serif;font-size:clamp(40px,7.6vw,88px);line-height:.84;letter-spacing:clamp(4px,1vw,12px);font-weight:900;margin:14px 0 8px;transform:scaleX(.88);animation:titleBreathe 5s ease-in-out infinite}
@keyframes titleBreathe{0%,100%{transform:scaleX(.88) scale(1);filter:brightness(1)}25%{filter:brightness(1.15)}50%{transform:scaleX(.88) scale(1.03);filter:brightness(1.3)}75%{filter:brightness(1.1)}}
.title-header span:first-child{color:#f0e9df;text-shadow:0 4px 0 #2a0000,0 0 28px #c40000,0 0 60px rgba(180,0,0,.7),6px 6px 0 rgba(0,0,0,.95)}
.title-header span:last-child{color:#e01a20;text-shadow:0 2px 0 #450000,0 0 40px rgba(255,0,0,.95),0 0 90px rgba(220,0,0,.7),4px 4px 0 #000;animation:neonFlicker 3.4s steps(1,end) infinite}
@keyframes neonFlicker{
 0%,26%,30%,33%,58%,64%,80%,84%,100%{opacity:1;filter:drop-shadow(0 0 20px rgba(255,0,0,.8))}
 27%{opacity:.03;text-shadow:none;filter:none}
 31%{opacity:.5;text-shadow:0 0 10px rgba(255,0,0,.7)}
 34%{opacity:.08;text-shadow:none}
 59%{opacity:.28;text-shadow:none}
 81%{opacity:.2;text-shadow:none}
 85%{opacity:.65;text-shadow:0 0 16px rgba(255,0,0,.9)}
}
.title-header .title-of{font-size:15px;color:#8a7270;letter-spacing:10px;line-height:1.6;text-shadow:0 0 20px rgba(200,0,0,.5)}

.title-blood{position:relative;height:0;width:100%}
.title-blood:before,.title-blood:after{content:'';position:absolute;top:0;width:5px;height:0;background:linear-gradient(180deg,#e00000,#5a0000 60%,transparent);border-radius:0 0 60% 60%;filter:drop-shadow(0 0 12px rgba(220,0,0,1));animation:drip 4.2s ease-in infinite}
.title-blood:before{left:29%;animation-delay:.9s}
.title-blood:after{left:63%;animation-delay:2.8s;animation-duration:5.4s}
@keyframes drip{0%{height:0;opacity:0}5%{opacity:1}88%{opacity:.95}100%{height:96px;opacity:0}}

.title-kicker{color:#d4b8b2;font-size:10px;letter-spacing:3px;display:flex;align-items:center;justify-content:center;gap:9px}
.record-dot{width:9px;height:9px;border-radius:50%;background:#ff0000;box-shadow:0 0 18px #f00,0 0 36px rgba(255,0,0,.8);animation:recBlink 0.75s steps(2,end) infinite}
@keyframes recBlink{50%{opacity:.1}}
.title-rule{display:flex;justify-content:center;align-items:center;gap:14px;color:#d8cac4;font-size:10px;letter-spacing:2.5px;margin:19px auto 11px}
.title-rule span{width:min(100px,15vw);height:1px;background:linear-gradient(90deg,transparent,#e02222)}
.title-rule span:last-child{transform:scaleX(-1)}
.title-rule b{animation:ruleFade 2.8s ease-in-out infinite}
@keyframes ruleFade{0%,100%{opacity:.35}50%{opacity:1;text-shadow:0 0 20px rgba(255,0,0,1),0 0 44px rgba(200,0,0,.7)}}
.title-sub{color:#9a8686;font-size:10px;letter-spacing:3px;margin:0 0 20px}

.menu-box{max-width:700px;margin:auto;padding:clamp(17px,3vw,28px);border:1px solid #5a2828;border-top:2px solid #b81a1e;border-radius:0;background:linear-gradient(135deg,rgba(14,12,13,.98),rgba(2,2,3,.98));box-shadow:0 25px 80px #000,0 0 60px rgba(170,0,0,.28),inset 0 0 60px rgba(80,0,0,.14);position:relative;animation:boxGlow 4s ease-in-out infinite}
@keyframes boxGlow{0%,100%{box-shadow:0 25px 80px #000,0 0 60px rgba(170,0,0,.28),inset 0 0 60px rgba(80,0,0,.14)}50%{box-shadow:0 25px 80px #000,0 0 90px rgba(220,0,0,.4),inset 0 0 60px rgba(120,0,0,.2)}}
.menu-box:before,.menu-box:after{content:"";position:absolute;width:14px;height:14px;border-color:#d83434;border-style:solid;opacity:.9}
.menu-box:before{left:-2px;top:-2px;border-width:2px 0 0 2px}
.menu-box:after{right:-2px;bottom:-2px;border-width:0 2px 2px 0}
.story-label{color:#c84242;font-size:10px;letter-spacing:3px;text-align:left;margin-bottom:10px}
.story-text{font-size:12px;line-height:1.75;color:#c0b4b0;margin-bottom:15px;border-left:2px solid #d0181e;padding-left:14px;text-align:left}
.story-text strong{color:#ffdada;text-shadow:0 0 12px rgba(255,0,0,.65)}
.title-warning{font-size:9px;letter-spacing:1.1px;color:#ff7878;padding:10px 5px;margin:0 0 13px;border-top:1px solid #502828;border-bottom:1px solid #502828;animation:warningPulse 2s ease-in-out infinite}
@keyframes warningPulse{0%,100%{opacity:.75}50%{opacity:1;text-shadow:0 0 12px rgba(255,0,0,.85)}}
.warning-icon{color:#ff2c2c;padding:0 8px}
.controls-grid{gap:10px 18px;background:rgba(0,0,0,.68);border:1px solid #251b1b;padding:14px 16px;margin-bottom:19px;color:#b8a8a4}
.controls-grid span{color:#f06060;letter-spacing:.6px}
.title-actions{display:flex;justify-content:center;gap:10px;flex-wrap:wrap;position:relative;z-index:50;pointer-events:auto}
.title-actions .btn{position:relative;z-index:51;pointer-events:auto;cursor:pointer}.title-start-btn{background:linear-gradient(#b81018,#5c0508);border:1px solid #f05c5c;box-shadow:0 0 34px rgba(180,0,0,.4),inset 0 1px rgba(255,255,255,.16);min-width:245px;animation:startPulse 2.2s ease-in-out infinite}
@keyframes startPulse{0%,100%{box-shadow:0 0 34px rgba(180,0,0,.4),inset 0 1px rgba(255,255,255,.16)}50%{box-shadow:0 0 60px rgba(255,0,0,.75),inset 0 1px rgba(255,255,255,.24)}}
.title-start-btn span{font-size:11px;margin-right:9px;color:#ffd0d0}
.title-start-btn:hover{background:linear-gradient(#f21e28,#8a0a10);box-shadow:0 0 60px rgba(255,0,0,.85)}
.title-settings-btn{background:#0a0a0b;border-color:#5a4a4a;color:#bbb}
.title-footnote{font-size:8px;color:#8a706e;letter-spacing:2px;margin-top:18px}
.title-stamp{position:absolute;top:22px;z-index:4;color:#8a7270;font-size:8px;line-height:1.8;letter-spacing:1.6px}
.title-stamp-left{left:24px;text-align:left}
.title-stamp-right{right:24px;text-align:right}
.title-bottom-line{position:absolute;bottom:13px;left:24px;right:24px;display:flex;justify-content:space-between;color:#7a6565;font-size:8px;letter-spacing:2px;z-index:4}
.title-bottom-line span:nth-child(2){color:#f02828;animation:recBlink 0.9s steps(2,end) infinite;text-shadow:0 0 14px rgba(255,0,0,1)}
.title-whisper{position:fixed;bottom:52px;left:0;right:0;text-align:center;z-index:4;color:#d03232;font-size:13px;letter-spacing:8px;text-transform:uppercase;opacity:.95;pointer-events:none;text-shadow:0 0 22px rgba(240,0,0,.9),0 0 44px rgba(180,0,0,.6);animation:whisperBlur 3s ease-in-out infinite}
@keyframes whisperBlur{0%,100%{filter:blur(0);opacity:.7}50%{filter:blur(1.4px);opacity:1}}
.title-grain{position:fixed;inset:0;z-index:3;pointer-events:none;opacity:.18;background-image:url("data:image/svg+xml,%3Csvg viewBox='0 0 180 180' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='.92' numOctaves='3' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)' opacity='.35'/%3E%3C/svg%3E");mix-blend-mode:screen;animation:grainShift .12s steps(3,end) infinite}
@keyframes grainShift{0%{transform:translate(0,0)}33%{transform:translate(-2%,1%)}66%{transform:translate(1%,-2%)}100%{transform:translate(0,0)}}
.title-scanlines{position:fixed;inset:0;z-index:3;pointer-events:none;background:repeating-linear-gradient(0deg,transparent 0 2px,rgba(0,0,0,.42) 3px);opacity:.42}

.title-silhouette{position:absolute;z-index:1;right:max(0vw,calc((100vw - 1200px)/2));top:50%;width:clamp(220px,32vw,420px);height:clamp(420px,76vh,740px);opacity:.85;filter:drop-shadow(0 0 60px rgba(200,0,0,.65));pointer-events:none;animation:silhouetteSway 5.5s ease-in-out infinite}
@keyframes silhouetteSway{0%,100%{transform:translateY(-49%) translateX(0) scale(1) rotate(-1.2deg)}25%{transform:translateY(-50%) translateX(-8px) scale(1.02) rotate(0.8deg)}50%{transform:translateY(-51%) translateX(0) scale(1.05) rotate(1.5deg)}75%{transform:translateY(-50%) translateX(8px) scale(1.02) rotate(-0.6deg)}}
.title-silhouette:before{content:"";position:absolute;left:28%;top:14%;width:44%;height:26%;border-radius:48% 48% 30% 30%;background:radial-gradient(ellipse at 50% 58%,#3a2827 0 30%,#030303 78%);border:1px solid #4a2626;box-shadow:0 0 45px #200000,inset 0 0 45px #000}
.title-silhouette:after{content:"";position:absolute;left:6%;top:40%;width:88%;height:58%;background:linear-gradient(90deg,#010101,#2f1e1e 48%,#030303);clip-path:polygon(22% 0,78% 0,100% 100%,0 100%)}
.title-silhouette i{position:absolute;left:34%;top:26%;width:10%;height:3.6%;background:#ff0808;box-shadow:0 0 20px 8px #d00,0 0 46px 20px rgba(220,0,0,.65);z-index:2;transform:rotate(-8deg);animation:eyeGlow 1.8s ease-in-out infinite}
.title-silhouette b{position:absolute;right:31%;top:26%;width:10%;height:3.6%;background:#ff0808;box-shadow:0 0 20px 8px #d00,0 0 46px 20px rgba(220,0,0,.65);z-index:2;transform:rotate(8deg);animation:eyeGlow 1.8s ease-in-out infinite .28s}
@keyframes eyeGlow{0%,100%{opacity:.3;box-shadow:0 0 12px 4px #800}38%{opacity:1;box-shadow:0 0 34px 16px #f00,0 0 70px 28px rgba(220,0,0,.55)}44%{opacity:.05}52%{opacity:1;box-shadow:0 0 34px 16px #f00,0 0 70px 28px rgba(220,0,0,.55)}}
.title-silhouette span{position:absolute;left:34%;top:32%;width:32%;height:13%;background:#000;border:1px solid #4a1818;clip-path:polygon(0 0,100% 0,88% 100%,10% 65%);z-index:3;animation:mouthTwitch 2.2s steps(1,end) infinite}
@keyframes mouthTwitch{0%,78%,100%{transform:scaleY(1)}80%{transform:scaleY(2.4)}83%{transform:scaleY(.6)}86%{transform:scaleY(1.8)}88%{transform:scaleY(.85)}91%{transform:scaleY(2.2)}}
.title-silhouette s{position:absolute;left:0%;top:44%;width:26%;height:46%;background:#0c0606;clip-path:polygon(85% 0,100% 100%,40% 92%,0 44%);z-index:1;animation:clawPulse 2.6s ease-in-out infinite}
.title-silhouette s+s{left:auto;right:0%;transform:scaleX(-1)}
@keyframes clawPulse{0%,100%{opacity:.75}50%{opacity:1;filter:drop-shadow(0 0 12px rgba(220,0,0,.7))}}
.title-silhouette u{position:absolute;left:20%;top:54%;width:60%;height:44%;background:radial-gradient(ellipse,#5a0a0a 0%,transparent 72%);mix-blend-mode:screen;opacity:.7;z-index:2;animation:chestGlow 1.8s ease-in-out infinite}
@keyframes chestGlow{0%,100%{opacity:.4;transform:scale(1)}50%{opacity:.95;transform:scale(1.22)}}
.title-silhouette em{position:absolute;width:5%;height:2.4%;background:#e00000;border-radius:50%;box-shadow:0 0 12px 4px #900;z-index:2;animation:eyeGlow 2.4s ease-in-out infinite .6s}
.title-silhouette em:first-child{left:28%;top:20%}
.title-silhouette em:last-child{right:28%;top:20%;animation-delay:.9s}

@media(max-width:700px){.title-silhouette{right:-60px;opacity:.4}.title-stamp{font-size:7px;top:8px}.title-stamp-left{left:10px}.title-stamp-right{right:10px}.title-bottom-line{left:10px;right:10px;font-size:7px}.title-header{font-size:clamp(36px,10vw,60px)}.title-sub{font-size:8px;letter-spacing:1.5px}.controls-grid{grid-template-columns:1fr 1fr;gap:9px;font-size:9px}.story-text{font-size:11px}.title-warning{line-height:1.6}.title-whisper{font-size:9px;letter-spacing:4px;bottom:38px}.crt-body{grid-template-columns:1fr}}

/* JUMPSCARE */
#jumpscare-overlay{position:absolute;inset:0;background:#020000;z-index:100;display:none;flex-direction:column;justify-content:center;align-items:center;overflow:hidden;isolation:isolate;pointer-events:none;animation:jsShake 0.06s steps(2,end) infinite}
@keyframes jsShake{0%{transform:translate(0,0)}25%{transform:translate(-4px,3px)}50%{transform:translate(3px,-4px)}75%{transform:translate(-2px,2px)}100%{transform:translate(2px,1px)}}
#jumpscare-overlay:before{content:"";position:absolute;inset:0;z-index:9;pointer-events:none;background:repeating-linear-gradient(0deg,transparent 0 2px,rgba(255,255,255,.16) 3px),radial-gradient(ellipse,transparent 10%,rgba(0,0,0,.96) 100%);mix-blend-mode:screen}
.jumpscare-flash{position:absolute;inset:0;background:#fff;opacity:0;z-index:8;pointer-events:none;animation:scareFlash 3s steps(1,end) both}
@keyframes scareFlash{0%{opacity:1;background:#fff}2%{opacity:0;background:#fff}4%{opacity:1;background:#e60000}6%{opacity:0}10%{opacity:.9;background:#ff0000}12%{opacity:0}18%{opacity:.6;background:#e60000}20%{opacity:0}55%{opacity:.7;background:#e60000}58%{opacity:0}100%{opacity:0}}
.jumpscare-static{position:absolute;inset:-30%;z-index:7;pointer-events:none;opacity:.5;background:repeating-linear-gradient(0deg,transparent 0 1px,rgba(255,255,255,.32) 2px 3px);animation:staticJitter .028s steps(2,end) infinite}
@keyframes staticJitter{0%{transform:translate(-3%,1.5%) skewX(2deg)}50%{transform:translate(3%,-1.5%) skewX(-4deg)}100%{transform:translate(-1.5%,3%)}}
#jumpscare-face{position:absolute;inset:0;background:radial-gradient(ellipse at 50% 47%,#8a1418 0,#250406 40%,#000 78%);animation:monsterLunge 3s cubic-bezier(.04,.84,.08,1) both;overflow:hidden;transform-origin:50% 50%;will-change:transform}
@keyframes monsterLunge{
 0%{transform:scale(.008) translateY(22%) rotate(8deg);filter:brightness(10) blur(24px)}
 4%{transform:scale(.18) translateY(10%) rotate(-4deg);filter:brightness(4) blur(8px)}
 9%{transform:scale(1.4) translateY(0) rotate(3deg);filter:brightness(2.4) blur(0)}
 13%{transform:scale(.78) rotate(-5deg);filter:brightness(1.4)}
 19%{transform:scale(1.22) rotate(2deg)}
 26%{transform:scale(.98) rotate(-1.5deg)}
 33%{transform:scale(1.16) rotate(1deg)}
 44%{transform:scale(1.32) rotate(-2deg)}
 58%{transform:scale(1.65) rotate(2.5deg)}
 74%{transform:scale(2.3) rotate(-3deg)}
 88%{transform:scale(3.1) rotate(4deg)}
 100%{transform:scale(4.4) rotate(6deg);filter:brightness(1)}
}
.creature-head{position:absolute;width:min(100vw,980px);height:min(112vh,1120px);left:50%;top:50%;transform:translate(-50%,-50%) rotate(-1.4deg);border-radius:46% 46% 38% 38%/32% 32% 62% 62%;background:radial-gradient(ellipse at 48% 24%,#b0a396 0,#5c5248 22%,#2c1f20 48%,#040303 76%);border:clamp(6px,1.2vw,16px) solid #180b0c;box-shadow:inset 0 0 110px #000,0 0 190px rgba(240,0,0,.6);clip-path:polygon(10% 0,90% 0,100% 34%,90% 78%,70% 100%,30% 100%,10% 78%,0 34%);animation:headThrob .22s ease-in-out infinite alternate}
@keyframes headThrob{from{filter:brightness(.8) contrast(1.2) saturate(1.15)}to{filter:brightness(1.28) contrast(1.45) saturate(1.45)}}
.creature-head:before{content:"";position:absolute;inset:1% 3%;border-radius:inherit;background:repeating-linear-gradient(108deg,transparent 0 42px,rgba(0,0,0,.56) 43px 46px,transparent 48px 76px);opacity:.78}
.creature-head:after{content:"";position:absolute;inset:0;background:radial-gradient(ellipse at center,transparent 22%,rgba(0,0,0,.88) 96%);pointer-events:none}
.creature-veins{position:absolute;inset:3%;background:
 radial-gradient(ellipse at 26% 14%,rgba(170,0,0,.75),transparent 38%),
 radial-gradient(ellipse at 76% 22%,rgba(170,0,0,.7),transparent 38%),
 radial-gradient(ellipse at 50% 80%,rgba(140,0,0,.65),transparent 44%),
 radial-gradient(ellipse at 50% 48%,rgba(110,0,0,.45),transparent 55%),
 repeating-linear-gradient(52deg,transparent 0 24px,rgba(120,0,0,.35) 25px 27px,transparent 28px 50px);
 mix-blend-mode:overlay;opacity:1;z-index:1;pointer-events:none;animation:veinPulse 1.1s ease-in-out infinite}
@keyframes veinPulse{0%,100%{opacity:.75}50%{opacity:1}}
.creature-brow{position:absolute;left:6%;top:20%;width:88%;height:20%;background:linear-gradient(#040304,#3a2426 48%,#040304);clip-path:polygon(0 18%,38% 55%,50% 20%,62% 55%,100% 0,87% 76%,62% 68%,50% 100%,36% 68%,12% 88%);z-index:3}
.creature-eyes{position:absolute;left:10%;top:26%;width:80%;height:16%;display:flex;justify-content:space-between;z-index:4}
.creature-eye{position:relative;width:32%;height:78%;margin-top:3%;background:radial-gradient(ellipse,#fffff6 0 7%,#ff5a2e 14%,#a80000 42%,#040000 72%);border-radius:50% 50% 44% 44%;transform:rotate(-10deg);box-shadow:0 0 44px 18px rgba(255,20,0,.95),inset 0 0 28px #000;overflow:hidden;animation:eyeDilate .8s ease-in-out infinite alternate}
.creature-eye.eye-right{transform:rotate(10deg);animation-delay:.14s}
@keyframes eyeDilate{from{box-shadow:0 0 24px 8px rgba(255,10,0,.75),inset 0 0 28px #000;filter:saturate(1.1)}to{box-shadow:0 0 60px 26px rgba(255,40,0,1),inset 0 0 34px #000;filter:saturate(1.85)}}
.creature-eye i{position:absolute;left:45%;top:1%;width:16%;height:98%;background:#010000;border-radius:50%;box-shadow:0 0 6px #fff}
.eye-cluster{position:absolute;z-index:4;display:flex;gap:8px}
.eye-cluster.left{left:11%;top:43%}
.eye-cluster.right{right:11%;top:43%}
.eye-cluster b{display:block;width:clamp(11px,1.8vw,24px);height:clamp(8px,1.3vw,18px);background:radial-gradient(circle at 45% 40%,#ffe8c0,#ff3a10 40%,#3a0000 80%);border-radius:50%;box-shadow:0 0 22px 9px rgba(240,0,0,.95);animation:eyeDilate 1.3s ease-in-out infinite alternate}
.eye-cluster b:nth-child(2){animation-delay:.3s}
.eye-cluster b:nth-child(3){animation-delay:.6s}
.eye-cluster b:nth-child(4){animation-delay:.9s}
.nose-void{position:absolute;left:41%;top:43%;width:18%;height:17%;background:#030102;clip-path:polygon(48% 0,100% 100%,65% 77%,50% 100%,32% 75%,0 100%);z-index:4}
.creature-mouth{position:absolute;left:11%;top:53%;width:78%;height:39%;z-index:4;background:#020101;border:clamp(6px,1.2vw,14px) solid #100809;border-radius:45% 45% 49% 49%/20% 20% 70% 70%;box-shadow:0 0 60px #000,inset 0 0 80px #6a0000;transform:rotate(1deg);overflow:hidden;animation:jawSnap .34s ease-in-out infinite alternate}
@keyframes jawSnap{from{transform:rotate(1deg) scaleY(1)}to{transform:rotate(1deg) scaleY(1.24)}}
.mouth-black{position:absolute;inset:8% 4%;background:radial-gradient(ellipse at 50% 45%,#420000,#000 72%);border-radius:50%}
.teeth{position:absolute;left:1%;width:98%;display:flex;justify-content:space-around;z-index:2}
.teeth i{display:block;width:0;height:0;border-left:clamp(8px,1.6vw,19px) solid transparent;border-right:clamp(8px,1.6vw,19px) solid transparent;filter:drop-shadow(0 3px 4px #000)}
.teeth-top{top:-1.5%}
.teeth-top i{border-top:clamp(28px,7vh,80px) solid #f0e2c0}
.teeth-bottom{bottom:-1.5%;transform:rotate(180deg)}
.teeth-bottom i{border-top:clamp(22px,5.5vh,60px) solid #d0c0a0}
.tongue-void{position:absolute;left:26%;bottom:-16%;width:48%;height:52%;background:radial-gradient(ellipse,#8a0e16,#1c0005 70%);border-radius:50%;filter:blur(2px);animation:tongueWrithe .85s ease-in-out infinite alternate}
@keyframes tongueWrithe{from{transform:translateY(0) scaleX(1)}to{transform:translateY(-14%) scaleX(1.24)}}
.head-scar{position:absolute;height:22%;width:2px;background:#050405;box-shadow:2px 0 #c04c4c;z-index:3;top:4%}
.scar-one{left:30%;transform:rotate(18deg)}
.scar-two{right:28%;height:18%;transform:rotate(-23deg)}
.head-scar.scar-three{left:48%;top:5%;height:14%;transform:rotate(6deg)}
.head-scar.scar-four{left:22%;top:8%;height:11%;transform:rotate(34deg);box-shadow:2px 0 #9c3030}
.head-spur{position:absolute;width:0;height:0;z-index:3;border-left:clamp(6px,1.2vw,14px) solid transparent;border-right:clamp(6px,1.2vw,14px) solid transparent;border-bottom:clamp(32px,7vh,84px) solid #e0d4b8;filter:drop-shadow(0 0 8px rgba(0,0,0,.9))}
.spur-a{left:5%;top:5%;transform:rotate(-36deg)}
.spur-b{right:5%;top:5%;transform:rotate(36deg)}
.spur-c{left:15%;top:-3%;transform:rotate(-18deg) scale(.75)}
.spur-d{right:15%;top:-3%;transform:rotate(18deg) scale(.75)}
.spur-e{left:8%;top:14%;transform:rotate(-48deg) scale(.55)}
.spur-f{right:8%;top:14%;transform:rotate(48deg) scale(.55)}
.jumpscare-caption{position:absolute;bottom:5%;left:0;right:0;text-align:center;color:#fdf0f0;font-size:clamp(20px,3.8vw,40px);font-weight:900;letter-spacing:clamp(6px,1.4vw,18px);text-shadow:0 0 26px #ff0000,0 0 52px rgba(220,0,0,.85),3px 3px #000;z-index:12;animation:captionGlitch .07s steps(2,end) infinite}
@keyframes captionGlitch{0%{transform:translateX(-5px);opacity:.55}50%{transform:translateX(5px);opacity:1}100%{transform:translateX(0);opacity:.85}}
.jumpscare-blood{position:absolute;inset:0;z-index:6;pointer-events:none;overflow:hidden}
.jumpscare-blood i{position:absolute;top:-5%;width:8px;height:0;background:linear-gradient(180deg,#f01818,#7a0000 60%,#200000);border-radius:0 0 60% 60%;box-shadow:0 0 14px rgba(190,0,0,.9);animation:bloodFall 1.2s cubic-bezier(.5,0,.9,1) forwards}
@keyframes bloodFall{0%{height:0;opacity:1}15%{height:10%}100%{height:126%;opacity:.95}}
@media(max-width:600px){.creature-head{width:118vw;height:100vh}.creature-mouth{top:55%;height:32%}.jumpscare-caption{bottom:4%}}

/* NIGHTMARE PASS: the Warden moves closer in the menu and the scare hits in violent stages. */
/* Christmas event accents. */
#title-screen:after{content:"BLACK CHRISTMAS  •  DECEMBER EVENT";position:absolute;bottom:8%;left:50%;transform:translateX(-50%);color:#9b6737;font:700 10px monospace;letter-spacing:4px;text-shadow:0 0 12px #7b260e;opacity:.8;pointer-events:none}
#title-screen .title-silhouette:after{content:"";position:absolute;top:7%;left:34%;width:30%;height:9%;background:#17120f;clip-path:polygon(25% 0,75% 0,80% 70%,100% 90%,0 90%,20% 70%);filter:drop-shadow(0 0 8px #a40)}
#title-screen.title-screen-horror{animation:titleBgPulse 2.1s ease-in-out infinite;}
#title-screen .title-silhouette{right:clamp(-25px,2vw,32px);width:clamp(260px,39vw,520px);height:clamp(470px,88vh,850px);opacity:.98;filter:drop-shadow(0 0 24px #a00000) drop-shadow(0 0 75px rgba(255,0,0,.75));animation:wardenMenuLurk 6.8s steps(1,end) infinite;}
@keyframes wardenMenuLurk{0%,56%,60%,100%{transform:translateY(-49%) translateX(0) scale(.94) rotate(-1deg)}57%{transform:translateY(-49%) translateX(-10px) scale(1.08) rotate(2deg)}58%{transform:translateY(-49%) translateX(14px) scale(1.16) rotate(-2deg)}59%{transform:translateY(-49%) translateX(-4px) scale(1.04)}61%{transform:translateY(-49%) translateX(0) scale(1.01)}}
#title-screen .title-silhouette:before{background:radial-gradient(ellipse at 50% 58%,#65403d 0 18%,#120707 49%,#000 79%);box-shadow:0 0 80px #a00,inset 0 0 55px #000;border-color:#852020;}
#title-screen .title-silhouette i,#title-screen .title-silhouette b{width:13%;height:4.4%;box-shadow:0 0 42px 18px #f00,0 0 90px 30px rgba(255,0,0,.9);animation:wardenEyes 1.1s steps(2,end) infinite;}
@keyframes wardenEyes{0%,68%,100%{opacity:1;filter:brightness(1)}69%{opacity:0}71%{opacity:1;filter:brightness(2)}74%{opacity:.25}76%{opacity:1;filter:brightness(2.4)}}
#title-screen .title-silhouette span{height:18%;top:31%;background:repeating-linear-gradient(180deg,#000 0 8px,#d9c9b4 9px 12px,#240000 13px 17px);box-shadow:0 0 35px #f00;animation:wardenMouth 1.35s steps(1,end) infinite;}
@keyframes wardenMouth{0%,42%,100%{transform:scaleY(.7) skewX(0)}43%{transform:scaleY(2.6) skewX(5deg)}46%{transform:scaleY(.4)}49%{transform:scaleY(2.1) skewX(-7deg)}53%{transform:scaleY(.8)}}
#title-screen .title-heartbeat{animation:hbPulse .62s ease-in-out infinite;background:radial-gradient(ellipse at 50% 50%,transparent 18%,rgba(255,0,0,.88) 100%)}
#title-screen .title-whisper{animation:whisperBlur 1.15s ease-in-out infinite;text-shadow:0 0 24px #f00,0 0 65px #f00;}
#jumpscare-overlay.scare-active{animation:nightmareShake .035s steps(2,end) infinite;}
#jumpscare-overlay.scare-active #jumpscare-face{animation:nightmareLunge 2.65s cubic-bezier(.04,.84,.08,1) both;}
#jumpscare-overlay.scare-active .jumpscare-flash{animation:nightmareFlash 2.65s steps(1,end) both;}
#jumpscare-overlay.scare-active .jumpscare-static{opacity:.9;animation:staticJitter .018s steps(2,end) infinite;}
#jumpscare-overlay.scare-active .creature-head{filter:contrast(1.8) saturate(1.8) drop-shadow(0 0 45px #f00);}
#jumpscare-overlay.scare-active .creature-eye{box-shadow:0 0 40px 18px #f00,0 0 90px 35px #a00;}
#jumpscare-overlay.scare-active .creature-mouth{animation:mouthNightmare .12s steps(2,end) infinite alternate;}
#jumpscare-overlay.scare-active .jumpscare-caption{font-size:clamp(26px,5vw,58px);letter-spacing:clamp(4px,1.5vw,20px);animation:captionGlitch .035s steps(2,end) infinite;}
@keyframes nightmareShake{0%{transform:translate(0,0) scale(1.02)}25%{transform:translate(-12px,8px) scale(1.04)}50%{transform:translate(10px,-11px) scale(1.01)}75%{transform:translate(-8px,-4px) scale(1.05)}100%{transform:translate(11px,5px) scale(1.02)}}
@keyframes nightmareLunge{0%{transform:scale(.03) translateY(85%);filter:brightness(0) blur(8px)}8%{transform:scale(.42) translateY(22%);filter:brightness(2.8) blur(1px)}13%{transform:scale(.24) translateY(12%);filter:brightness(.25)}20%{transform:scale(.78) translateY(1%);filter:brightness(1.4)}27%{transform:scale(.72) translateX(-3%);filter:brightness(.55)}36%{transform:scale(1.08) translateX(2%);filter:brightness(1.65)}45%{transform:scale(.96);filter:brightness(.55)}56%{transform:scale(1.03);filter:brightness(1)}68%{transform:scale(2.0);filter:brightness(1.6)}82%,100%{transform:scale(2.8);filter:brightness(1)}}
@keyframes nightmareFlash{0%{opacity:1;background:#fff}2%{opacity:0}4%{opacity:1;background:#f00}6%{opacity:0}10%{opacity:.95;background:#fff}12%{opacity:0}17%{opacity:.85;background:#900}19%{opacity:0}33%{opacity:.7;background:#f00}35%{opacity:0}51%{opacity:1;background:#fff}53%{opacity:0}68%{opacity:.9;background:#d00000}70%{opacity:0}100%{opacity:0}}
@keyframes mouthNightmare{from{transform:scaleY(.7) scaleX(1)}to{transform:scaleY(1.22) scaleX(1.08)}}


/* IMMERSIVE PHYSICAL NOTE READER */
#note-reader{position:absolute;inset:0;z-index:40;display:none;align-items:center;justify-content:center;background:radial-gradient(ellipse at center,rgba(25,0,0,.58),rgba(0,0,0,.97) 76%);perspective:1100px;pointer-events:auto;}
#note-reader.open{display:flex;animation:readerFade .22s ease-out both}
@keyframes readerFade{from{opacity:0}to{opacity:1}}
.note-hand{position:absolute;bottom:-5%;left:50%;width:min(78vw,520px);height:min(78vh,690px);transform:translateX(-50%) rotateX(7deg) rotateZ(-1.6deg);filter:drop-shadow(0 20px 32px #000);animation:noteRaise .34s cubic-bezier(.2,.9,.25,1) both;}
@keyframes noteRaise{from{transform:translate(-50%,55%) rotateX(30deg) rotateZ(-8deg) scale(.55);opacity:.15}to{transform:translate(-50%,0) rotateX(7deg) rotateZ(-1.6deg) scale(1);opacity:1}}
.note-paper{height:100%;width:100%;padding:clamp(24px,5vw,52px) clamp(22px,5vw,48px);background:linear-gradient(95deg,rgba(40,22,12,.16),transparent 10%,rgba(60,36,15,.08) 94%),repeating-linear-gradient(0deg,#d8c9a5 0px,#e8ddbd 3px,#dfd0ac 4px);color:#201710;border:1px solid #877452;box-shadow:inset 0 0 40px rgba(55,26,8,.4);overflow:auto;user-select:text;-webkit-user-select:text;}
.note-paper:before{content:'BLACKWOOD SANATORIUM  •  INTERNAL RECORD';display:block;font-size:10px;letter-spacing:2px;border-bottom:1px solid #6f5940;padding-bottom:12px;margin-bottom:22px;color:#59412d}
#note-title{font-size:clamp(17px,2.4vw,25px);font-weight:900;letter-spacing:2px;margin-bottom:20px;text-transform:uppercase;color:#29170f;text-shadow:1px 1px #f3e7c7}
#note-body{white-space:pre-wrap;user-select:text;-webkit-user-select:text;font:clamp(13px,1.5vw,17px)/1.8 'Courier New',monospace;color:#2c2117}
.note-stamp{position:absolute;right:7%;bottom:8%;border:3px solid rgba(112,0,0,.65);color:rgba(112,0,0,.72);padding:7px 12px;transform:rotate(-12deg);font-weight:900;letter-spacing:3px;font-size:12px}
#note-close{position:absolute;top:22px;right:22px;background:#170707;border:1px solid #9d2424;color:#eee;padding:12px 16px;font: bold 11px 'Courier New',monospace;letter-spacing:2px;cursor:pointer;z-index:2}
#note-hint{position:absolute;bottom:16px;left:0;right:0;text-align:center;color:#a8a09a;font-size:10px;letter-spacing:3px}
.title-silhouette{filter:drop-shadow(0 0 28px #f00)!important;animation:wardenTitleLurch 3.7s steps(2,end) infinite!important}
@keyframes wardenTitleLurch{0%,82%,100%{transform:translateY(0) scale(1);filter:brightness(.55)}84%{transform:translateY(-2vh) scale(1.12);filter:brightness(1.8)}86%{transform:translateY(1vh) scale(.97)}88%{transform:translateY(-1vh) scale(1.08);filter:brightness(2)}}
#title-screen.title-screen-horror .title-header{animation:titleTextGlitch 4.2s steps(2,end) infinite;text-shadow:0 0 8px #f00,3px 0 #6b0000,-3px 0 #210000}
@keyframes titleTextGlitch{0%,91%,100%{transform:translate(0);filter:none}92%{transform:translate(5px,-2px);filter:hue-rotate(80deg)}93%{transform:translate(-5px,1px);filter:contrast(2)}94%{transform:translate(0);filter:none}}
#jumpscare-overlay.scare-active{filter:contrast(1.35) saturate(1.6)}
#jumpscare-overlay.scare-active .creature-head{animation:headSnap .09s steps(2,end) infinite alternate!important;filter:contrast(2.2) saturate(2.2) drop-shadow(0 0 65px #ff0000)!important}
@keyframes headSnap{0%{transform:translate(-50%,-50%) scale(.92) rotate(-1deg)}45%{transform:translate(-50%,-50%) scale(1.08) rotate(1.5deg)}72%{transform:translate(-50%,-50%) scale(1.62) rotate(-2deg)}100%{transform:translate(-50%,-50%) scale(1.42) rotate(1.4deg)}}


/* Adaptive touch controls: enabled only on touch-first/mobile devices. */
#mobile-controls{display:none;position:absolute;inset:0;z-index:9;pointer-events:none;touch-action:none;font-family:inherit}
#move-pad{position:absolute;left:max(16px,env(safe-area-inset-left));bottom:max(18px,env(safe-area-inset-bottom));width:142px;height:142px;border:2px solid rgba(210,220,220,.45);border-radius:50%;background:rgba(8,12,14,.36);pointer-events:auto;touch-action:none;box-shadow:inset 0 0 22px #0008}
#move-thumb{position:absolute;left:50%;top:50%;width:58px;height:58px;transform:translate(-50%,-50%);border-radius:50%;background:rgba(170,180,180,.38);border:2px solid rgba(230,235,235,.65);box-shadow:0 0 12px #000}
#touch-look-hint{position:absolute;right:150px;bottom:22px;color:#fff8;font-size:9px;letter-spacing:1px;pointer-events:none}
#mobile-actions{position:absolute;right:max(12px,env(safe-area-inset-right));bottom:max(15px,env(safe-area-inset-bottom));display:grid;grid-template-columns:repeat(2,64px);gap:8px;pointer-events:auto}
.mobile-action{height:54px;min-width:60px;border-radius:13px;border:1px solid rgba(220,230,230,.55);background:rgba(10,12,14,.72);color:#fff;font:bold 10px 'Courier New',monospace;letter-spacing:.5px;box-shadow:0 2px 12px #0008;touch-action:none;user-select:none;-webkit-user-select:none}
.mobile-action:active,.mobile-action.active{background:rgba(130,0,0,.88);border-color:#ff4a4a;transform:scale(.96)}
body.touch-device #mobile-controls{display:block}
body.touch-device #canvas-container{cursor:default;touch-action:none}
body.touch-device #ui-overlay{padding:10px;}
body.touch-device .hud-panel{padding:8px 10px;max-width:min(300px,65vw)}
body.touch-device .hud-title{font-size:10px;letter-spacing:1px}
body.touch-device #objective{font-size:10px}
body.touch-device #stance-indicator{bottom:174px;right:12px;font-size:9px}
body.touch-device #interaction-msg{top:47%;font-size:10px;padding:6px 10px}
body.touch-device .title-content{padding-top:24px;padding-bottom:30px}
body.touch-device .menu-box{padding:14px 12px}
body.touch-device .controls-grid{grid-template-columns:1fr 1fr}
@media(max-width:520px){#move-pad{width:120px;height:120px}#move-thumb{width:48px;height:48px}#mobile-actions{grid-template-columns:repeat(2,58px);gap:6px}.mobile-action{height:48px;min-width:56px;font-size:9px}body.touch-device .hud-panel:nth-child(2){max-width:180px}body.touch-device .meter-label{font-size:8px}}

#elevator-story-screen{position:absolute;inset:0;z-index:60;background:#000;display:none;align-items:center;justify-content:center;padding:32px;text-align:center;color:#eee;font:clamp(17px,2.2vw,27px) 'Courier New',monospace;line-height:1.8;letter-spacing:.05em}
#elevator-story-screen .story-line{max-width:850px;text-shadow:0 0 14px rgba(220,220,220,.2);animation:storyFadeIn 2.2s ease both}
@keyframes storyFadeIn{from{opacity:0;filter:blur(5px)}to{opacity:1;filter:blur(0)}}
</style>
<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>

<style id="blackwood-nightmare-upgrade">
/* The alien ghost: less cute, more uncanny, with a huge face and extra eye/mouth detail. */
#ghost-overlay{background:radial-gradient(ellipse at center,rgba(2,22,22,.12) 0%,rgba(0,0,0,.96) 76%)!important}
#ghost-overlay.on{animation:alienScreenRupture .055s steps(2,end) infinite!important}
#ghost-overlay .alien{width:min(72vh,96vw)!important;height:min(82vh,112vw)!important;opacity:1!important;filter:contrast(1.65) saturate(.55) drop-shadow(0 0 25px rgba(160,255,240,.35)) drop-shadow(0 0 90px rgba(0,0,0,1))!important}
#ghost-overlay .alien .head{background:radial-gradient(ellipse at 48% 26%,#e0e7df 0%,#a3b4aa 24%,#52665f 54%,#101a18 82%,#020303 100%)!important;border-radius:48% 52% 43% 57% / 32% 35% 65% 68%!important;box-shadow:inset 0 0 70px #000,0 0 35px rgba(100,255,230,.25)!important}
#ghost-overlay .alien .head:before{content:"";position:absolute;left:9%;right:9%;top:12%;height:34%;background:repeating-linear-gradient(112deg,transparent 0 17px,rgba(0,0,0,.8) 18px 20px,transparent 21px 33px),radial-gradient(ellipse at 50% 100%,rgba(0,0,0,.9),transparent 70%);clip-path:polygon(0 0,100% 0,85% 100%,64% 72%,50% 100%,31% 72%,12% 100%);opacity:.9}
#ghost-overlay .alien .head:after{content:"";position:absolute;left:31%;top:67%;width:38%;height:23%;background:repeating-linear-gradient(180deg,#050807 0 7px,#d8dfd4 8px 11px,#111 12px 16px);clip-path:polygon(0 0,100% 0,83% 100%,64% 70%,50% 100%,34% 70%,16% 100%);box-shadow:0 0 20px #000;animation:alienJaw 0.11s steps(2,end) infinite alternate}
#ghost-overlay .alien .eye{top:34%!important;width:34%!important;height:22%!important;background:radial-gradient(ellipse at 48% 45%,#030706 0 48%,#0b1715 70%,#728e83 100%)!important;border-radius:50% 50% 42% 42%!important;box-shadow:inset 0 0 24px #000,0 0 10px rgba(150,255,225,.3)!important;overflow:hidden}
#ghost-overlay .alien .eye:after{content:"";position:absolute;left:47%;top:0;width:7%;height:100%;background:#d4fff0;box-shadow:0 0 14px 4px #6dffe0;opacity:.8}
#ghost-overlay .alien .eye.l{left:5%!important;transform:rotate(29deg) scaleY(1.18)!important}
#ghost-overlay .alien .eye.r{right:5%!important;transform:rotate(-29deg) scaleY(1.18)!important}
#ghost-overlay .alien .nose{top:58%!important;width:16%!important;height:7%!important;left:42%!important;background:#030706!important;box-shadow:-18px 3px 0 -3px #101a17,18px 3px 0 -3px #101a17!important;clip-path:polygon(50% 0,100% 100%,62% 70%,50% 100%,34% 70%,0 100%)}
#ghost-overlay .alien .mouth{top:74%!important;left:29%!important;width:42%!important;height:8%!important;background:#000!important;border-radius:4% 4% 45% 45%!important;box-shadow:0 0 24px #000,inset 0 0 14px #07100e!important;animation:alienMouthRipper .09s steps(2,end) infinite alternate!important}
#ghost-overlay .alien:before,#ghost-overlay .alien:after{content:"";position:absolute;top:40%;width:23%;height:65%;z-index:-1;background:repeating-linear-gradient(170deg,#030605 0 9px,#26352e 10px 12px,#010202 13px 18px);filter:drop-shadow(0 0 10px #000);opacity:.95;clip-path:polygon(35% 0,70% 0,100% 45%,76% 60%,96% 100%,47% 78%,0 100%,20% 54%,0 30%);transform-origin:top center}
#ghost-overlay .alien:before{left:-9%;transform:rotate(20deg);animation:alienTendrilL .18s steps(2,end) infinite alternate}
#ghost-overlay .alien:after{right:-9%;transform:scaleX(-1) rotate(20deg);animation:alienTendrilR .14s steps(2,end) infinite alternate}
#ghost-overlay .gtxt{bottom:5%!important;color:#e4fff6!important;font-size:clamp(18px,4vw,40px)!important;letter-spacing:.35em!important;text-shadow:0 0 4px #fff,0 0 22px #64ffe0,0 0 45px #000!important;animation:ghostWords 0.12s steps(2,end) infinite}
@keyframes ghostLunge{0%{transform:scale(.08) translateY(55%) rotate(13deg);opacity:0;filter:blur(16px)}8%{opacity:1}18%{transform:scale(1.15) translateY(0) rotate(-4deg);filter:blur(0)}26%{transform:scale(.85) skewX(9deg)}38%{transform:scale(1.32) rotate(3deg)}52%{transform:scale(1.08) skewX(-10deg)}66%{transform:scale(1.75) rotate(-4deg)}82%{transform:scale(2.35) rotate(5deg);opacity:1}94%{transform:scale(3.3) rotate(-7deg);opacity:.8}100%{transform:scale(4.2) rotate(9deg);opacity:0;filter:blur(2px)}}
@keyframes alienScreenRupture{0%{filter:contrast(1.5);transform:translate(0,0)}25%{filter:contrast(2.3) invert(.08);transform:translate(7px,-3px)}50%{filter:contrast(1.8);transform:translate(-6px,4px)}75%{filter:contrast(2.6) hue-rotate(18deg);transform:translate(4px,2px)}100%{filter:contrast(1.6);transform:translate(-2px,-4px)}}
@keyframes alienJaw{from{transform:scaleY(.65) translateY(-2%)}to{transform:scaleY(1.35) translateY(7%)}}
@keyframes alienMouthRipper{from{transform:scaleY(.7) scaleX(.9)}to{transform:scaleY(2.5) scaleX(1.12)}}
@keyframes alienTendrilL{from{transform:rotate(12deg)}to{transform:rotate(-18deg) translateY(8px)}}
@keyframes alienTendrilR{from{transform:scaleX(-1) rotate(9deg)}to{transform:scaleX(-1) rotate(-22deg) translateY(10px)}}
@keyframes ghostWords{0%,100%{opacity:1;transform:translateX(0)}50%{opacity:.45;transform:translateX(5px) skewX(-8deg)}}
/* Make the Warden's existing silhouette, posture and facial motion more disturbing; no red wall aura. */
.title-silhouette{filter:drop-shadow(0 0 12px #000)!important;animation:wardenNightmareLurch 2.7s steps(2,end) infinite!important}
@keyframes wardenNightmareLurch{0%,73%,100%{transform:translateY(0) scale(1) rotate(-1deg);filter:brightness(.38) contrast(1.5)}75%{transform:translateY(2vh) scale(1.13) rotate(2deg);filter:brightness(1.3) contrast(1.9)}77%{transform:translateY(-1vh) scale(.98) rotate(-3deg)}79%{transform:translateY(1vh) scale(1.2) rotate(1deg);filter:brightness(1.1) contrast(2)}82%{transform:translateY(0) scale(1.04)}}
#jumpscare-overlay.scare-active{animation:nightmareShake .027s steps(2,end) infinite!important;filter:contrast(1.55) saturate(1.8)}
#jumpscare-overlay.scare-active #jumpscare-face{animation:finalPredatorLunge 3.3s cubic-bezier(.02,.9,.06,1) both!important;background:radial-gradient(ellipse at 50% 45%,#c3a99b 0,#5b090f 28%,#180004 57%,#000 83%)!important}
#jumpscare-overlay.scare-active .creature-head{animation:predatorHeadTwitch .075s steps(2,end) infinite alternate!important;filter:contrast(2.2) saturate(1.9) drop-shadow(0 0 65px #a00000)!important}
#jumpscare-overlay.scare-active .creature-mouth{animation:predatorJaw 0.095s steps(2,end) infinite alternate!important}
#jumpscare-overlay.scare-active .jumpscare-flash{animation:finalFlash 3.3s steps(1,end) both!important}
#jumpscare-overlay.scare-active .jumpscare-static{opacity:1!important}
#jumpscare-overlay.scare-active .jumpscare-caption{animation:captionGlitch .028s steps(2,end) infinite!important;text-shadow:0 0 6px #fff,0 0 35px #f00,0 0 70px #a00,4px 4px #000!important}
@keyframes finalPredatorLunge{0%{transform:scale(.004) translateY(38%) rotate(12deg);filter:brightness(12) blur(26px)}4%{transform:scale(.08) translateY(22%) rotate(-9deg);filter:brightness(5) blur(12px)}9%{transform:scale(1.55) rotate(5deg);filter:brightness(2.8) blur(0)}13%{transform:scale(.72) rotate(-7deg)}18%{transform:scale(1.28) rotate(4deg)}24%{transform:scale(.94) rotate(-3deg)}31%{transform:scale(1.42) rotate(5deg)}39%{transform:scale(1.05) rotate(-4deg)}50%{transform:scale(1.72) rotate(3deg)}61%{transform:scale(2.1) rotate(-5deg)}73%{transform:scale(2.8) rotate(4deg)}86%{transform:scale(3.7) rotate(-6deg)}100%{transform:scale(5.2) rotate(8deg);filter:brightness(1.2) blur(0)}}
@keyframes finalFlash{0%{opacity:1;background:#fff}2%{opacity:0}5%{opacity:1;background:#c8fff6}7%{opacity:0}11%{opacity:.95;background:#f00}13%{opacity:0}21%{opacity:.7;background:#fff}23%{opacity:0}36%{opacity:.85;background:#a00}38%{opacity:0}54%{opacity:.6;background:#fff}56%{opacity:0}100%{opacity:0}}
@keyframes predatorHeadTwitch{0%{transform:translate(-50%,-50%) rotate(-4deg) scale(1.03);filter:contrast(1.8)}50%{transform:translate(-48%,-51%) rotate(3deg) scale(1.08);filter:contrast(2.5)}100%{transform:translate(-52%,-49%) rotate(-2deg) scale(1.02);filter:contrast(2)}}
@keyframes predatorJaw{from{transform:rotate(1deg) scaleY(.82)}to{transform:rotate(-2deg) scaleY(1.48)}}
@media(prefers-reduced-motion:reduce){#ghost-overlay.on,#ghost-overlay.on *{animation-duration:.3s!important}.jumpscare-caption{animation-duration:.12s!important}}
</style>

<style id="xmas-style">
/* ===================== BLACK CHRISTMAS OVERRIDES ===================== */
#title-screen .title-silhouette,#title-screen .title-scream{display:none!important}
#xmas-menu-canvas{position:absolute;inset:0;width:100%;height:100%;z-index:1;display:block}
#title-screen{background:#020204!important}
#title-screen:after{content:"BLACK CHRISTMAS  •  DECEMBER EVENT"!important;color:#c8242c!important;text-shadow:0 0 14px #ff1a1a,0 0 3px #000!important;opacity:.9!important;z-index:6}
#title-screen .title-heartbeat{background:radial-gradient(ellipse at 50% 50%,transparent 22%,rgba(150,0,8,.8) 100%)!important}
.xmas-banner{position:relative;margin:2px auto 0;font:900 clamp(13px,2.2vw,22px)/1 Impact,'Arial Narrow',sans-serif;letter-spacing:.55em;color:#e8f1ff;text-shadow:0 0 6px #7fd0ff,0 0 22px #2a8fe0,0 0 4px #000;animation:xmasFrost 3.6s steps(1,end) infinite}
.xmas-banner b{color:#d4121c;text-shadow:0 0 8px #ff1a1a,0 0 26px #a00}
.xmas-banner:after{content:"";position:absolute;left:8%;right:8%;top:100%;height:20px;background:repeating-linear-gradient(90deg,transparent 0 8px,rgba(190,235,255,.85) 9px 11px,transparent 12px 20px);clip-path:polygon(0 0,100% 0,96% 40%,92% 0,88% 80%,84% 0,80% 55%,76% 0,70% 100%,66% 0,60% 50%,56% 0,50% 85%,46% 0,40% 60%,36% 0,30% 100%,26% 0,20% 45%,16% 0,10% 75%,6% 0);opacity:.7;filter:drop-shadow(0 0 6px #6cc8ff)}
@keyframes xmasFrost{0%,90%,100%{opacity:1;filter:none}91%{opacity:.2}93%{opacity:1;filter:brightness(2.2)}95%{opacity:.4}}
#title-screen .title-header span:first-child{color:#eaf3ff!important;text-shadow:0 4px 0 #0b1a2a,0 0 24px #4aa8ff,0 0 60px rgba(70,150,255,.55),6px 6px 0 rgba(0,0,0,.95)!important}
#title-screen .title-header span:last-child{color:#d8141c!important;text-shadow:0 2px 0 #3a0000,0 0 40px rgba(255,0,0,.95),0 0 90px rgba(220,0,0,.75),4px 4px 0 #000!important}
#title-screen .menu-box{background:linear-gradient(135deg,rgba(14,8,10,.78),rgba(2,4,3,.84))!important;border:1px solid #4a2428!important;border-top:4px solid!important;border-image:repeating-linear-gradient(90deg,#a8101a 0 16px,#e6e6e6 16px 32px,#0c6b2c 32px 48px) 1!important;box-shadow:0 25px 80px #000,0 0 70px rgba(150,0,10,.28),inset 0 0 40px rgba(0,0,0,.7)!important;backdrop-filter:blur(2px)}
#title-screen .title-start-btn{background:linear-gradient(#b81018,#4a0508)!important;border:1px solid #ff6a6a!important;box-shadow:0 0 34px rgba(190,0,0,.55),inset 0 1px rgba(255,255,255,.16)!important;animation:xmasBtn 2.2s ease-in-out infinite}
@keyframes xmasBtn{0%,100%{box-shadow:0 0 24px rgba(190,0,0,.45),inset 0 1px rgba(255,255,255,.16)}50%{box-shadow:0 0 60px rgba(255,20,20,.85),inset 0 1px rgba(255,255,255,.16)}}
#title-screen .title-whisper{color:#e03038!important;text-shadow:0 0 22px rgba(255,0,0,.95),0 0 5px #000!important}
#title-screen .title-rule b{color:#f2d8d8!important}

/* ---------- Christmas alien ghost ---------- */
#ghost-overlay{background:radial-gradient(ellipse at center,rgba(40,0,6,.25) 0%,rgba(0,0,0,.97) 74%)!important}
#ghost-overlay .alien{filter:contrast(1.55) saturate(.9) drop-shadow(0 0 28px rgba(255,40,40,.5)) drop-shadow(0 0 90px rgba(0,0,0,1))!important}
#ghost-overlay .alien .head{background:radial-gradient(ellipse at 48% 26%,#f4f7fb 0%,#b9c6d6 22%,#66788d 52%,#18202b 82%,#030407 100%)!important;box-shadow:inset 0 0 70px #000,0 0 40px rgba(255,60,60,.28)!important}
#ghost-overlay .alien .head:before{background:repeating-linear-gradient(112deg,transparent 0 17px,rgba(110,0,10,.85) 18px 20px,transparent 21px 33px),radial-gradient(ellipse at 50% 100%,rgba(0,0,0,.9),transparent 70%)!important}
#ghost-overlay .alien .head:after{content:none!important}
#ghost-overlay .alien .eye{background:radial-gradient(ellipse at 48% 45%,#050000 0 36%,#4a0000 52%,#ff2a1a 78%,#5a0000 100%)!important;box-shadow:inset 0 0 24px #000,0 0 34px rgba(255,30,30,.85)!important}
#ghost-overlay .alien .eye.r{background:radial-gradient(ellipse at 48% 45%,#000500 0 36%,#004a12 52%,#22ff55 78%,#005a1a 100%)!important;box-shadow:inset 0 0 24px #000,0 0 34px rgba(30,255,80,.85)!important}
#ghost-overlay .alien .eye:after{background:#fff!important;box-shadow:0 0 14px 4px #fff!important}
#ghost-overlay .alien:before,#ghost-overlay .alien:after{background:repeating-linear-gradient(170deg,#b0101a 0 14px,#ececec 15px 28px)!important;opacity:.92!important}
#ghost-overlay .gtxt{color:#ff4a4a!important;text-shadow:0 0 4px #fff,0 0 22px #ff1a1a,0 0 45px #000!important}
.alien .santa-hat{position:absolute;z-index:6;left:12%;top:-27%;width:76%;height:40%;background:linear-gradient(180deg,#a8101a,#3d0508);clip-path:polygon(2% 100%,8% 72%,24% 46%,44% 26%,68% 14%,88% 20%,100% 40%,98% 62%,88% 52%,76% 46%,60% 52%,78% 82%,98% 100%);filter:drop-shadow(0 0 14px #000);transform:rotate(-4deg)}
.alien .santa-hat:after{content:"";position:absolute;left:0;right:0;bottom:0;height:24%;background:repeating-linear-gradient(90deg,#e8e4d6 0 9px,#bdb7a4 10px 15px,#a02a2a 16px 18px);clip-path:polygon(0 0,100% 0,100% 70%,94% 100%,88% 66%,80% 100%,72% 68%,62% 100%,54% 66%,44% 100%,34% 68%,24% 100%,14% 70%,6% 100%,0 72%)}
.alien .santa-hat .pom{position:absolute;right:-2%;top:46%;width:17%;height:26%;border-radius:50%;background:radial-gradient(circle at 40% 35%,#fff 0,#d8d4c6 50%,#8a2a2a 100%);box-shadow:0 0 18px rgba(255,220,220,.5);animation:xmasPom .16s steps(2,end) infinite alternate}
@keyframes xmasPom{from{transform:translate(0,0)}to{transform:translate(5px,12px)}}
.alien .tinsel{position:absolute;z-index:3;left:8%;right:8%;bottom:-2%;height:20%;background:repeating-linear-gradient(100deg,#c8101c 0 10px,#0c7a30 11px 20px,#d4af37 21px 24px);clip-path:polygon(0 0,100% 0,92% 70%,84% 40%,76% 100%,66% 45%,56% 100%,46% 42%,36% 100%,26% 48%,16% 100%,8% 60%);filter:drop-shadow(0 0 10px #000);animation:xmasTinsel .12s steps(2,end) infinite alternate}
@keyframes xmasTinsel{from{transform:translateY(0)}to{transform:translateY(7px) skewX(2deg)}}
.alien .fangs{position:absolute;z-index:4;left:22%;top:66%;width:56%;height:26%;background:#050000;clip-path:polygon(0 8%,100% 8%,96% 40%,100% 100%,92% 52%,86% 100%,80% 50%,74% 100%,68% 48%,62% 100%,56% 50%,50% 100%,44% 50%,38% 100%,32% 48%,26% 100%,20% 50%,14% 100%,8% 52%,0 100%,4% 40%);box-shadow:0 0 30px #000;animation:alienJaw .1s steps(2,end) infinite alternate}
.alien .fangs:before{content:"";position:absolute;inset:0;background:repeating-linear-gradient(90deg,transparent 0 7%,#f2eee0 7% 9.5%,#c01220 9.5% 11%,transparent 11% 15%);clip-path:polygon(0 8%,100% 8%,100% 62%,0 62%);opacity:.95}
.alien .xlights{position:absolute;inset:0;z-index:5;pointer-events:none}
.alien .xlights b{position:absolute;width:5.5%;height:7.5%;border-radius:50%;animation:xmasBulb .22s steps(2,end) infinite alternate}
@keyframes xmasBulb{from{opacity:1;filter:brightness(2)}to{opacity:.15;filter:brightness(.5)}}

/* ---------- Warden jumpscare: Santa hat, horns and beard ---------- */
.creature-head .xmas-hat{position:absolute;z-index:7;left:10%;top:1%;width:80%;height:30%;background:linear-gradient(180deg,#a8101a,#3d0508);clip-path:polygon(2% 100%,8% 72%,24% 46%,44% 26%,68% 14%,88% 20%,100% 40%,98% 62%,88% 52%,76% 46%,60% 52%,78% 82%,98% 100%);filter:drop-shadow(0 0 20px #000)}
.creature-head .xmas-hat:after{content:"";position:absolute;left:0;right:0;bottom:0;height:22%;background:repeating-linear-gradient(90deg,#e8e4d6 0 12px,#9d977f 13px 20px,#8a1e1e 21px 24px);clip-path:polygon(0 0,100% 0,100% 70%,94% 100%,88% 66%,80% 100%,72% 68%,62% 100%,54% 66%,44% 100%,34% 68%,24% 100%,14% 70%,6% 100%,0 72%)}
.creature-head .xmas-beard{position:absolute;z-index:6;left:16%;right:16%;bottom:3%;height:30%;background:repeating-linear-gradient(94deg,#e0dccb 0 8px,#8d8776 9px 13px,#a02424 14px 16px,#d2cebd 17px 24px);clip-path:polygon(0 0,100% 0,96% 60%,90% 100%,84% 55%,78% 92%,70% 50%,62% 100%,54% 55%,46% 100%,38% 55%,30% 94%,22% 52%,14% 100%,8% 58%);filter:drop-shadow(0 0 10px #000);opacity:.94}
.creature-head .xmas-lights{position:absolute;z-index:8;left:6%;right:6%;top:36%;height:6%;pointer-events:none}
.creature-head .xmas-lights b{position:absolute;width:3.2%;aspect-ratio:1;border-radius:50%;animation:xmasBulb .1s steps(2,end) infinite alternate}
</style>
<style id="intro-style">
#intro-seq{position:fixed;inset:0;z-index:9999;background:#000;display:flex;align-items:center;justify-content:center;text-align:center;font-family:'Courier New',monospace;transition:opacity 1s ease}
#intro-seq.out{opacity:0;pointer-events:none}
#intro-seq .scr{position:absolute;inset:0;display:flex;flex-direction:column;align-items:center;justify-content:center;opacity:0;transition:opacity 1.1s ease;padding:24px}
#intro-seq .scr.on{opacity:1}
.nb-logo{width:clamp(110px,22vw,200px);height:auto;margin-bottom:26px;filter:drop-shadow(0 0 18px rgba(200,0,16,.6));animation:nbPulse 3s ease-in-out infinite}
@keyframes nbPulse{0%,100%{filter:drop-shadow(0 0 12px rgba(200,0,16,.45))}50%{filter:drop-shadow(0 0 30px rgba(255,30,30,.9))}}
.nb-name{color:#f2eee8;font:900 clamp(22px,5vw,52px)/1 Impact,'Arial Narrow',sans-serif;letter-spacing:.32em;padding-left:.32em;text-shadow:0 0 22px rgba(200,0,16,.55),3px 3px 0 #000}
.nb-line{width:min(340px,60vw);height:2px;margin:18px 0 0;background:linear-gradient(90deg,transparent,#c8101c,transparent)}
.warn-ico{font-size:clamp(40px,8vw,72px);color:#e01820;text-shadow:0 0 24px #f00;margin-bottom:18px;animation:warnBlink 1s steps(2,end) infinite}
@keyframes warnBlink{50%{opacity:.25}}
.warn-title{color:#e01820;font:900 clamp(18px,3.6vw,34px)/1.3 Impact,'Arial Narrow',sans-serif;letter-spacing:.2em;text-shadow:0 0 18px rgba(255,0,0,.7)}
.warn-text{color:#e8e2da;font-size:clamp(13px,2.2vw,20px);letter-spacing:.14em;line-height:1.9;margin-top:18px;max-width:700px}
.warn-skip{position:absolute;bottom:5%;color:#6a5a5a;font-size:11px;letter-spacing:.3em}
</style>
</head>
<body>
<div id="game-container">
  <div id="intro-seq">
  <div class="scr" id="intro-1">
    <svg class="nb-logo" viewBox="0 0 200 220" xmlns="http://www.w3.org/2000/svg" aria-hidden="true">
      <defs><linearGradient id="nbg" x1="0" y1="0" x2="0" y2="1"><stop offset="0" stop-color="#e01824"/><stop offset="1" stop-color="#5a0309"/></linearGradient></defs>
      <path d="M100 6 L186 38 V108 C186 160 146 198 100 214 C54 198 14 160 14 108 V38 Z" fill="#0a0a0c" stroke="url(#nbg)" stroke-width="7"/>
      <path d="M100 22 L170 48 V108 C170 150 138 182 100 196 C62 182 30 150 30 108 V48 Z" fill="none" stroke="#f2eee8" stroke-width="1.5" opacity=".35"/>
      <path d="M58 150 V70 H74 L108 122 V70 H124 V150 H108 L74 98 V150 Z" fill="url(#nbg)"/>
      <path d="M128 70 H146 C158 70 164 77 164 87 C164 93 161 98 156 100 C162 102 166 108 166 116 C166 128 158 136 146 136 H128 Z M144 83 H140 V94 H144 C148 94 150 91 150 88.5 C150 85.5 148 83 144 83 Z M145 107 H140 V123 H145 C150 123 152 119 152 115 C152 110 150 107 145 107 Z" fill="#f2eee8" fill-rule="evenodd" transform="translate(-12 6) scale(.9)"/>
    </svg>
    <div class="nb-name">NEW BROTHERS STUDIO</div><div class="nb-line"></div>
  </div>
  <div class="scr" id="intro-2">
    <div class="warn-ico">⚠</div>
    <div class="warn-title">WARNING</div>
    <div class="warn-text">THIS GAME CONTAINS<br>FLASHING LIGHTS AND VERY LOUD SOUNDS.<br>PLAYER DISCRETION IS ADVISED.</div>
    <div class="warn-skip">CLICK OR PRESS ANY KEY TO CONTINUE</div>
  </div>
</div>

  <div id="canvas-container"></div>
  <button id="fullscreen-btn" onclick="toggleGameFullscreen()">⛶ FULL SCREEN</button>
  <div id="heartbeat-overlay"></div>
  <div id="crosshair"></div>
  <div id="mobile-controls" aria-label="Mobile game controls">
    <div id="move-pad" aria-label="Move joystick"><div id="move-thumb"></div></div>
    <div id="touch-look-hint">DRAG RIGHT SIDE TO LOOK</div>
    <div id="mobile-actions">
      <button class="mobile-action" id="touch-vault">JUMP / VAULT</button>
      <button class="mobile-action" id="touch-interact">INTERACT</button>
      <button class="mobile-action" id="touch-sprint">SPRINT</button>
      <button class="mobile-action" id="touch-crouch">CROUCH</button>
      <button class="mobile-action" id="touch-flashlight">HOLD LIGHT</button>
      <button class="mobile-action" id="touch-throw">THROW ORNAMENT</button>
      <button class="mobile-action" id="touch-pause">PAUSE</button>
    </div>
  </div>
  <div id="interaction-msg">PRESS [E] TO INTERACT</div>
  <div id="shadow-hint" style="position:absolute;left:50%;top:calc(50% + 28px);transform:translateX(-50%);color:#d7d0c5;font:10px monospace;letter-spacing:2px;text-shadow:0 1px 5px #000;pointer-events:none;z-index:6">G / THROW: HURL A GLASS ORNAMENT</div>
  <div id="stance-indicator">STANCE: WALKING</div>

  <div id="ui-overlay">
    <div class="hud-panel">
      <div class="hud-title">BLACKWOOD SANATORIUM - FLOOR B3</div>
      <div id="objective">OBJECTIVE: Recover 6 fuses. Find 5 code notes. Insert fuses at the FUSE BOX. Enter the code at the TERMINAL. Pull the ELEVATOR LEVER.</div>
    </div>
    <div class="hud-panel">
      <div class="meter-container">
        <div class="meter-label"><span>FLASHLIGHT POWER</span><span>HOLD [F] TO CRANK</span></div>
        <div class="meter-bar"><div id="battery-level"></div></div>
      </div>
      <div class="meter-container">
        <div class="meter-label"><span>STAMINA</span><span>HOLD [SHIFT] SPRINT</span></div>
        <div class="meter-bar" id="stamina-bar"><div id="stamina-level"></div></div>
      </div>
    </div>
  </div>

  <!-- TITLE SCREEN -->
  <div id="title-screen" class="full-screen-menu title-screen-horror">
    <canvas id="xmas-menu-canvas" aria-hidden="true"></canvas>
    <div class="title-scream" aria-hidden="true"></div>
    <div class="title-vignette" aria-hidden="true"></div>
    <div class="title-heartbeat" aria-hidden="true"></div>
    <div class="title-grain" aria-hidden="true"></div>
    <div class="title-scanlines" aria-hidden="true"></div>
    <div class="title-silhouette" aria-hidden="true"><u></u><s></s><s></s><em></em><em></em><i></i><b></b><span></span></div>
    <div class="title-stamp title-stamp-left">BLACKWOOD SANATORIUM<br>ARCHIVE TAPE // 03</div>
    <div class="title-stamp title-stamp-right">PATIENT RECORD<br>STATUS: MISSING</div>
    <div class="title-content">
      <div class="title-kicker"><span class="record-dot"></span> RECOVERED SECURITY FOOTAGE — CHRISTMAS EVE 1994</div>
      <div class="xmas-banner">☠ <b>BLACK</b> CHRISTMAS ☠</div>
      <div class="title-header"><span>THE ECHOES</span><span class="title-of">OF</span><span>BLACKWOOD</span></div>
      <div class="title-blood" aria-hidden="true"></div>
      <div class="title-rule"><span></span><b>HE SEES YOU WHEN YOU'RE SLEEPING</b><span></span></div>
      <div class="title-sub">BLACKWOOD SANATORIUM · SUBLEVEL B3 · 12:00 AM · DEC 25</div>
      <div class="menu-box">
        <div class="story-label">CASE FILE 009 — LAST KNOWN ENTRY</div>
        <div class="story-text">Your brother Daniel vanished inside Blackwood Sanatorium. You came back for him. The main elevator is dead. It is Christmas night. The Warden — Silas Crane — is loose below the hospital in a rotted Santa coat, ringing his bells. The treatment left almost nothing human behind. <strong>Insert 6 fuses into the fuse box. Find all 5 code digits and enter the code at the security terminal. Then pull the emergency lever.</strong> Keep quiet. He follows sound. And he opens doors. If you hear bells, run.</div>
        <div class="title-warning"><span class="warning-icon">▲</span> DO NOT RUN UNLESS YOU ARE READY TO BE HEARD <span class="warning-icon">▲</span></div>
        <div class="controls-grid">
          <div><span>[W A S D]</span> MOVE</div>
          <div><span>[MOUSE]</span> LOOK · [P] PAUSE</div>
          <div><span>[SHIFT]</span> SPRINT — MAKES NOISE</div>
          <div><span>[C]</span> CROUCH — MOVE QUIETLY</div>
          <div><span>[SPACE]</span> JUMP / VAULT</div>
          <div><span>[E]</span> INTERACT</div>
          <div><span>[HOLD F]</span> CRANK FLASHLIGHT</div>
          <div><span>[CONSOLE]</span> SECURITY CAMERAS</div>
        </div>
        <div class="title-actions">
          <button class="btn title-start-btn" onclick="startGame()"><span>▶</span> ENTER THE ARCHIVES</button>
          <button class="btn title-settings-btn" onclick="openSettings()">SETTINGS</button>
          <button class="btn title-settings-btn" id="menu-music-btn" onclick="enableMenuMusic()">♫ ENABLE HORROR MUSIC</button>
          <button class="btn title-settings-btn" id="vr-enter-btn" onclick="enterVR()" style="display:none">◉ ENTER VR</button>
        </div>
        <div class="title-footnote">HEADPHONES REQUIRED · NO ONE IS COMING TO HELP YOU</div>
      </div>
    </div>
    <div class="title-whisper" id="title-whisper"></div>
    <div class="title-bottom-line"><span>SANTA CAM 03</span><span>● REC</span><span>FEED CORRUPTED</span></div>
  </div>

  <!-- TERMINAL -->
  <div id="terminal-ui">
    <div class="crt-header">
      <span>SECURITY TERMINAL v3.2</span>
      <span>STATUS: <span id="crt-power-status" style="color:#00ff66;">ONLINE</span></span>
    </div>
    <div class="crt-body">
      <div>
        <div class="cam-monitor">
          <canvas id="cam-canvas" width="300" height="190" class="cam-feed"></canvas>
          <div class="cam-scanlines"></div>
          <div class="cam-label" id="cam-name">CAM 01 - EAST WING</div>
        </div>
        <div class="cam-btn-group">
          <button class="cam-btn active" id="btn-cam1" onclick="switchCam(0)">CAM 1</button>
          <button class="cam-btn" id="btn-cam2" onclick="switchCam(1)">CAM 2</button>
          <button class="cam-btn" id="btn-cam3" onclick="switchCam(2)">CAM 3</button>
        </div>
      </div>
      <div class="console-controls">
        <div>
          <div style="font-size:11px;color:#88cc99;margin-bottom:6px;">REMOTE DOOR OVERRIDE:</div>
          <button class="terminal-btn" onclick="toggleRemoteDoors()">UNLOCK ALL ARCHIVE DOORS</button>
        </div>
        <div>
          <div style="font-size:11px;color:#88cc99;margin-bottom:4px;">ELEVATOR SHAFT 01 CODE:</div>
          <div id="term-hint" style="font-size:11px;color:#ffcc00;margin-bottom:4px;">DIGITS: ? ? ?</div>
          <div class="code-input-group">
            <input type="text" id="term-input" maxlength="5" placeholder="00000" autocomplete="off">
          </div>
          <button class="terminal-btn" onclick="submitTerminalCode()">ENTER CODE</button>
          <button class="terminal-btn" style="background:transparent;color:#888;border:1px solid #444;" onclick="closeTerminal()">EXIT TERMINAL</button>
        </div>
      </div>
    </div>
  </div>

  <!-- IN-GAME PAUSE MENU -->
  <div id="pause-screen" role="dialog" aria-modal="true" aria-label="Paused">
    <div class="pause-title">PAUSED</div>
    <div class="pause-sub">THE WARDEN IS STILL OUT THERE</div>
    <button class="btn" onclick="togglePause(false)">RESUME GAME</button>
    <button class="btn title-settings-btn" onclick="openPauseSettings()">SETTINGS</button>
    <button class="btn title-settings-btn" onclick="returnToMainMenu()">RETURN TO MAIN MENU</button>
    <div class="pause-sub">PRESS [P] TO RESUME</div>
  </div>

  <!-- SETTINGS -->
  <div id="settings-screen" class="full-screen-menu" style="display:none;z-index:40">
    <div class="title-header" id="settings-title" style="font-size:30px;transform:none;animation:none">SETTINGS</div>
    <div class="menu-box" style="max-width:460px;text-align:left">
      <label class="set-row">MOUSE SENSITIVITY <span id="v-sens"></span><input type="range" id="s-sens" min="0.2" max="3" step="0.1" value="1" oninput="applySettings()"></label>
      <label class="set-row">VOLUME <span id="v-vol"></span><input type="range" id="s-vol" min="0" max="1" step="0.05" value="1" oninput="applySettings()"></label>
      <label class="set-row">FIELD OF VIEW <span id="v-fov"></span><input type="range" id="s-fov" min="60" max="100" step="1" value="75" oninput="applySettings()"></label>
      <label class="set-row">BRIGHTNESS <span id="v-bright"></span><input type="range" id="s-bright" min="0.6" max="2.5" step="0.05" value="1.25" oninput="applySettings()"></label>
      <label class="set-row">GRAPHICS <select id="s-quality" onchange="userQuality=true;setQuality(+this.value)" style="width:100%;margin-top:6px;background:#111;color:#fff;border:1px solid #444;padding:6px"><option value="2">HIGH</option><option value="1">MEDIUM (no shadows)</option><option value="0">LOW (fastest)</option><option value="-1">SCHOOL CHROMEBOOK EDITION (smoothest)</option></select></label>
      <label class="set-row"><input type="checkbox" id="s-invert" onchange="applySettings()"> INVERT MOUSE Y</label>
      <div style="text-align:center"><button class="btn" id="settings-back" onclick="closeSettings()">BACK</button></div>
    </div>
  </div>

  <div id="note-reader" aria-modal="true" role="dialog" aria-label="Recovered note">
    <button id="note-close" type="button" onclick="closeNoteReader()">[ E ] PUT NOTE DOWN</button>
    <div class="note-hand"><div class="note-paper"><div id="note-title">RECOVERED DOCUMENT</div><div id="note-body"></div><div class="note-stamp">EVIDENCE</div></div></div>
    <div id="note-hint">HOLDING DOCUMENT • PRESS E OR ESC TO LOWER IT</div>
  </div>
  <!-- JUMPSCARE -->
  <div id="jumpscare-overlay" aria-label="The Warden has caught you" aria-hidden="true">
    <div class="jumpscare-flash"></div>
    <div class="jumpscare-static"></div>
    <div class="jumpscare-blood" aria-hidden="true">
      <i style="left:4%;animation-delay:.02s"></i>
      <i style="left:14%;animation-delay:.22s"></i>
      <i style="left:25%;animation-delay:.08s"></i>
      <i style="left:37%;animation-delay:.28s"></i>
      <i style="left:50%;animation-delay:.05s"></i>
      <i style="left:62%;animation-delay:.18s"></i>
      <i style="left:74%;animation-delay:.32s"></i>
      <i style="left:85%;animation-delay:.12s"></i>
      <i style="left:94%;animation-delay:.26s"></i>
    </div>
    <div id="jumpscare-face">
      <div class="creature-head">
        <div class="xmas-hat"></div><div class="xmas-beard"></div><div class="xmas-lights"><b style="left:0%;top:0px;background:#ff2a2a;box-shadow:0 0 22px 7px #ff2a2a;animation-delay:0.00s"></b><b style="left:9%;top:14px;background:#2aff5a;box-shadow:0 0 22px 7px #2aff5a;animation-delay:0.03s"></b><b style="left:18%;top:4px;background:#ffc23a;box-shadow:0 0 22px 7px #ffc23a;animation-delay:0.06s"></b><b style="left:27%;top:16px;background:#4a7aff;box-shadow:0 0 22px 7px #4a7aff;animation-delay:0.09s"></b><b style="left:36%;top:0px;background:#ff2a2a;box-shadow:0 0 22px 7px #ff2a2a;animation-delay:0.12s"></b><b style="left:45%;top:14px;background:#2aff5a;box-shadow:0 0 22px 7px #2aff5a;animation-delay:0.15s"></b><b style="left:54%;top:4px;background:#ffc23a;box-shadow:0 0 22px 7px #ffc23a;animation-delay:0.18s"></b><b style="left:63%;top:16px;background:#4a7aff;box-shadow:0 0 22px 7px #4a7aff;animation-delay:0.21s"></b><b style="left:72%;top:0px;background:#ff2a2a;box-shadow:0 0 22px 7px #ff2a2a;animation-delay:0.24s"></b><b style="left:81%;top:14px;background:#2aff5a;box-shadow:0 0 22px 7px #2aff5a;animation-delay:0.27s"></b><b style="left:90%;top:4px;background:#ffc23a;box-shadow:0 0 22px 7px #ffc23a;animation-delay:0.30s"></b></div>
        <div class="creature-veins"></div>
        <div class="head-spur spur-a"></div>
        <div class="head-spur spur-b"></div>
        <div class="head-spur spur-c"></div>
        <div class="head-spur spur-d"></div>
        <div class="head-spur spur-e"></div>
        <div class="head-spur spur-f"></div>
        <div class="head-scar scar-one"></div>
        <div class="head-scar scar-two"></div>
        <div class="head-scar scar-three"></div>
        <div class="head-scar scar-four"></div>
        <div class="creature-brow"></div>
        <div class="creature-eyes">
          <div class="creature-eye eye-left"><i></i></div>
          <div class="creature-eye eye-right"><i></i></div>
        </div>
        <div class="eye-cluster left"><b></b><b></b><b></b><b></b></div>
        <div class="eye-cluster right"><b></b><b></b><b></b><b></b></div>
        <div class="nose-void"></div>
        <div class="creature-mouth">
          <div class="mouth-black"></div>
          <div class="teeth teeth-top"><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i></div>
          <div class="teeth teeth-bottom"><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i></div>
          <div class="tongue-void"></div>
        </div>
      </div>
    </div>
    <div class="jumpscare-caption">I HEARD YOU.</div>
  </div>

  <div id="elevator-story-screen" aria-live="polite"><div class="story-line">YOU REALLY THOUGHT YOU WERE GOING TO FIND YOUR BROTHER IN HERE?<br><br>YOU DON'T KNOW WHAT HAPPENED TO THIS PLACE.<br><br>KEEP GOING DEEPER.</div></div>

  <!-- GAME OVER -->
  <div id="gameover-screen">
    <div class="death-title">YOU WERE CONSUMED</div>
    <div class="death-sub">The entity found you in the darkness of Floor B3.</div>
    <button class="btn" onclick="retryGame()">TRY AGAIN</button>
  </div>
</div>

<script>
/* ================== GLOBAL STATE ================== */
var scene, camera, renderer, flashlight, flashlightTarget;
var battery = 100, stamina = 100;
var fusesCollected = 0, notesFound = 0;
var isNoteOpen = false;
var fusesInserted = false, codeEntered = false, leverPulled = false;
var exitUnlocked = false, alarmActive = false, alarmLight;
var currentFloor=1;
var moveForward = false, moveBackward = false, moveLeft = false, moveRight = false;
var isSprinting = false, isCrouching = false, isCranking = false;
var isTerminalOpen = false, isDead = false, gameStarted = false;
var isVaulting = false, vaultProgress = 0, vaultStartPos, vaultEndPos;
var playerVelocityY = 0, isGrounded = true;
var GRAVITY = -22.0, JUMP_STRENGTH = 7.5;
var STAND_HEIGHT = 1.65, CROUCH_HEIGHT = 0.85;
var velocity = new THREE.Vector3(), direction = new THREE.Vector3();
var prevTime = performance.now();
var settings = { sens: 1, vol: 1, fov: 75, bright: 1.25, invertY: false };
var settingsReturnToPause = false;
var quality = 2, userQuality = false, fpsAcc = 0, fpsFrames = 0, warmFrames = 0;
var master, isPaused = false, lastGrowl = 0;
function OUT(){ return master || audioCtx.destination; }
var turnL = false, turnR = false, lookU = false, lookD = false;
var codeDigits = ["?", "?", "?", "?", "?"], secretCode = '41927', stepTimer = 0, lastCrank = 0;

var interactables = [], doors = [], windows = [];
var windowShards = [], glassNoiseTimer = 0, glassNoisePos = new THREE.Vector3();
var touchLookPointer = null, touchLookX = 0, touchLookY = 0, mobileControlsReady = false;
var entityMesh, entityParts = {};
var monsterState = 'patrol';
var monsterTargetPos = new THREE.Vector3(0, 0, 0);
var entityPosition = new THREE.Vector3(15, 0, 2.5);
var monsterStairDirection = 0, monsterStairPhase = 0, monsterUsingStairs = false;
var duckAmount = 0;
var wallShadow=null, shadowState='hidden', shadowTimer=0, shadowPos=new THREE.Vector3(), shadowHome=null, shadowChaseTime=0, shadowProjectiles=[], shadowThrowCooldown=0, shadowLookProgress=0;

var STALK_CHANCE = 0.30;
var stalkTimer = 0, stalkAngle = 0, stalkDir = 1, stalkRadius = 9;
var lastStalkSound = 0, stalkingCooldown = 0;

var lastMonsterPos = new THREE.Vector3(40, 0, 40);
var stuckTimer = 0;

var fuseObjects = [];
var fuseBoxMesh = null, leverMesh = null, elevatorMesh = null;

var securityCams = [], activeCamIdx = 0, camRenderer, camScene;

var audioCtx;
var grainTimer = null, whispersTimer = null, controlsBound = false;

function initAudio(){
  if (!audioCtx) audioCtx = new (window.AudioContext || window.webkitAudioContext)({latencyHint:'interactive'});
  if (audioCtx.state === 'suspended') { var resumed=audioCtx.resume(); if(resumed&&resumed.catch)resumed.catch(function(){}); }
  if (!master) { master = audioCtx.createGain(); master.gain.value = settings.vol; master.connect(audioCtx.destination); }
  // Prime the output path during the user's first tap so the first real effect is not delayed.
  if (!audioPrimed) {
    try { var b=audioCtx.createBuffer(1,1,audioCtx.sampleRate), src=audioCtx.createBufferSource(); src.buffer=b; src.connect(master); src.start(); audioPrimed=true; } catch(e){}
  }
  // Cache the glass-crack noise on audio unlock, not when the player vaults.
  if (!glassShatterBuffer) {
    try {
      var shardLen = Math.floor(audioCtx.sampleRate * 0.72);
      glassShatterBuffer = audioCtx.createBuffer(1, shardLen, audioCtx.sampleRate);
      var shardData = glassShatterBuffer.getChannelData(0);
      for (var si = 0; si < shardLen; si++) {
        var fade = Math.pow(1 - si / shardLen, 2.2);
        shardData[si] = (Math.random() * 2 - 1) * fade;
      }
    } catch(e) {}
  }
}
var audioPrimed = false;
var glassShatterBuffer = null;

function ensureAudioRunning(){
  try {
    initAudio();
    if (audioCtx && audioCtx.state !== 'running') {
      var resumeResult = audioCtx.resume();
      if (resumeResult && resumeResult.catch) resumeResult.catch(function(){});
    }
    if (master && audioCtx && master.context !== audioCtx) {
      master = null;
      initAudio();
    }
  } catch(e) { console.warn('Audio could not be unlocked:', e); }
}
// Browsers require a real user gesture to unlock Web Audio. Unlock on the first
// pointer or keyboard interaction, not only when the title music button is used.
document.addEventListener('pointerdown', function(){ ensureAudioRunning(); }, {passive:true});
document.addEventListener('keydown', function(){ if(gameStarted) ensureAudioRunning(); }, {passive:true});

function playGlassShatterSound(){
  if (!audioCtx || audioCtx.state === 'suspended') ensureAudioRunning();
  if (!audioCtx || isDead) return;
  if (audioCtx.state === 'suspended') { try { var resumePromise=audioCtx.resume(); if(resumePromise&&resumePromise.catch)resumePromise.catch(function(){}); } catch(e){} }
  try {
    var t = audioCtx.currentTime;
    if (glassShatterBuffer) {
      var src = audioCtx.createBufferSource();
      var hp = audioCtx.createBiquadFilter(); hp.type='highpass'; hp.frequency.setValueAtTime(950,t);
      var g = audioCtx.createGain(); g.gain.setValueAtTime(0.0001,t); g.gain.linearRampToValueAtTime(0.48,t+0.008); g.gain.exponentialRampToValueAtTime(0.0001,t+0.72);
      src.buffer=glassShatterBuffer; src.connect(hp); hp.connect(g); g.connect(OUT()); src.start(t);
    } else {
      noiseBurst(0.42, 1500, 0.42, 'highpass');
    }
    // Bright glass tinkling fragments layered over the sharp crack.
    [2100, 2850, 3600, 4450].forEach(function(freq,i){
      var osc=audioCtx.createOscillator(), gain=audioCtx.createGain();
      osc.type='triangle'; osc.frequency.setValueAtTime(freq,t);
      gain.gain.setValueAtTime(0.0001,t); gain.gain.linearRampToValueAtTime(0.13,t+0.004+i*0.012);
      gain.gain.exponentialRampToValueAtTime(0.0001,t+0.12+i*0.045);
      osc.connect(gain); gain.connect(OUT()); osc.start(t+i*0.012); osc.stop(t+0.15+i*0.045);
    });
  } catch(e) {}
}

// Procedural Blackwood menu score: an original, looping horror drone made with Web Audio.
var menuMusic = null;
function startMenuMusic(){
  try {
    initAudio();
    if (audioCtx.state === 'suspended') audioCtx.resume();
    if (menuMusic || gameStarted) return;
    var bus = audioCtx.createGain();
    bus.gain.value = 0.0001;
    bus.connect(OUT());
    var now = audioCtx.currentTime;
    bus.gain.setValueAtTime(0.0001, now);
    bus.gain.linearRampToValueAtTime(0.62, now + 0.07);
    var nodes = [];
    function drone(freq, type, volume, detune){
      var o = audioCtx.createOscillator(), g = audioCtx.createGain(), filter = audioCtx.createBiquadFilter();
      o.type = type; o.frequency.value = freq; o.detune.value = detune || 0;
      filter.type = 'lowpass'; filter.frequency.value = type === 'sawtooth' ? 260 : 520; filter.Q.value = 1.2;
      g.gain.value = volume; o.connect(filter); filter.connect(g); g.connect(bus); o.start();
      nodes.push(o);
    }
    drone(46.25,'sine',0.34,-3);
    drone(55,'triangle',0.30,4);
    drone(73.4,'sawtooth',0.12,-7);
    drone(110,'sine',0.15,2);
    // Slow, uneasy dissonant notes drift in and out like distant metal groaning.
    var sequence = [82.41,77.78,69.3,73.42,65.41,77.78];
    var seqIndex = 0, noteOsc = audioCtx.createOscillator(), noteGain = audioCtx.createGain(), noteFilter = audioCtx.createBiquadFilter();
    noteOsc.type='triangle'; noteOsc.frequency.value=sequence[0]; noteFilter.type='lowpass'; noteFilter.frequency.value=360;
    noteGain.gain.value=0.0001; noteOsc.connect(noteFilter); noteFilter.connect(noteGain); noteGain.connect(bus); noteOsc.start(); noteGain.gain.setValueAtTime(0.09, now + 0.08); nodes.push(noteOsc);
    var noteTimer = setInterval(function(){
      if(!menuMusic || !audioCtx) return;
      seqIndex=(seqIndex+1)%sequence.length;
      var t=audioCtx.currentTime;
      noteOsc.frequency.setTargetAtTime(sequence[seqIndex],t,1.1);
      noteGain.gain.setTargetAtTime(0.18,t,1.0);
      noteGain.gain.setTargetAtTime(0.045,t+3.4,1.2);
    },4800);
    var lfo=audioCtx.createOscillator(), lfoGain=audioCtx.createGain();
    lfo.type='sine'; lfo.frequency.value=0.075; lfoGain.gain.value=0.11;
    lfo.connect(lfoGain); lfoGain.connect(bus.gain); lfo.start(); nodes.push(lfo);
    menuMusic={bus:bus,nodes:nodes,timer:noteTimer,box:null};
    menuMusic.box=xmasMusicBox(bus);
  } catch(e){ console.warn('Menu music unavailable:',e); }
}
function enableMenuMusic(){
  startMenuMusic();
  var b=document.getElementById('menu-music-btn');
  if(b){b.textContent='♫ HORROR MUSIC ON';b.setAttribute('aria-pressed','true');}
}
function stopMenuMusic(){
  if(!menuMusic) return;
  var m=menuMusic; menuMusic=null;
  try{
    clearInterval(m.timer);clearInterval(m.box);
    var t=audioCtx.currentTime;
    m.bus.gain.cancelScheduledValues(t);
    m.bus.gain.setTargetAtTime(0.0001,t,0.22);
    m.nodes.forEach(function(n){try{n.stop(t+1.2);}catch(e){}});
    setTimeout(function(){try{m.bus.disconnect();}catch(e){}},1400);
  }catch(e){}
}
function playSound(freq, type, duration, volume){
  if (!audioCtx || audioCtx.state === 'suspended') ensureAudioRunning();
  volume = volume === undefined ? 0.1 : volume;
  if (!audioCtx || isDead) return;
  if (audioCtx.state === 'suspended') { var r=audioCtx.resume(); if(r&&r.catch)r.catch(function(){}); }
  try {
    var osc = audioCtx.createOscillator();
    var gain = audioCtx.createGain();
    osc.type = type;
    osc.frequency.setValueAtTime(freq, audioCtx.currentTime);
    osc.connect(gain); gain.connect(OUT()); osc.start();
    gain.gain.setValueAtTime(volume, audioCtx.currentTime);
    gain.gain.exponentialRampToValueAtTime(0.0001, audioCtx.currentTime + duration);
    osc.stop(audioCtx.currentTime + duration);
  } catch(e){}
}
function playDoorCreak(){ playSound(110, 'sawtooth', 0.5, 0.1); setTimeout(function(){ playSound(80, 'sine', 0.4, 0.06); }, 120); }
function playThudSound(){ playSound(55, 'sine', 0.3, 0.3); }
function noiseBurst(dur, freq, vol, type){
  if (!audioCtx || audioCtx.state === 'suspended') ensureAudioRunning();
  type = type || 'lowpass';
  if (!audioCtx || isDead) return;
  if (audioCtx.state === 'suspended') { var r=audioCtx.resume(); if(r&&r.catch)r.catch(function(){}); }
  var n = Math.floor(audioCtx.sampleRate * dur);
  var b = audioCtx.createBuffer(1, n, audioCtx.sampleRate);
  var d = b.getChannelData(0);
  for (var i = 0; i < n; i++) d[i] = (Math.random() * 2 - 1) * (1 - i / n);
  var src = audioCtx.createBufferSource(); src.buffer = b;
  var f = audioCtx.createBiquadFilter(); f.type = type; f.frequency.value = freq;
  var g = audioCtx.createGain(); g.gain.value = vol;
  src.connect(f); f.connect(g); g.connect(OUT()); src.start();
}
function playFootstep(sprint, crouch){
  var v = crouch ? 0.05 : sprint ? 0.35 : 0.14;
  noiseBurst(sprint ? 0.13 : 0.1, sprint ? 900 : 500, v);
  playSound(sprint ? 75 : 60, 'sine', 0.12, v * 0.9);
}
function playVaultSound(){ noiseBurst(0.25, 600, 0.18); setTimeout(playThudSound, 300); }
function playCrankSound(){
  if (performance.now() - lastCrank > 130) {
    lastCrank = performance.now();
    noiseBurst(0.04, 700, 0.06, 'bandpass');
    playSound(120, 'sine', 0.06, 0.04);
  }
}
function playWhisperSound(){
  if (!audioCtx || audioCtx.state === 'suspended') ensureAudioRunning();
  if (!audioCtx || isDead) return;
  try {
    var now = audioCtx.currentTime, n = Math.floor(audioCtx.sampleRate * 1.3);
    var b = audioCtx.createBuffer(1, n, audioCtx.sampleRate), d = b.getChannelData(0);
    for (var i = 0; i < n; i++) {
      var env = Math.sin(Math.PI * (i / n)) * (0.6 + 0.4 * Math.sin(i * 0.0021));
      d[i] = (Math.random() * 2 - 1) * env;
    }
    var src = audioCtx.createBufferSource(); src.buffer = b;
    var f = audioCtx.createBiquadFilter(); f.type = 'bandpass'; f.frequency.value = 780; f.Q.value = 1.4;
    var g = audioCtx.createGain(); g.gain.value = 0.08;
    src.connect(f); f.connect(g); g.connect(OUT()); src.start(now);
    setTimeout(function(){ try { noiseBurst(0.9, 1500, 0.05, 'bandpass'); } catch(e){} }, 520);
  } catch(e){}
}
function playChaseScream(){
  if (!audioCtx || isDead) return;
  try {
    var now = audioCtx.currentTime;
    var osc = audioCtx.createOscillator(), g = audioCtx.createGain(), f = audioCtx.createBiquadFilter();
    osc.type = 'sawtooth';
    osc.frequency.setValueAtTime(52, now);
    osc.frequency.exponentialRampToValueAtTime(340, now + 1.2);
    f.type = 'lowpass'; f.frequency.setValueAtTime(420, now);
    g.gain.setValueAtTime(0.0001, now);
    g.gain.exponentialRampToValueAtTime(0.32, now + 0.06);
    g.gain.exponentialRampToValueAtTime(0.0001, now + 1.4);
    osc.connect(f); f.connect(g); g.connect(OUT());
    osc.start(now); osc.stop(now + 1.45);
    noiseBurst(1.1, 260, 0.26, 'lowpass');
  } catch(e){}
}
function playJumpscareSound(){
  if (!audioCtx) return;
  try {
    var now = audioCtx.currentTime;
    var layers = [
      { type: 'sawtooth', from: 48,  to: 2200, vol: 0.62, duration: 2.4 },
      { type: 'square',   from: 36,  to: 20,   vol: 0.5,  duration: 1.9 },
      { type: 'triangle', from: 380, to: 68,   vol: 0.3,  duration: 1.6 },
      { type: 'sawtooth', from: 220, to: 44,   vol: 0.26, duration: 1.4 }
    ];
    layers.forEach(function(layer, index){
      var osc = audioCtx.createOscillator(), gain = audioCtx.createGain(), filter = audioCtx.createBiquadFilter();
      osc.type = layer.type;
      osc.frequency.setValueAtTime(layer.from, now + index * 0.014);
      osc.frequency.exponentialRampToValueAtTime(Math.max(1, layer.to), now + layer.duration);
      filter.type = index === 1 ? 'lowpass' : 'bandpass';
      filter.frequency.setValueAtTime(index === 1 ? 170 : 1900, now);
      if (index !== 1) filter.frequency.exponentialRampToValueAtTime(300, now + 0.9);
      gain.gain.setValueAtTime(0.0001, now);
      gain.gain.exponentialRampToValueAtTime(layer.vol, now + 0.025);
      gain.gain.exponentialRampToValueAtTime(0.0001, now + layer.duration);
      osc.connect(filter); filter.connect(gain); gain.connect(OUT());
      osc.start(now); osc.stop(now + layer.duration + 0.03);
    });
    var n = Math.floor(audioCtx.sampleRate * 1.4);
    var buffer = audioCtx.createBuffer(1, n, audioCtx.sampleRate);
    var data = buffer.getChannelData(0);
    for (var i = 0; i < n; i++) data[i] = (Math.random() * 2 - 1) * Math.pow(1 - i / n, 1.4);
    var noise = audioCtx.createBufferSource(); noise.buffer = buffer;
    var nf = audioCtx.createBiquadFilter(); nf.type = 'highpass'; nf.frequency.value = 560;
    var ng = audioCtx.createGain();
    ng.gain.setValueAtTime(0.0001, now);
    ng.gain.exponentialRampToValueAtTime(0.42, now + 0.012);
    ng.gain.exponentialRampToValueAtTime(0.0001, now + 1.3);
    noise.connect(nf); nf.connect(ng); ng.connect(OUT()); noise.start(now);
  } catch(e){}
}

/* ================== INIT ================== */
function initScene(){
  var container = document.getElementById('canvas-container');
  scene = new THREE.Scene();
  scene.fog = new THREE.FogExp2(0x050810, 0.055);
  camera = new THREE.PerspectiveCamera(75, window.innerWidth / window.innerHeight, 0.1, 1000);
  camera.position.set(0, STAND_HEIGHT, 0);
  camera.rotation.order = "YXZ";

  renderer = new THREE.WebGLRenderer({ antialias: false, alpha: false, powerPreference: "high-performance" });
  renderer.xr.enabled = true;
  renderer.setSize(window.innerWidth, window.innerHeight);
  renderer.shadowMap.enabled = true;
  renderer.shadowMap.type = THREE.PCFSoftShadowMap;
  renderer.outputEncoding = THREE.sRGBEncoding;
  renderer.toneMapping = THREE.ACESFilmicToneMapping;
  renderer.toneMappingExposure = 1.25;
  renderer.setPixelRatio(Math.min(window.devicePixelRatio||1, 1.5));
  container.appendChild(renderer.domElement);

  scene.add(new THREE.AmbientLight(0x2a3552, 0.55));
  alarmLight = new THREE.PointLight(0xff0000, 0, 40);
  alarmLight.position.set(0, 3.2, 0);
  scene.add(alarmLight);

  flashlight = new THREE.SpotLight(0xfff5e6, 4.5, 22, Math.PI / 5.5, 0.4, 1.1);
  flashlight.castShadow = true;
  flashlightTarget = new THREE.Object3D();
  scene.add(flashlightTarget);
  flashlight.target = flashlightTarget;
  scene.add(flashlight);

  buildLevelMap();
  initWallShadow();
  xmasInitSnow();

  var gc = document.createElement('canvas'); gc.width = gc.height = 128;
  var gx = gc.getContext('2d'), gd = gx.createImageData(128, 128);
  for (var i = 0; i < gd.data.length; i += 4) {
    gd.data[i] = gd.data[i+1] = gd.data[i+2] = Math.random() * 255;
    gd.data[i+3] = 26;
  }
  gx.putImageData(gd, 0, 0);
  var oldGrain = document.getElementById('film-grain-overlay');
  if (oldGrain) oldGrain.remove();
  if (grainTimer) clearInterval(grainTimer);
  var grain = document.createElement('div'); grain.id = 'film-grain-overlay';
  grain.style.cssText = 'position:absolute;inset:0;pointer-events:none;z-index:3;background:radial-gradient(circle,rgba(0,0,0,0) 42%,rgba(0,0,0,0.8) 100%),url(' + gc.toDataURL() + ');';
  document.getElementById('game-container').appendChild(grain);
  grainTimer = setInterval(function(){
    grain.style.backgroundPosition = '0 0,' + Math.random() * 128 + 'px ' + Math.random() * 128 + 'px';
  }, 70);

  chooseMonsterSpawn();
  initGhost();
  spawnAnimatedMonster();
  addWardenAntlers();
  addHarvestFloorDecor();
  setupSecurityCameras();
  setupControls();
  initWhispers();
  updateObjective();

  window.addEventListener('resize', onWindowResize);
  renderer.setAnimationLoop(animate);
}

/* ================== LEVEL ================== */
var colliders = [], flickerLights = [];
var stairStepTimer = 0;
var WALL_T = 0.5, WALL_H = 3.6;
var HALF = 50;
var WAYPOINTS = [
  [0,0],[-35,0],[35,0],[0,-35],[0,35],
  [-35,-35],[35,-35],[-35,35],[35,35],
  [-15,-15],[15,-15],[-15,15],[15,15],
  [-38,-15],[38,15],[-15,-38],[15,38],
  [-42,42],[42,42],[-42,-42],[42,-42]
].map(function(a){ return new THREE.Vector3(a[0], 0, a[1]); });
var wallTex;

/* ================== BLACK CHRISTMAS CORE ================== */
var xmasState={bulbs:[],baubles:[],watchers:[],snow:null,snowData:null,wBulbs:[],wBeard:[],wTatters:[],wFingersL:[],wFingersR:[],bellT:0,time:0};

/* ---- Procedural textures: wrapped (seamless) stains, cracks, peeling, mould, grime ---- */
function xTexMake(size,paint,bumpFromSelf){
  var c=document.createElement('canvas');c.width=c.height=size;var g=c.getContext('2d');
  paint(g,size);
  var t=new THREE.CanvasTexture(c);t.wrapS=t.wrapT=THREE.RepeatWrapping;t.anisotropy=8;t.encoding=THREE.sRGBEncoding;return t;
}
function xWrap(g,size,x,y,r,fn){for(var dx=-1;dx<=1;dx++)for(var dy=-1;dy<=1;dy++){var ox=dx*size,oy=dy*size;if(x+ox+r<0||x+ox-r>size||y+oy+r<0||y+oy-r>size)continue;fn(x+ox,y+oy);}}
function xGrime(g,S,o){
  o=o||{};
  // large damp stains
  for(var i=0;i<(o.stains||14);i++){var x=Math.random()*S,y=Math.random()*S,r=30+Math.random()*90;
    xWrap(g,S,x,y,r,function(px,py){var gr=g.createRadialGradient(px,py,0,px,py,r);var br=Math.random()<.18;gr.addColorStop(0,br?'rgba(70,6,10,.38)':'rgba(18,14,8,'+(.14+Math.random()*.22)+')');gr.addColorStop(1,'rgba(0,0,0,0)');g.fillStyle=gr;g.fillRect(px-r,py-r,r*2,r*2);});}
  // vertical water streaks
  for(var k=0;k<(o.streaks||16);k++){var sx=Math.random()*S,sw=2+Math.random()*10,sl=S*(.25+Math.random()*.7),sy=Math.random()*S*.3;
    var lg=g.createLinearGradient(0,sy,0,sy+sl);lg.addColorStop(0,'rgba(0,0,0,0)');lg.addColorStop(.2,'rgba(10,8,6,.3)');lg.addColorStop(1,'rgba(0,0,0,0)');g.fillStyle=lg;g.fillRect(sx,sy,sw,sl);}
  // cracks
  g.lineCap='round';
  for(var c2=0;c2<(o.cracks||7);c2++){var cx=Math.random()*S,cy=Math.random()*S,ang=Math.random()*6.28;g.strokeStyle='rgba(0,0,0,'+(.45+Math.random()*.3)+')';g.lineWidth=.8+Math.random()*1.6;g.beginPath();g.moveTo(cx,cy);
    for(var s=0;s<14;s++){ang+=(Math.random()-.5)*.9;cx+=Math.cos(ang)*(8+Math.random()*14);cy+=Math.sin(ang)*(8+Math.random()*14);g.lineTo(cx,cy);if(Math.random()<.18){g.moveTo(cx,cy);}}g.stroke();}
  // mould speckles
  for(var m=0;m<(o.mould||260);m++){var mx=Math.random()*S,my=Math.random()*S;g.fillStyle='rgba('+(10+Math.random()*20)+','+(25+Math.random()*30)+','+(10+Math.random()*12)+','+(.1+Math.random()*.25)+')';g.beginPath();g.arc(mx,my,.6+Math.random()*2.6,0,6.28);g.fill();}
  // fine grain
  for(var n=0;n<S*S/28;n++){g.fillStyle=Math.random()<.5?'rgba(255,255,255,'+Math.random()*.07+')':'rgba(0,0,0,'+Math.random()*.12+')';g.fillRect(Math.random()*S,Math.random()*S,1+Math.random()*2,1+Math.random()*2);}
}
function xTexWall(){
  return xTexMake(512,function(g,S){
    g.fillStyle='#4a1a1f';g.fillRect(0,0,S,S);
    for(var x=0;x<S;x+=64){g.fillStyle=(x/64)%2?'rgba(120,20,30,.35)':'rgba(10,30,18,.4)';g.fillRect(x,0,32,S);g.fillStyle='rgba(201,162,39,.35)';g.fillRect(x+31,0,2,S);}
    // snowflake and diamond damask motifs
    g.strokeStyle='rgba(225,230,240,.2)';g.lineWidth=1.4;
    for(var yy=32;yy<S;yy+=128)for(var xx=32;xx<S;xx+=64){var ox=(Math.floor(yy/128)%2)*0;g.save();g.translate(xx+ox,yy);for(var a=0;a<6;a++){g.rotate(Math.PI/3);g.beginPath();g.moveTo(0,0);g.lineTo(0,14);g.moveTo(0,8);g.lineTo(4,12);g.moveTo(0,8);g.lineTo(-4,12);g.stroke();}g.restore();}
    g.strokeStyle='rgba(201,162,39,.18)';for(var d=0;d<S;d+=64){g.beginPath();g.moveTo(d,64);g.lineTo(d+32,96);g.lineTo(d,128);g.lineTo(d-32,96);g.closePath();g.stroke();}
    xGrime(g,S,{stains:16,streaks:22,cracks:8,mould:320});
    // peeling patches showing bare plaster
    for(var p=0;p<5;p++){var px=Math.random()*S,py=Math.random()*S,pr=14+Math.random()*30;xWrap(g,S,px,py,pr,function(ax,ay){g.fillStyle='rgba(120,112,98,.55)';g.beginPath();for(var q=0;q<9;q++){var an=q/9*6.28,rr=pr*(.6+Math.random()*.5);g.lineTo(ax+Math.cos(an)*rr,ay+Math.sin(an)*rr);}g.closePath();g.fill();g.strokeStyle='rgba(0,0,0,.5)';g.lineWidth=1.5;g.stroke();});}
    // faint smeared handprint
    g.fillStyle='rgba(80,6,10,.4)';g.beginPath();g.ellipse(120,300,16,20,.2,0,6.28);g.fill();for(var f=0;f<4;f++){g.fillRect(104+f*9,262-f%2*4,5,28);}
  });
}
function xTexFloor(){
  return xTexMake(512,function(g,S){
    var T=S/2;
    for(var i=0;i<2;i++)for(var j=0;j<2;j++){var dark=(i+j)%2===0;var v=Math.random()*16;g.fillStyle=dark?'rgb('+(22+v)+','+(48+v)+','+(32+v)+')':'rgb('+(118+v)+','+(112+v)+','+(96+v)+')';g.fillRect(i*T,j*T,T,T);
      var gr=g.createLinearGradient(i*T,j*T,i*T+T,j*T+T);gr.addColorStop(0,'rgba(255,255,255,.08)');gr.addColorStop(1,'rgba(0,0,0,.28)');g.fillStyle=gr;g.fillRect(i*T,j*T,T,T);}
    g.strokeStyle='rgba(6,6,6,.85)';g.lineWidth=5;for(var k=0;k<=2;k++){g.beginPath();g.moveTo(k*T,0);g.lineTo(k*T,S);g.moveTo(0,k*T);g.lineTo(S,k*T);g.stroke();}
    xGrime(g,S,{stains:22,streaks:4,cracks:14,mould:200});
    // melted snow puddles + scuffs + blood drag marks
    for(var p=0;p<5;p++){var px=Math.random()*S,py=Math.random()*S,pr=22+Math.random()*40;xWrap(g,S,px,py,pr,function(ax,ay){var gr=g.createRadialGradient(ax,ay,0,ax,ay,pr);gr.addColorStop(0,'rgba(110,150,175,.32)');gr.addColorStop(1,'rgba(110,150,175,0)');g.fillStyle=gr;g.fillRect(ax-pr,ay-pr,pr*2,pr*2);});}
    g.strokeStyle='rgba(70,5,9,.55)';g.lineWidth=9;g.lineCap='round';g.beginPath();var bx=40,by=420;g.moveTo(bx,by);for(var s=0;s<8;s++){bx+=40;by-=18+Math.random()*10;g.lineTo(bx,by);}g.stroke();
    for(var d=0;d<70;d++){g.fillStyle='rgba(75,5,9,'+(.3+Math.random()*.4)+')';g.beginPath();g.arc(200+Math.random()*90,160+Math.random()*90,.8+Math.random()*3,0,6.28);g.fill();}
    for(var sc=0;sc<40;sc++){g.strokeStyle='rgba(220,220,210,.08)';g.lineWidth=1;g.beginPath();var sx=Math.random()*S,sy=Math.random()*S;g.moveTo(sx,sy);g.lineTo(sx+(Math.random()-.5)*60,sy+(Math.random()-.5)*60);g.stroke();}
  });
}
function xTexCeiling(){
  return xTexMake(512,function(g,S){
    g.fillStyle='#2b2b32';g.fillRect(0,0,S,S);var T=S/2;g.strokeStyle='rgba(0,0,0,.8)';g.lineWidth=5;for(var k=0;k<=2;k++){g.beginPath();g.moveTo(k*T,0);g.lineTo(k*T,S);g.moveTo(0,k*T);g.lineTo(S,k*T);g.stroke();}
    xGrime(g,S,{stains:24,streaks:10,cracks:5,mould:420});
  });
}
function xTexSkin(){
  return xTexMake(256,function(g,S){
    g.fillStyle='#7f8576';g.fillRect(0,0,S,S);
    for(var i=0;i<30;i++){var x=Math.random()*S,y=Math.random()*S,r=10+Math.random()*34;xWrap(g,S,x,y,r,function(px,py){var gr=g.createRadialGradient(px,py,0,px,py,r);var c=Math.random();gr.addColorStop(0,c<.5?'rgba(40,52,48,.45)':'rgba(110,90,80,.32)');gr.addColorStop(1,'rgba(0,0,0,0)');g.fillStyle=gr;g.fillRect(px-r,py-r,r*2,r*2);});}
    g.lineWidth=1.2;for(var v=0;v<26;v++){var vx=Math.random()*S,vy=Math.random()*S,an=Math.random()*6.28;g.strokeStyle='rgba(60,10,20,'+(.35+Math.random()*.3)+')';g.beginPath();g.moveTo(vx,vy);for(var s=0;s<7;s++){an+=(Math.random()-.5)*1.2;vx+=Math.cos(an)*9;vy+=Math.sin(an)*9;g.lineTo(vx,vy);}g.stroke();}
    for(var n=0;n<2200;n++){g.fillStyle='rgba(0,0,0,'+Math.random()*.1+')';g.fillRect(Math.random()*S,Math.random()*S,1,1);}
  });
}
function xTexCoat(){
  return xTexMake(256,function(g,S){
    g.fillStyle='#721219';g.fillRect(0,0,S,S);
    for(var y=0;y<S;y+=3){g.fillStyle='rgba(0,0,0,'+(Math.random()*.12)+')';g.fillRect(0,y,S,1);}
    xGrime(g,S,{stains:18,streaks:12,cracks:3,mould:80});
    for(var b=0;b<9;b++){var bx=Math.random()*S,by=Math.random()*S,br=8+Math.random()*28;xWrap(g,S,bx,by,br,function(px,py){var gr=g.createRadialGradient(px,py,0,px,py,br);gr.addColorStop(0,'rgba(18,0,2,.75)');gr.addColorStop(1,'rgba(18,0,2,0)');g.fillStyle=gr;g.fillRect(px-br,py-br,br*2,br*2);});}
    g.strokeStyle='rgba(210,200,170,.35)';g.setLineDash([6,5]);g.lineWidth=1.5;g.beginPath();g.moveTo(0,90);g.lineTo(S,86);g.stroke();g.setLineDash([]);
  });
}
function xTexFur(){
  return xTexMake(128,function(g,S){
    g.fillStyle='#b8b3a2';g.fillRect(0,0,S,S);
    for(var i=0;i<900;i++){g.strokeStyle=Math.random()<.5?'rgba(255,255,245,.35)':'rgba(70,60,40,.35)';g.lineWidth=1;var x=Math.random()*S,y=Math.random()*S;g.beginPath();g.moveTo(x,y);g.lineTo(x+(Math.random()-.5)*8,y+3+Math.random()*9);g.stroke();}
    for(var b=0;b<7;b++){var bx=Math.random()*S,by=Math.random()*S;var gr=g.createRadialGradient(bx,by,0,bx,by,20);gr.addColorStop(0,'rgba(100,6,10,.6)');gr.addColorStop(1,'rgba(100,6,10,0)');g.fillStyle=gr;g.fillRect(bx-20,by-20,40,40);}
  });
}
// Back-compat shim: the level builder used makeTex(base,tile) for generic tiles.
function makeTex(base,tile){return tile?xTexFloor():xTexWall();}

/* ---- Indoor snowfall (haunted-house dust of falling snow) ---- */
function xmasInitSnow(){
  if(xmasState.snow&&xmasState.snow.parent)xmasState.snow.parent.remove(xmasState.snow);
  var N=900,pos=new Float32Array(N*3),data=new Float32Array(N*2);
  for(var i=0;i<N;i++){pos[i*3]=(Math.random()-.5)*36;pos[i*3+1]=Math.random()*6-2;pos[i*3+2]=(Math.random()-.5)*36;data[i*2]=.25+Math.random()*.6;data[i*2+1]=Math.random()*6.28;}
  var geo=new THREE.BufferGeometry();geo.setAttribute('position',new THREE.BufferAttribute(pos,3));
  var c=document.createElement('canvas');c.width=c.height=32;var g=c.getContext('2d');var r=g.createRadialGradient(16,16,0,16,16,16);r.addColorStop(0,'rgba(255,255,255,1)');r.addColorStop(.4,'rgba(230,240,255,.6)');r.addColorStop(1,'rgba(255,255,255,0)');g.fillStyle=r;g.fillRect(0,0,32,32);
  var mat=new THREE.PointsMaterial({size:.09,map:new THREE.CanvasTexture(c),transparent:true,opacity:.75,depthWrite:false,sizeAttenuation:true,color:0xe8f0ff});
  xmasState.snow=new THREE.Points(geo,mat);xmasState.snow.frustumCulled=false;scene.add(xmasState.snow);xmasState.snowData=data;
}
var _xTmpV=new THREE.Vector3(),_xTmpF=new THREE.Vector3();
function xmasUpdate(delta,now){
  var S=xmasState;S.time+=delta;var t=S.time;
  // bulbs: dying festive strings stutter, candles flicker
  for(var i=0;i<S.bulbs.length;i++){var b=S.bulbs[i],on;
    if(b.candle){on=.7+.3*Math.sin(t*b.spd+b.ph)*Math.sin(t*b.spd*1.7+b.ph*2);}
    else if(b.dead){on=(Math.sin(t*b.spd*2+b.ph)>.93)?1:.04;}
    else{on=Math.sin(t*b.spd+b.ph)>-.35?1:.12;if(Math.sin(t*.7+b.ph)>.985)on=0;}
    b.mesh.material.color.copy(b.col).multiplyScalar(.15+on*.95);b.sprite.material.opacity=.05+on*.55;
  }
  for(var j=0;j<S.baubles.length;j++){var q=S.baubles[j];q.g.rotation.z=Math.sin(t*1.1+q.ph)*q.amp;q.g.rotation.x=Math.cos(t*.9+q.ph)*q.amp*.8;}
  // watchers (snowmen, nutcrackers) turn to face you whenever you are not looking at them
  if(camera){camera.getWorldDirection(_xTmpF);
    for(var w=0;w<S.watchers.length;w++){var o=S.watchers[w];_xTmpV.set(o.g.position.x-camera.position.x,0,o.g.position.z-camera.position.z);var d=_xTmpV.length();if(d>26||d<.01)continue;_xTmpV.normalize();
      var look=_xTmpV.dot(_xTmpF);var ya=Math.atan2(-_xTmpV.x,-_xTmpV.z);
      if(look<.35){o.g.rotation.y=Math.atan2(camera.position.x-o.g.position.x,camera.position.z-o.g.position.z);o.head.rotation.z=Math.sin(t*.8+w)*.12;}
    }
    if(S.snow){S.snow.position.set(camera.position.x,camera.position.y-1.6,camera.position.z);var pa=S.snow.geometry.attributes.position,da=S.snowData;
      for(var n=0;n<pa.count;n++){var y=pa.getY(n)-da[n*2]*delta;var x=pa.getX(n)+Math.sin(t*.6+da[n*2+1])*delta*.25;if(y<-2){y+=6;}pa.setY(n,y);pa.setX(n,x);}pa.needsUpdate=true;}
  }
}

/* ---- Warden gait / combat animation (runs after the legacy rig update, so it wins) ---- */
function xmasWardenAnim(t,dist,moving,state){
  var P=entityParts;if(!P.hips)return;
  var hunt=(state==='hunt'),agg=hunt?1:(state==='stalk'||state==='investigate')?.55:.2;
  var sp=moving?(hunt?9.5:state==='stalk'?6:4.6):1.3;var ph=t*sp;var sw=moving?1:.12;
  P.hips.position.y=1.09+(moving?Math.abs(Math.sin(ph))*.07:Math.sin(t*1.6)*.012);
  P.hips.rotation.z=moving?Math.sin(ph)*.07:Math.sin(t*1.1)*.02;
  P.torso.rotation.x=.24+agg*.32+Math.sin(t*2.2)*.025;
  P.torso.rotation.z=(moving?Math.sin(ph)*.09:0)+Math.sin(t*.9)*.02;
  P.torso.rotation.y=moving?-Math.sin(ph)*.18:Math.sin(t*.7)*.06;
  P.torso.scale.set(1+Math.sin(t*2.4)*.012,1+Math.sin(t*2.4)*.018,1);
  // legs: hip swing + knee fold
  var lh=Math.sin(ph),rh=-Math.sin(ph);
  P.legL.rotation.x=lh*.62*sw;P.legR.rotation.x=rh*.62*sw;
  P.kneeL.rotation.x=Math.max(0,-Math.sin(ph+.9))*1.0*sw+.08;P.kneeR.rotation.x=Math.max(0,Math.sin(ph-.9))*1.0*sw+.08;
  // arms: hanging drag when patrolling, reaching claws when hunting
  var reach=agg>.9?1:agg*.4;
  P.armL.rotation.x=(-1.35*reach)+Math.sin(ph)*.38*sw+Math.sin(t*1.3)*.05;
  P.armR.rotation.x=(-1.1*reach)-Math.sin(ph)*.32*sw+Math.sin(t*1.1+1)*.05;
  P.armL.rotation.z=.12+Math.sin(t*3.1)*.05*agg;P.armR.rotation.z=-.12-Math.sin(t*2.7)*.05*agg;
  P.elbowL.rotation.x=-.35-reach*.7-Math.abs(Math.sin(ph*.5))*.25*sw;P.elbowR.rotation.x=-.3-reach*.5-Math.abs(Math.cos(ph*.5))*.2*sw;
  for(var i=0;i<xmasState.wFingersL.length;i++){var cu=.35+(.5+.5*Math.sin(t*(hunt?13:3)+i*1.3))*(hunt?.9:.4);xmasState.wFingersL[i].rotation.x=cu;xmasState.wFingersR[i].rotation.x=.35+(.5+.5*Math.sin(t*(hunt?12:3.4)+i*1.9+2))*(hunt?.9:.4);}
  // head: slow tilt, sudden snap twitches, and it tracks you
  var snap=Math.max(0,Math.sin(t*1.9)*Math.sin(t*3.3)-.55)*2.2;
  var yaw=0;if(camera){var dx=camera.position.x-entityPosition.x,dz=camera.position.z-entityPosition.z;yaw=Math.atan2(dx,dz)-entityMesh.rotation.y;while(yaw>Math.PI)yaw-=6.283;while(yaw<-Math.PI)yaw+=6.283;yaw=Math.max(-1.0,Math.min(1.0,yaw));}
  P.neck.rotation.y=yaw*.85+snap*.35;
  P.neck.rotation.z=(dist<5?Math.sin(t*10)*.22:Math.sin(t*1.3)*.1)+snap*.45;
  P.neck.rotation.x=-.18-agg*.12+(dist<9?Math.sin(t*17)*.16:Math.sin(t*2)*.04);
  var open=dist<8?.3+Math.abs(Math.sin(t*14))*.55:Math.abs(Math.sin(t*1.7))*.1+snap*.3;
  P.jaw.rotation.x=open;if(P.tongue){P.tongue.scale.z=.6+open*2.2;P.tongue.position.z=.06+open*.06;}
  // soft body: beard, coat tatters, hat tip
  for(var b=0;b<xmasState.wBeard.length;b++){var s=xmasState.wBeard[b];s.rotation.x=Math.sin(t*3+b*.7)*.1+(moving?Math.sin(ph+b)*.18:0)-open*.25;s.rotation.z=Math.sin(t*2.3+b)*.08;}
  for(var c=0;c<xmasState.wTatters.length;c++){var tt=xmasState.wTatters[c];tt.rotation.x=Math.sin(t*2.5+c*1.1)*.14+(moving?-.35*Math.sin(ph*.5+c)*.6-.15:0);tt.rotation.z=Math.sin(t*1.9+c)*.08;}
  if(P.hatMid){P.hatMid.rotation.z=.55+Math.sin(t*2.1)*.12+(moving?Math.sin(ph)*.16:0);P.hatTip.rotation.z=.9+Math.sin(t*2.8+1)*.2;}
  if(P.sackHand){P.sackHand.rotation.z=Math.sin(t*11)*.35*(Math.sin(t*.8)>.3?1:.2);P.sackHand.position.y=.34+Math.max(0,Math.sin(t*.8))*.1;}
  if(P.cane){P.cane.rotation.x=-.18+Math.sin(ph)*.2*sw;}
  // dying Christmas lights on the Warden stutter red / green
  for(var l=0;l<xmasState.wBulbs.length;l++){var wb=xmasState.wBulbs[l];var on=Math.sin(t*(7+l)+l*2.3)>-.25?1:.06;wb.m.material.color.copy(wb.col).multiplyScalar(.2+on*1.0);}
  // jingling bells: you hear him before you see him
  xmasState.bellT-=1/60*(moving?1:.2);
  if(dist<28&&moving&&performance.now()-(xmasState.lastBell||0)>(hunt?260:520)){xmasState.lastBell=performance.now();var vol=Math.max(.01,.075*(1-dist/28));try{playSound(2093+Math.random()*60,'sine',.22,vol);setTimeout(function(){try{playSound(2637+Math.random()*80,'triangle',.18,vol*.7);}catch(e){}},70);}catch(e){}}
}

function wallMat(len, h){
  var t = wallTex.clone(); t.needsUpdate = true; t.repeat.set(len / 3, h / 3);
  return new THREE.MeshStandardMaterial({ map: t, bumpMap: t, bumpScale: 1.6, roughness: 0.92, color: 0xd9d0d0 });
}
function box(w, h, d, x, y, z, mat, collide, collisionFloor, windowRef){
  if (collide === undefined) collide = true;
  var m = new THREE.Mesh(new THREE.BoxGeometry(w, h, d), mat);
  m.position.set(x, y, z);
  m.castShadow = m.receiveShadow = true;
  scene.add(m);
  if (collide) colliders.push({ minX: x - w/2, maxX: x + w/2, minZ: z - d/2, maxZ: z + d/2, floorY: collisionFloor || 0, windowRef: windowRef || null });
  return m;
}
function buildWall(horiz, fixed, from, to, ops, floorBase){
  floorBase = floorBase || 0;
  var P = function(a, b, y0, y1, windowRef){
    if (b - a < 0.01) return;
    var L = b - a, c = (a + b) / 2, h = y1 - y0, m = wallMat(L, h), cl = y0 === 0;
    return horiz ? box(L, h, WALL_T, c, floorBase + y0 + h/2, fixed, m, cl, floorBase, windowRef) : box(WALL_T, h, L, fixed, floorBase + y0 + h/2, c, m, cl, floorBase, windowRef);
  };
  var cur = from;
  ops.sort(function(a,b){ return a.at - b.at; });
  ops.forEach(function(o){
    P(cur, o.at - 1.3, 0, WALL_H);
    if (o.type === 'door') {
      P(o.at - 1.3, o.at + 1.3, 3.0, WALL_H);
      if (horiz) createDoor(o.at, fixed, 0, floorBase);
      else createDoor(fixed, o.at, Math.PI / 2, floorBase);
    } else {
      var wx = horiz ? o.at : fixed, wz = horiz ? fixed : o.at;
      var windowRecord = { type: 'window', position: new THREE.Vector3(wx, floorBase, wz), normal: horiz ? new THREE.Vector3(0, 0, 1) : new THREE.Vector3(1, 0, 0), broken: false, glassMesh: null, floorY: floorBase };
      windows.push(windowRecord);
      // The lower window wall is a real collider only until its glass is broken.
      P(o.at - 1.3, o.at + 1.3, 0, 0.9, windowRecord);
      P(o.at - 1.3, o.at + 1.3, 2.4, WALL_H);
      var glass = new THREE.Mesh(new THREE.BoxGeometry(horiz ? 2.25 : .08, 1.35, horiz ? .08 : 2.25),
        new THREE.MeshBasicMaterial({color:0x182b30,transparent:true,opacity:.23,side:THREE.DoubleSide}));
      glass.position.set(wx, floorBase + 1.65, wz); glass.userData={type:'window',windowRef:windowRecord}; scene.add(glass); interactables.push(glass); windowRecord.glassMesh=glass;
      var frameMat=new THREE.MeshStandardMaterial({color:0x45484a,metalness:.72,roughness:.4});
      for(var fi=0;fi<2;fi++){
        var frame=new THREE.Mesh(new THREE.BoxGeometry(horiz? .1: .12,1.48,horiz? .12:.1),frameMat);
        frame.position.set(wx+(horiz?(fi===0?-1.18:1.18):0),floorBase+1.65,wz+(horiz?0:(fi===0?-1.18:1.18)));scene.add(frame);
      }
      var cap = new THREE.Mesh(new THREE.BoxGeometry(horiz ? 2.6 : 0.7, 0.06, horiz ? 0.7 : 2.6),new THREE.MeshStandardMaterial({ color: 0x6a7076, roughness: 0.5 }));
      cap.position.set(wx, floorBase + 0.93, wz); scene.add(cap);
    }
    cur = o.at + 1.3;
  });
  P(cur, to, 0, WALL_H);
}
function addCeilingLight(x, z, color, intensity){
  var panel = new THREE.Mesh(new THREE.BoxGeometry(1.6, 0.08, 0.4), new THREE.MeshBasicMaterial({ color: color }));
  panel.position.set(x, 3.55, z); scene.add(panel);
  var l = new THREE.PointLight(color, intensity, 16, 1.6);
  l.position.set(x, 3.2, z); scene.add(l);
  flickerLights.push({ l: l, panel: panel, base: intensity, color: color, mode: Math.random() });
}
function cabinets(x, z, n, alongZ){
  var c = document.createElement('canvas'); c.width = 64; c.height = 128;
  var g = c.getContext('2d');
  g.fillStyle = '#3d4a44'; g.fillRect(0, 0, 64, 128);
  g.strokeStyle = '#161c1a'; g.lineWidth = 2;
  g.fillStyle = '#8a8f86';
  for (var i = 0; i < 4; i++) {
    g.strokeRect(3, 3 + i * 31, 58, 29);
    g.fillRect(24, 12 + i * 31, 16, 4);
  }
  var t = new THREE.CanvasTexture(c); t.encoding = THREE.sRGBEncoding;
  var m = new THREE.MeshStandardMaterial({ map: t, roughness: 0.6, metalness: 0.4 });
  for (var k = 0; k < n; k++) {
    if (alongZ) box(0.5, 1.9, 0.9, x, 0.95, z + k, m);
    else box(0.9, 1.9, 0.5, x + k, 0.95, z, m);
  }
}

function buildLevelMap(){
  wallTex = xTexWall();
  var floorTex = xTexFloor(); floorTex.repeat.set(25, 25);
  var floor = new THREE.Mesh(new THREE.PlaneGeometry(100, 100), new THREE.MeshStandardMaterial({ map: floorTex, bumpMap: floorTex, bumpScale: 2.2, roughness: 0.42, metalness: 0.18 }));
  floor.rotation.x = -Math.PI / 2; floor.receiveShadow = true; scene.add(floor);
  // Enlarged lower wing plus a limited upper archive loft, connected by climbable stairs.
  floor.scale.set(1.35,1,1.35);
  var ct = xTexCeiling(); ct.repeat.set(25, 25);
  // Loft floor: a U-shaped plate with the stairwell notch (x 12.5..17.5, z -15..-3) cut out so the
  // stairs rise through it instead of the floor slicing across the treads.
  var loftTex=floorTex.clone(); loftTex.needsUpdate=true; loftTex.repeat.set(.5,.5);
  var loftShape=new THREE.Shape();
  // Correct the loft footprint to match its perimeter walls (x=3..27, z=-27..-3).
  // The previous positive-z polygon left the entire enclosed archive floating over a void.
  [[3,-27],[27,-27],[27,-3],[17.5,-3],[17.5,-15],[12.5,-15],[12.5,-3],[3,-3]].forEach(function(pt,i){ if(i===0) loftShape.moveTo(pt[0],pt[1]); else loftShape.lineTo(pt[0],pt[1]); });
  loftShape.lineTo(3,3);
  var upperFloor=new THREE.Mesh(new THREE.ShapeGeometry(loftShape),new THREE.MeshStandardMaterial({map:loftTex,roughness:.92,side:THREE.DoubleSide}));
  upperFloor.rotation.x=-Math.PI/2; upperFloor.position.y=7.2; upperFloor.receiveShadow=true; scene.add(upperFloor);
  // Enclose the second-floor archive with real wall colliders. The stairway rises into the room,
  // so the entrance stays clear and no staircase is placed across a doorway.
  var upperWallMat=wallMat(24,3.6);
  // Second-floor perimeter. These colliders belong to the upper floor only.
  buildWall(true,-27,3,27,[],7.2);
  buildWall(true,-3,3,12.0,[],7.2); buildWall(true,-3,18.0,27,[],7.2);
  buildWall(false,3,-27,-3,[],7.2); buildWall(false,27,-27,-3,[],7.2);
  // Several decayed archive rooms. Their broken-window openings can be vaulted through.
  // Leave the stair shaft clear through this partition; the left/right windows are vaultable.
  buildWall(true,-10,3,12.2,[{at:8,type:'window'}],7.2);
  buildWall(true,-10,17.8,27,[{at:22,type:'window'}],7.2);
  buildWall(true,-20,3,27,[{at:8,type:'window'},{at:22,type:'window'}],7.2);
  // Keep the central stair landing open while splitting the left and right rooms.
  buildWall(false,15,-27,-17,[{at:-22,type:'window'}],7.2);
  // Expand the upstairs archive into additional connected, decayed rooms.
  // Window openings are interactive and vaultable, just like the existing upstairs windows.
  buildWall(true,-5,3,12.2,[{at:8,type:'door'},{at:10.8,type:'window'}],7.2);
  buildWall(true,-5,17.8,27,[{at:22,type:'door'}],7.2);
  buildWall(false,7,-27,-10,[{at:-23,type:'door'},{at:-15,type:'window'}],7.2);
  buildWall(false,23,-27,-10,[{at:-23,type:'window'},{at:-15,type:'door'}],7.2);
  buildWall(false,10,-20,-10,[{at:-15,type:'window'}],7.2);
  buildWall(false,20,-20,-10,[{at:-15,type:'window'}],7.2);
  // Do not hang a partition over the stair run itself; the landing stays open.
  // A dark ceiling and weak, flickering lamps make the upstairs rooms feel enclosed.
  var upperCeiling=new THREE.Mesh(new THREE.PlaneGeometry(24,24),new THREE.MeshStandardMaterial({map:ct,roughness:1,side:THREE.DoubleSide}));
  upperCeiling.rotation.x=Math.PI/2; upperCeiling.position.set(15,10.85,-15); scene.add(upperCeiling);
  for(var uli=0;uli<4;uli++){
    var ulx=8+(uli%2)*14, ulz= -7-Math.floor(uli/2)*14;
    var upanel=new THREE.Mesh(new THREE.BoxGeometry(1.4,.07,.35),new THREE.MeshBasicMaterial({color:uli%2?0x7b1217:0x9c9990}));
    upanel.position.set(ulx,10.7,ulz);scene.add(upanel);
    var uglow=new THREE.PointLight(uli%2?0x9b0710:0x9eafbd,.28,9,2);uglow.position.set(ulx,10.1,ulz);scene.add(uglow);
    flickerLights.push({l:uglow,panel:upanel,base:.28,color:uli%2?0x9b0710:0x9eafbd,mode:Math.random()});
  }
  // Horror-themed iron-and-rotting-wood stairs, with chipped dark treads and blood-rust streaks.
  var stairMat=new THREE.MeshStandardMaterial({color:0x292426,roughness:1,metalness:.08});
  var railMat=new THREE.MeshStandardMaterial({color:0x171416,metalness:.68,roughness:.72});
  var rustMat=new THREE.MeshStandardMaterial({color:0x651d20,roughness:.95,emissive:0x210306,emissiveIntensity:.35});
  for(var si=0;si<18;si++){
    var sz=2.5-si*1.0, sy=.2+si*.4;
    var tread=new THREE.Mesh(new THREE.BoxGeometry(3.7,.22,1.12),stairMat);
    tread.position.set(15,sy,sz);tread.castShadow=tread.receiveShadow=true;scene.add(tread);
    var riser=new THREE.Mesh(new THREE.BoxGeometry(3.7,.4,.1),stairMat);
    riser.position.set(15,sy-.09,sz+.5);scene.add(riser);
    if(si%3===1){var stain=new THREE.Mesh(new THREE.BoxGeometry(.035,.012,.65),rustMat);stain.position.set(14.15,sy+.12,sz-.08);stain.rotation.y=(si%2?.18:-.18);scene.add(stain);}
    if(si%4===2){var nail=new THREE.Mesh(new THREE.BoxGeometry(.08,.035,.08),railMat);nail.position.set(13.6,sy+.13,sz+.25);scene.add(nail);}
  }
  // Thin sloped handrails + balusters that follow the treads (slope = 7.2 rise over 18 run).
  var stairSlope=Math.atan2(7.2,18), stairLen=Math.sqrt(18*18+7.2*7.2);
  for(var side=-1;side<=1;side+=2){
    var rx=15+side*1.8;
    var handrail=new THREE.Mesh(new THREE.BoxGeometry(.1,.08,stairLen),railMat);
    handrail.position.set(rx,3.6+.97,-6);handrail.rotation.x=stairSlope;scene.add(handrail);
    for(var bi=0;bi<18;bi+=2){
      var bal=new THREE.Mesh(new THREE.BoxGeometry(.06,.86,.06),railMat);
      bal.position.set(rx,.2+bi*.4+.11+.43,2.5-bi);scene.add(bal);
    }
    // Physical rail so nobody walks off the side of the flight. Only active for someone actually on the stairs.
    for(var rs=0;rs<18;rs++){
      colliders.push({minX:rx-.06,maxX:rx+.06,minZ:2-rs,maxZ:3-rs,floorY:0,stairRail:true,minY:rs*.4+.6});
    }
  }
  // Enclose the stair shaft above the ground-floor ceiling so you never see out into the void.
  function shaftWall(x0,x1,z0,z1,y0,y1){
    var w=x1-x0,d=z1-z0,h=y1-y0;
    box(w,h,d,(x0+x1)/2,(y0+y1)/2,(z0+z1)/2,wallMat(Math.max(w,d),h),false);
  }
  shaftWall(12.0,12.5,-15.5,-0.5,3.55,7.18);   // west, lower shaft
  shaftWall(17.5,18.0,-15.5,-0.5,3.55,7.18);   // east, lower shaft
  shaftWall(12.0,12.5,-2.75,-0.5,7.18,10.8);   // west, passes up beside the loft wall gap
  shaftWall(17.5,18.0,-2.75,-0.5,7.18,10.8);   // east
  shaftWall(12.0,18.0,-15.5,-15.0,3.55,7.18);  // north end under the loft floor edge
  shaftWall(12.0,18.0,-0.5,0,3.55,10.8);       // south end of the shaft
  var shaftRoof=new THREE.Mesh(new THREE.PlaneGeometry(6,2.75),new THREE.MeshStandardMaterial({map:ct,roughness:1,side:THREE.DoubleSide}));
  shaftRoof.rotation.x=Math.PI/2; shaftRoof.position.set(15,10.85,-1.375); scene.add(shaftRoof);
  // Safety rails along both sides of the loft stairwell opening.
  for(var le=0;le<2;le++){
    var lx=le===0?12.5:17.5;
    var lrail=new THREE.Mesh(new THREE.BoxGeometry(.08,.08,11.2),railMat);
    lrail.position.set(lx,7.2+.95,-8.6);scene.add(lrail);
    for(var lp=0;lp<6;lp++){var post=new THREE.Mesh(new THREE.BoxGeometry(.07,.95,.07),railMat);post.position.set(lx,7.2+.475,-3.2-lp*2.3);scene.add(post);}
    colliders.push({minX:lx-.08,maxX:lx+.08,minZ:-14.2,maxZ:-3,floorY:7.2});
  }
  // Flickering red warning lamps over the stair landing.
  for(var li=0;li<3;li++){var lamp=new THREE.Mesh(new THREE.BoxGeometry(.22,.12,.12),new THREE.MeshBasicMaterial({color:0x9b1018}));lamp.position.set(10+li*5,7.0,-4.2);scene.add(lamp);var glow=new THREE.PointLight(0x8d0710,.45,5,2);glow.position.set(10+li*5,6.7,-4.2);scene.add(glow);}

  // Ground-floor ceiling with an opening over the stairs so the flight passes through it cleanly.
  var ceilTex = ct.clone(); ceilTex.needsUpdate = true; ceilTex.repeat.set(.25, .25);
  var ceilShape = new THREE.Shape();
  ceilShape.moveTo(-50,-50); ceilShape.lineTo(50,-50); ceilShape.lineTo(50,50); ceilShape.lineTo(-50,50); ceilShape.lineTo(-50,-50);
  var ceilHole = new THREE.Path();
  ceilHole.moveTo(12.5,-15); ceilHole.lineTo(12.5,-0.5); ceilHole.lineTo(17.5,-0.5); ceilHole.lineTo(17.5,-15); ceilHole.lineTo(12.5,-15);
  ceilShape.holes.push(ceilHole);
  var ceiling = new THREE.Mesh(new THREE.ShapeGeometry(ceilShape), new THREE.MeshStandardMaterial({ map: ceilTex }));
  ceiling.rotation.x = Math.PI / 2; ceiling.position.y = WALL_H; scene.add(ceiling);

  // Outer walls
  buildWall(true, -HALF, -HALF, HALF, []);
  buildWall(true, HALF, -HALF, HALF, []);
  buildWall(false, -HALF, -HALF, HALF, []);
  buildWall(false, HALF, -HALF, HALF, []);

  // Vertical dividers
  buildWall(false, -25, -HALF, HALF, [
    { at: -38, type: 'door' }, { at: -30, type: 'window' }, { at: -15, type: 'door' }, { at: 0, type: 'door' }, { at: 15, type: 'door' }, { at: 30, type: 'window' }, { at: 38, type: 'door' }
  ]);
  buildWall(false, 25, -HALF, HALF, [
    { at: -38, type: 'door' }, { at: -30, type: 'window' }, { at: -15, type: 'door' }, { at: 0, type: 'door' }, { at: 15, type: 'door' }, { at: 30, type: 'window' }, { at: 38, type: 'door' }
  ]);

  // Horizontal dividers
  buildWall(true, -25, -HALF, HALF, [
    { at: -38, type: 'door' }, { at: -30, type: 'window' }, { at: -15, type: 'door' }, { at: 0, type: 'door' }, { at: 15, type: 'door' }, { at: 30, type: 'window' }, { at: 38, type: 'door' }
  ]);
  buildWall(true, 25, -HALF, HALF, [
    { at: -38, type: 'door' }, { at: -30, type: 'window' }, { at: -15, type: 'door' }, { at: 0, type: 'door' }, { at: 15, type: 'door' }, { at: 30, type: 'window' }, { at: 38, type: 'door' }
  ]);

  // Sub-dividers creating more rooms in the central zone
  // Restore central room access while keeping the stair-room entrance clear of a door.
  buildWall(false, -12, -25, 25, [{ at: 0, type: 'door' }]);
  buildWall(false, 12, -HALF, -16, []);
  // Leave the stair-room side entrance as a clear, door-free opening.
  // The door itself is moved to the south wall of the stair room, away from the stair flight.
  buildWall(false, 12, -16, -1.3, []);
  buildWall(false, 12, 1.3, 4, []);
  buildWall(false, 12, 4, HALF, []);
  // Keep a stair-width opening around x=15 through the cross-wall at z=-12,
  // while restoring the door into the adjacent central room at x=0.
  buildWall(true, -12, -25, -1.3, []);
  buildWall(true, -12, -1.3, 1.3, [{ at: 0, type: 'door' }]);
  buildWall(true, -12, 1.3, 13.7, []);
  buildWall(true, -12, 16.3, 25, []);
  // Keep the central room door and place a separate entrance into the stair room at x=15, z=12.
  // This door is well south of the first stair tread and cannot obstruct the staircase itself.
  buildWall(true, 12, -25, 25, [{ at: 0, type: 'door' }, { at: 15, type: 'door' }]);

  cabinets(-49.4, -15, 9, true);
  cabinets(49.4, 5, 9, true);
  cabinets(-48, -49.4, 15, false);
  cabinets(48, 49.4, 15, false);
  cabinets(-49.4, 32, 7, true);

  addCeilingLight(0, 0, 0xbfd8ff, 0.9);
  addCeilingLight(-35, 0, 0xbfd8ff, 0.7);
  addCeilingLight(35, 0, 0xbfd8ff, 0.7);
  addCeilingLight(0, -35, 0xbfd8ff, 0.7);
  addCeilingLight(0, 35, 0x62e080, 0.7);
  addCeilingLight(-35, -35, 0xbfd8ff, 0.6);
  addCeilingLight(35, -35, 0xff5a48, 0.6);
  addCeilingLight(-35, 35, 0xff5a48, 0.6);
  addCeilingLight(35, 35, 0xbfd8ff, 0.6);
  addCeilingLight(-18, -18, 0xbfd8ff, 0.5);
  addCeilingLight(18, -18, 0xbfd8ff, 0.5);
  addCeilingLight(-18, 18, 0xbfd8ff, 0.5);
  addCeilingLight(18, 18, 0xbfd8ff, 0.5);
  addCeilingLight(-18, 42, 0x62e080, 0.6);
  addCeilingLight(18, 42, 0x62e080, 0.6);
  addCeilingLight(-42, -18, 0xbfd8ff, 0.5);
  addCeilingLight(42, 18, 0xbfd8ff, 0.5);

  // ===================== BLACK CHRISTMAS: festive decor rotting into nightmare =====================
  xmasState.bulbs.length=0; xmasState.baubles.length=0; xmasState.watchers.length=0;
  var xm={
    red:new THREE.MeshStandardMaterial({color:0x7d0b12,roughness:.55,metalness:.15}),
    redDark:new THREE.MeshStandardMaterial({color:0x3d0508,roughness:.8}),
    green:new THREE.MeshStandardMaterial({color:0x123f21,roughness:.95,flatShading:true}),
    greenDark:new THREE.MeshStandardMaterial({color:0x0a2415,roughness:1,flatShading:true}),
    gold:new THREE.MeshStandardMaterial({color:0xc9a227,roughness:.32,metalness:.85}),
    snow:new THREE.MeshStandardMaterial({color:0xd6e0ea,roughness:1}),
    wood:new THREE.MeshStandardMaterial({color:0x2a1a12,roughness:.9}),
    cloth:new THREE.MeshStandardMaterial({color:0x6a1016,roughness:1}),
    fur:new THREE.MeshStandardMaterial({color:0xc9c4b4,roughness:1}),
    blood:new THREE.MeshStandardMaterial({color:0x3a0408,roughness:.35,metalness:.1,polygonOffset:true,polygonOffsetFactor:-2,polygonOffsetUnits:-2}),
    ice:new THREE.MeshStandardMaterial({color:0xbfe4f5,roughness:.1,metalness:.2,transparent:true,opacity:.62}),
    black:new THREE.MeshStandardMaterial({color:0x0b0b0d,roughness:.9}),
    skin:new THREE.MeshStandardMaterial({color:0xa9a595,roughness:1}),
    ginger:new THREE.MeshStandardMaterial({color:0x6b3a1a,roughness:1}),
    ornaments:[0x9d0f1a,0xc9a227,0x1b3f9a,0x0f6b2e,0xb8b8c8].map(function(c){return new THREE.MeshStandardMaterial({color:c,roughness:.18,metalness:.9});}),
    ribbons:[0xc9a227,0xd8d8d8,0x0f6b2e,0x9d0f1a].map(function(c){return new THREE.MeshStandardMaterial({color:c,roughness:.5});}),
    wraps:[0x7d0b12,0x0f4a25,0x17306b,0x4a1a5a,0x8a6a1a].map(function(c){return new THREE.MeshStandardMaterial({color:c,roughness:.75});})
  };
  var bulbCols=[0xff2a2a,0x2aff5a,0xffc23a,0x4a7aff,0xff2a2a,0x2aff5a];
  var glowTex=(function(){var c=document.createElement('canvas');c.width=c.height=64;var g=c.getContext('2d');var r=g.createRadialGradient(32,32,0,32,32,32);r.addColorStop(0,'rgba(255,255,255,1)');r.addColorStop(.25,'rgba(255,255,255,.55)');r.addColorStop(1,'rgba(255,255,255,0)');g.fillStyle=r;g.fillRect(0,0,64,64);return new THREE.CanvasTexture(c);})();
  var bulbGeo=new THREE.SphereGeometry(.045,6,5);
  function xBulb(x,y,z,col,dead){
    var m=new THREE.Mesh(bulbGeo,new THREE.MeshBasicMaterial({color:col}));m.position.set(x,y,z);scene.add(m);
    var sp=new THREE.Sprite(new THREE.SpriteMaterial({map:glowTex,color:col,transparent:true,opacity:.55,blending:THREE.AdditiveBlending,depthWrite:false}));
    sp.scale.set(.5,.5,.5);sp.position.set(x,y,z);scene.add(sp);
    xmasState.bulbs.push({mesh:m,sprite:sp,col:new THREE.Color(col),ph:Math.random()*100,dead:!!dead,spd:1.5+Math.random()*3});
  }
  function xCurve(pts,rad,mat,bulbs,deadChance){
    var curve=new THREE.CatmullRomCurve3(pts);
    var tube=new THREE.Mesh(new THREE.TubeGeometry(curve,pts.length*6,rad,5,false),mat);tube.castShadow=false;scene.add(tube);
    for(var i=0;i<bulbs;i++){var p=curve.getPoint((i+.5)/bulbs);xBulb(p.x,p.y-.05,p.z,bulbCols[i%bulbCols.length],Math.random()<(deadChance||.25));}
  }
  function xSag(x0,z0,x1,z1,y,sag,n){var pts=[];for(var i=0;i<=n;i++){var t=i/n;pts.push(new THREE.Vector3(x0+(x1-x0)*t,y-Math.sin(t*Math.PI)*sag,z0+(z1-z0)*t));}return pts;}
  function xTree(x,y,z,sc,lit){
    var g=new THREE.Group();g.position.set(x,y,z);g.scale.setScalar(sc);scene.add(g);
    var trunk=new THREE.Mesh(new THREE.CylinderGeometry(.09,.13,.5,6),xm.wood);trunk.position.y=.25;g.add(trunk);
    var tiers=[[1.05,1.1,.7],[.82,1.0,1.4],[.58,.95,2.05],[.34,.8,2.65]];
    tiers.forEach(function(t,i){var c=new THREE.Mesh(new THREE.ConeGeometry(t[0],t[1],9),i%2?xm.greenDark:xm.green);c.position.y=t[2];c.castShadow=true;g.add(c);
      for(var k=0;k<5;k++){var a=Math.random()*6.28,r=t[0]*(.55+Math.random()*.25),hy=t[2]-t[1]*.3+Math.random()*.2;
        var o=new THREE.Mesh(new THREE.SphereGeometry(.07,7,6),xm.ornaments[(i+k)%xm.ornaments.length]);o.position.set(Math.cos(a)*r*.75,hy,Math.sin(a)*r*.75);g.add(o);}
      for(var b=0;b<4;b++){var a2=Math.random()*6.28,r2=t[0]*.6;var wx=x+Math.cos(a2)*r2*.8*sc,wz=z+Math.sin(a2)*r2*.8*sc;
        xBulb(wx,y+(t[2]-t[1]*.25)*sc,wz,bulbCols[(i*4+b)%bulbCols.length],Math.random()<.3);}
    });
    var star=new THREE.Mesh(new THREE.OctahedronGeometry(.17,0),new THREE.MeshBasicMaterial({color:0xffd040}));star.position.y=3.1;star.rotation.z=.5;star.scale.set(1,1,.35);g.add(star);
    // snow-dusted, blood-spattered skirt
    var skirt=new THREE.Mesh(new THREE.CylinderGeometry(.7,1.0,.06,12),xm.snow);skirt.position.y=.03;g.add(skirt);
    var pool=new THREE.Mesh(new THREE.CircleGeometry(.55*sc,10),xm.blood);pool.rotation.x=-Math.PI/2;pool.position.set(x+.5*sc,y+.025,z+.4*sc);scene.add(pool);
    if(lit){var pl=new THREE.PointLight(lit,.55,7,2);pl.position.set(x,y+1.6*sc,z);scene.add(pl);flickerLights.push({l:pl,panel:null,base:.55,color:lit,mode:Math.random()});}
  }
  function xPresent(x,y,z,w,h,d,rot){
    var g=new THREE.Group();g.position.set(x,y,z);g.rotation.y=rot||0;scene.add(g);
    var wrap=xm.wraps[Math.floor(Math.random()*xm.wraps.length)],rib=xm.ribbons[Math.floor(Math.random()*xm.ribbons.length)];
    var b=new THREE.Mesh(new THREE.BoxGeometry(w,h,d),wrap);b.position.y=h/2;b.castShadow=true;g.add(b);
    var r1=new THREE.Mesh(new THREE.BoxGeometry(w+.01,h+.01,d*.16),rib);r1.position.y=h/2;g.add(r1);
    var r2=new THREE.Mesh(new THREE.BoxGeometry(w*.16,h+.012,d+.01),rib);r2.position.y=h/2;g.add(r2);
    var bow=new THREE.Mesh(new THREE.TorusGeometry(Math.min(w,d)*.16,.018,5,8),rib);bow.position.y=h+.04;bow.rotation.y=Math.PI/2;g.add(bow);
    var bow2=bow.clone();bow2.rotation.y=0;g.add(bow2);
  }
  function xPresents(x,y,z,n){for(var i=0;i<n;i++){var s=.28+Math.random()*.4;xPresent(x+(Math.random()-.5)*1.4,y,z+(Math.random()-.5)*1.4,s,s*(.6+Math.random()*.6),s*(.8+Math.random()*.5),Math.random()*3);}}
  var candyTex=(function(){var c=document.createElement('canvas');c.width=32;c.height=128;var g=c.getContext('2d');g.fillStyle='#e8e4dc';g.fillRect(0,0,32,128);g.fillStyle='#a8101a';for(var i=-2;i<10;i++){g.beginPath();g.moveTo(0,i*16);g.lineTo(32,i*16-12);g.lineTo(32,i*16+4);g.lineTo(0,i*16+16);g.fill();}
    g.fillStyle='rgba(60,0,0,.35)';for(var j=0;j<40;j++)g.fillRect(Math.random()*32,Math.random()*128,2,3);var t=new THREE.CanvasTexture(c);t.wrapS=t.wrapT=THREE.RepeatWrapping;t.repeat.set(1,3);return t;})();
  var candyMat=new THREE.MeshStandardMaterial({map:candyTex,roughness:.35,metalness:.1});
  function xCandyCane(x,y,z,h,rot,bloody){
    var g=new THREE.Group();g.position.set(x,y,z);g.rotation.y=rot||0;scene.add(g);
    var s=new THREE.Mesh(new THREE.CylinderGeometry(.06,.06,h,8),candyMat);s.position.y=h/2;s.castShadow=true;g.add(s);
    var hook=new THREE.Mesh(new THREE.TorusGeometry(.2,.06,8,12,Math.PI),candyMat);hook.position.set(.2,h,0);g.add(hook);
    if(bloody){var tip=new THREE.Mesh(new THREE.SphereGeometry(.075,6,6),xm.blood);tip.position.set(.4,h,0);g.add(tip);}
  }
  function xSnowman(x,y,z,rot){
    var g=new THREE.Group();g.position.set(x,y,z);g.rotation.y=rot||0;scene.add(g);
    var dirty=new THREE.MeshStandardMaterial({color:0xb9c2cc,roughness:1});
    [[.55,.5],[.4,1.25],[.28,1.8]].forEach(function(s){var m=new THREE.Mesh(new THREE.SphereGeometry(s[0],10,8),dirty);m.position.y=s[1];m.castShadow=true;g.add(m);});
    var head=new THREE.Group();head.position.y=1.8;g.add(head);
    var coal=new THREE.MeshStandardMaterial({color:0x050505,roughness:1});
    [-.1,.1].forEach(function(ex){var e=new THREE.Mesh(new THREE.SphereGeometry(.05,6,6),coal);e.position.set(ex,.07,.25);head.add(e);
      var gl=new THREE.Mesh(new THREE.SphereGeometry(.018,5,5),new THREE.MeshBasicMaterial({color:0xff1a1a}));gl.position.set(ex,.07,.295);head.add(gl);});
    for(var i=0;i<9;i++){var a=-.9+i*.225;var c=new THREE.Mesh(new THREE.SphereGeometry(.028,5,5),coal);c.position.set(Math.sin(a)*.17,-.1+Math.cos(a)*.07*(1+Math.abs(a)),.24);head.add(c);}
    var nose=new THREE.Mesh(new THREE.ConeGeometry(.04,.45,6),new THREE.MeshStandardMaterial({color:0xb04a10,roughness:.9}));nose.rotation.x=Math.PI/2;nose.position.set(0,0,.4);head.add(nose);
    var hat=new THREE.Mesh(new THREE.CylinderGeometry(.16,.2,.3,8),xm.black);hat.position.set(0,.34,0);hat.rotation.z=.12;head.add(hat);
    var brim=new THREE.Mesh(new THREE.CylinderGeometry(.3,.3,.03,10),xm.black);brim.position.set(.02,.2,0);brim.rotation.z=.12;head.add(brim);
    [-1,1].forEach(function(s){var arm=new THREE.Mesh(new THREE.CylinderGeometry(.015,.025,1.0,4),xm.wood);arm.position.set(s*.62,1.45,0);arm.rotation.z=s*-1.05;g.add(arm);
      for(var f=0;f<3;f++){var tw=new THREE.Mesh(new THREE.CylinderGeometry(.008,.014,.28,3),xm.wood);tw.position.set(s*1.0,1.75+f*.04,0);tw.rotation.z=s*-(.2+f*.5);g.add(tw);}});
    var drip=new THREE.Mesh(new THREE.CircleGeometry(.5,10),xm.blood);drip.rotation.x=-Math.PI/2;drip.position.set(0,.02,.55);g.add(drip);
    xmasState.watchers.push({g:g,head:head,kind:'snowman'});
  }
  function xNutcracker(x,y,z,rot){
    var g=new THREE.Group();g.position.set(x,y,z);g.rotation.y=rot||0;g.scale.setScalar(1.25);scene.add(g);
    var coat=new THREE.Mesh(new THREE.BoxGeometry(.5,.8,.3),xm.red);coat.position.y=1.15;coat.castShadow=true;g.add(coat);
    var legs=new THREE.Mesh(new THREE.BoxGeometry(.4,.75,.26),xm.black);legs.position.y=.38;g.add(legs);
    var belt=new THREE.Mesh(new THREE.BoxGeometry(.52,.07,.32),xm.gold);belt.position.y=.82;g.add(belt);
    for(var i=0;i<4;i++){var bt=new THREE.Mesh(new THREE.SphereGeometry(.03,5,5),xm.gold);bt.position.set(-.1+(i%2)*.2,1.1+Math.floor(i/2)*.2,.16);g.add(bt);}
    var head=new THREE.Group();head.position.y=1.8;g.add(head);
    var face=new THREE.Mesh(new THREE.BoxGeometry(.34,.34,.3),xm.skin);head.add(face);
    var jaw=new THREE.Mesh(new THREE.BoxGeometry(.36,.2,.3),xm.skin);jaw.position.set(0,-.28,.03);head.add(jaw);
    for(var t=0;t<6;t++){var tooth=new THREE.Mesh(new THREE.BoxGeometry(.04,.09,.03),xm.fur);tooth.position.set(-.14+t*.056,-.2,.17);head.add(tooth);}
    [-1,1].forEach(function(s){var e=new THREE.Mesh(new THREE.SphereGeometry(.04,6,6),new THREE.MeshBasicMaterial({color:s<0?0xff1a1a:0x22ff44}));e.position.set(s*.09,.05,.155);head.add(e);
      var arm=new THREE.Mesh(new THREE.BoxGeometry(.12,.65,.14),xm.red);arm.position.set(s*.34,1.15,0);g.add(arm);});
    var hat=new THREE.Mesh(new THREE.CylinderGeometry(.17,.2,.5,8),xm.black);hat.position.y=.42;head.add(hat);
    var plume=new THREE.Mesh(new THREE.ConeGeometry(.06,.3,5),xm.fur);plume.position.y=.75;head.add(plume);
    xmasState.watchers.push({g:g,head:head,kind:'nut'});
  }
  function xTable(x,z,y,gingerbread){
    var top=new THREE.Mesh(new THREE.BoxGeometry(2.4,.12,1.2),new THREE.MeshStandardMaterial({color:0x5a0d14,roughness:1}));top.position.set(x,y+1,z);top.castShadow=true;scene.add(top);
    var cl=new THREE.Mesh(new THREE.BoxGeometry(2.46,.5,1.26),new THREE.MeshStandardMaterial({color:0xcfc9b8,roughness:1}));cl.position.set(x,y+.72,z);cl.scale.set(1,1,1);scene.add(cl);
    for(var ax of [-1,1])for(var az of [-.45,.45]){var leg=new THREE.Mesh(new THREE.BoxGeometry(.1,1,.1),xm.wood);leg.position.set(x+ax*1.05,y+.5,z+az);scene.add(leg);}
    var roast=new THREE.Mesh(new THREE.SphereGeometry(.28,8,6),new THREE.MeshStandardMaterial({color:0x4a2a12,roughness:.7}));roast.scale.set(1.3,.7,.9);roast.position.set(x-.4,y+1.25,z);scene.add(roast);
    var stain=new THREE.Mesh(new THREE.CircleGeometry(.3,8),xm.blood);stain.rotation.x=-Math.PI/2;stain.position.set(x-.4,y+1.065,z+.05);scene.add(stain);
    [-.9,.2,.9].forEach(function(cx,i){var c=new THREE.Mesh(new THREE.CylinderGeometry(.05,.055,.34,7),xm.fur);c.position.set(x+cx,y+1.23,z-.25);scene.add(c);
      var fl=new THREE.Mesh(new THREE.SphereGeometry(.05,6,6),new THREE.MeshBasicMaterial({color:0xffa030}));fl.position.set(x+cx,y+1.45,z-.25);scene.add(fl);
      var sp=new THREE.Sprite(new THREE.SpriteMaterial({map:glowTex,color:0xff8a2a,transparent:true,opacity:.7,blending:THREE.AdditiveBlending,depthWrite:false}));sp.scale.set(.8,.8,.8);sp.position.copy(fl.position);scene.add(sp);
      xmasState.bulbs.push({mesh:fl,sprite:sp,col:new THREE.Color(0xffa030),ph:Math.random()*50,dead:false,spd:5+Math.random()*4,candle:true});});
    for(var p=0;p<3;p++){var pl=new THREE.Mesh(new THREE.CylinderGeometry(.17,.14,.03,10),new THREE.MeshStandardMaterial({color:0xdcd6c6,roughness:.5}));pl.position.set(x+.35+p*.3,y+1.08,z+.2*(p%2?1:-1)*.6);scene.add(pl);}
    if(gingerbread){
      var gh=new THREE.Group();gh.position.set(x+.5,y+1.06,z+.1);scene.add(gh);
      var hb=new THREE.Mesh(new THREE.BoxGeometry(.5,.34,.4),xm.ginger);hb.position.y=.17;gh.add(hb);
      [-1,1].forEach(function(s){var rf=new THREE.Mesh(new THREE.BoxGeometry(.34,.04,.46),xm.fur);rf.position.set(s*.13,.42,0);rf.rotation.z=s*-.7;gh.add(rf);});
      var win=new THREE.Mesh(new THREE.BoxGeometry(.08,.1,.02),new THREE.MeshBasicMaterial({color:0xffc040}));win.position.set(-.1,.2,.205);gh.add(win);
      var win2=win.clone();win2.position.x=.1;win2.material=new THREE.MeshBasicMaterial({color:0xff2020});gh.add(win2);
      var dr=new THREE.Mesh(new THREE.BoxGeometry(.1,.18,.02),xm.black);dr.position.set(0,.09,.205);gh.add(dr);
      var pl2=new THREE.PointLight(0xff9a30,.5,4,2);pl2.position.set(x+.5,y+1.5,z+.3);scene.add(pl2);flickerLights.push({l:pl2,panel:null,base:.5,color:0xff9a30,mode:Math.random()});
    }
  }
  function xWreath(x,y,z,rot){
    var ring=new THREE.Mesh(new THREE.TorusGeometry(.62,.13,7,18),xm.green);ring.position.set(x,y,z);ring.rotation.y=rot;scene.add(ring);
    for(var j=0;j<9;j++){var b=new THREE.Mesh(new THREE.SphereGeometry(.04,5,5),xm.red);var a=j*.7;b.position.set(x+Math.cos(a)*.62*Math.cos(rot),y+Math.sin(a)*.62,z-Math.cos(a)*.62*Math.sin(rot));scene.add(b);}
    var bow1=new THREE.Mesh(new THREE.ConeGeometry(.16,.34,4),xm.red);bow1.position.set(x,y-.62,z);bow1.rotation.z=Math.PI/2.4;scene.add(bow1);
    var bow2=bow1.clone();bow2.rotation.z=-Math.PI/2.4;scene.add(bow2);
    var drip=new THREE.Mesh(new THREE.CylinderGeometry(.012,.02,.9,4),xm.blood);drip.position.set(x+.1,y-1.1,z);scene.add(drip);
  }
  function xDrift(x,y,z,sx,sz,rot){var d=new THREE.Mesh(new THREE.SphereGeometry(1,10,6),xm.snow);d.scale.set(sx,.13+Math.random()*.08,sz);d.position.set(x,y,z);d.rotation.y=rot||0;d.receiveShadow=true;scene.add(d);}
  function xIcicles(x,y,z,alongX,len,count){for(var i=0;i<count;i++){var h=.25+Math.random()*.7;var ic=new THREE.Mesh(new THREE.ConeGeometry(.035+Math.random()*.03,h,5),xm.ice);ic.rotation.x=Math.PI;var o=-len/2+len*(i/(count-1||1))+(Math.random()-.5)*.15;ic.position.set(x+(alongX?o:0),y-h/2,z+(alongX?0:o));scene.add(ic);}}
  var bauGeo=new THREE.SphereGeometry(.13,8,7),bauCap=new THREE.CylinderGeometry(.03,.03,.04,5);
  function xBauble(x,y,z){
    var g=new THREE.Group();g.position.set(x,y,z);scene.add(g);
    var len=.4+Math.random()*1.0;var wire=new THREE.Mesh(new THREE.CylinderGeometry(.004,.004,len,3),xm.black);wire.position.y=len/2;g.add(wire);
    var bb=new THREE.Mesh(bauGeo,xm.ornaments[Math.floor(Math.random()*xm.ornaments.length)]);bb.position.y=-.02;g.add(bb);
    var cap=new THREE.Mesh(bauCap,xm.gold);cap.position.y=.13;g.add(cap);
    xmasState.baubles.push({g:g,ph:Math.random()*20,amp:.04+Math.random()*.08});
  }

  // --- Trees (a few glow red/green), presents and blood beside them ---
  [[-40,0,-40],[-40,0,40],[40,0,-40],[40,0,40],[-34,0,10],[34,0,-10],[5,7.2,-24],[25,7.2,-24],[5,7.2,24],[25,7.2,24]].forEach(function(v,i){
    xTree(v[0],v[1],v[2],1.05+Math.random()*.3,(i<6&&i%2===0)?(i%4===0?0xff2a2a:0x2aff5a):0);
    xPresents(v[0]+(i%2?1.3:-1.3),v[1],v[2]+1.2,4);
    xDrift(v[0]+.6,v[1]+.05,v[2]-.8,1.1,.8,Math.random()*3);
  });
  // --- Extra presents + scattered snow drifts through rooms and halls ---
  [[-16,0,18],[18,0,-16],[35,0,34],[-34,0,-28],[-7,0,39],[8,0,-39],[8,7.2,20],[22,7.2,8],[6,7.2,-8],[22,7.2,-8]].forEach(function(v){xPresents(v[0],v[1],v[2],3);});
  [[-28,-28,0],[-18,-6,0],[-5,-18,0],[18,-7,0],[29,16,0],[12,31,0],[-29,29,0],[-6,8,0],[7,17,0],[27,-30,0],[-22,36,0],[36,27,0],
   [6,-22,7.2],[18,-22,7.2],[24,-6,7.2],[7,8,7.2],[21,17,7.2],[12,24,7.2]].forEach(function(v,i){
    xDrift(v[0],v[2]+.02,v[1],1.2+Math.random()*1.2,.8+Math.random()*.9,Math.random()*3);
    if(i%3===0){var tr=new THREE.Mesh(new THREE.CircleGeometry(.5,8),xm.blood);tr.rotation.x=-Math.PI/2;tr.position.set(v[0]+1.2,v[2]+.03,v[1]+.6);scene.add(tr);}
    for(var s=0;s<4;s++){var ft=new THREE.Mesh(new THREE.PlaneGeometry(.16,.34),xm.blood);ft.rotation.x=-Math.PI/2;ft.rotation.z=.2;ft.position.set(v[0]+s*.55-1,v[2]+.035,v[1]+(s%2?.18:-.18)+1.5);scene.add(ft);}
  });
  // --- Giant candy canes (one weeps blood) ---
  [[-27,0,-18],[27,0,18],[-36,0,7],[36,0,-7],[7,7.2,-18],[23,7.2,-7],[-3,0,-26],[3,0,26]].forEach(function(v,i){xCandyCane(v[0],v[1],v[2],1.7+Math.random()*.6,Math.random()*6,i%3===0);});
  // --- Nutcracker soldiers and gaunt snowmen that stare at you ---
  [[-43,0,-33],[43,0,33],[5,7.2,26],[25,7.2,-22],[-12,0,-30],[12,0,30]].forEach(function(v,i){xNutcracker(v[0],v[1],v[2],i*1.3);});
  [[-7,0,39],[8,0,-39],[-37,0,35],[37,0,34],[-34,0,-34],[34,0,-34],[-26,0,3],[26,0,-3]].forEach(function(v,i){xSnowman(v[0],v[1],v[2]+(i%2?1.5:-1.5),i*.9);});
  // --- Feast tables, one with a glowing gingerbread house ---
  xTable(-36,25,0);xTable(35,-25,7.2);xTable(-35,-6,0);xTable(35,7,0,true);xTable(6,-25,7.2);xTable(25,24,7.2);xTable(36,12,0);
  // --- Wreaths on the end walls ---
  xWreath(0,2.2,-49.35,0);xWreath(26,9.1,-26.85,Math.PI/2);
  // --- Dying string lights and evergreen garlands strung over halls ---
  [[-25,-8,3.25],[25,8,3.25],[-8,25,3.25],[8,-25,3.25],[8,-15,10.35],[22,-15,10.35]].forEach(function(v){
    xCurve(xSag(v[0]-3,v[1],v[0]+3,v[1],v[2],.45,6),.08,xm.green,8,.3);
    var rb=new THREE.Mesh(new THREE.BoxGeometry(.22,.12,.04),xm.red);rb.position.set(v[0],v[2]-.5,v[1]);scene.add(rb);
  });
  [[-18,-2,3.25],[18,2,3.25],[-2,18,3.25],[2,-18,3.25],[9,-18,10.35],[21,-18,10.35],[-38,-10,3.3],[38,10,3.3],[-10,38,3.3],[10,-38,3.3]].forEach(function(v,i){
    var alongZ=i%2===1;
    var pts=alongZ?xSag(v[0],v[1]-4,v[0],v[1]+4,v[2],.55,8):xSag(v[0]-4,v[1],v[0]+4,v[1],v[2],.55,8);
    xCurve(pts,.012,xm.black,14,.35);
  });
  // --- Swaying baubles hung from the ceilings ---
  for(var bq=0;bq<34;bq++){var bx=-40+Math.random()*80,bz=-40+Math.random()*80;xBauble(bx,3.5,bz);}
  for(var bq2=0;bq2<10;bq2++){xBauble(5+Math.random()*20,10.7,-25+Math.random()*20);}
  // --- Windows: snow piled on sills and floor, icicles under the lintels ---
  windows.forEach(function(w){
    var n=w.normal,alongX=Math.abs(n.z)>.5;
    xDrift(w.position.x+n.x*.15,w.floorY+.98,w.position.z+n.z*.15,alongX?1.15:.28,alongX?.28:1.15,0);
    xDrift(w.position.x+n.x*.9,w.floorY+.04,w.position.z+n.z*.9,alongX?1.5:.7,alongX?.7:1.5,0);
    xIcicles(w.position.x,w.floorY+2.4,w.position.z,alongX,2.4,7);
  });

  spawnFuses();
  spawnNotes();
  spawnElevatorSystem();
}

/* ============ DOORS ============ */
function createDoor(x, z, rotationY, floorBase){
  floorBase = floorBase || 0;
  var g = new THREE.Group(); g.position.set(x, floorBase, z); g.rotation.y = rotationY;

  var dc = document.createElement('canvas'); dc.width = 128; dc.height = 256;
  var dg = dc.getContext('2d');
  var grad = dg.createLinearGradient(0, 0, 128, 256);
  grad.addColorStop(0, '#3a3f45'); grad.addColorStop(0.5, '#23272c'); grad.addColorStop(1, '#14171a');
  dg.fillStyle = grad; dg.fillRect(0, 0, 128, 256);
  dg.strokeStyle = 'rgba(0,0,0,0.7)'; dg.lineWidth = 2;
  dg.strokeRect(8, 8, 112, 240);
  dg.strokeRect(20, 28, 88, 90);
  dg.strokeRect(20, 132, 88, 100);
  dg.fillStyle = '#6a6f75';
  for (var yy = 12; yy < 256; yy += 24) {
    dg.beginPath(); dg.arc(12, yy, 1.8, 0, Math.PI * 2); dg.fill();
    dg.beginPath(); dg.arc(116, yy, 1.8, 0, Math.PI * 2); dg.fill();
  }
  for (var i = 0; i < 40; i++) {
    dg.strokeStyle = 'rgba(180,180,180,' + (0.05 + Math.random() * 0.1) + ')';
    dg.lineWidth = Math.random() * 1.4;
    dg.beginPath();
    var x0 = Math.random() * 128, y0 = Math.random() * 256;
    dg.moveTo(x0, y0);
    dg.lineTo(x0 + (Math.random() - 0.5) * 40, y0 + (Math.random() - 0.5) * 40);
    dg.stroke();
  }
  dg.fillStyle = 'rgba(120,0,0,0.4)';
  dg.beginPath();
  dg.moveTo(30, 200);
  dg.quadraticCurveTo(70, 180, 90, 230);
  dg.quadraticCurveTo(60, 250, 30, 200);
  dg.fill();
  var dTex = new THREE.CanvasTexture(dc); dTex.encoding = THREE.sRGBEncoding;

  var frameMat = new THREE.MeshStandardMaterial({ color: 0x0e0e12, roughness: 0.6, metalness: 0.7 });
  [-1.2, 1.2].forEach(function(px){
    var p = new THREE.Mesh(new THREE.BoxGeometry(0.3, 3.2, WALL_T + 0.15), frameMat);
    p.position.set(px, 1.6, 0);
    p.castShadow = p.receiveShadow = true;
    g.add(p);
    for (var y2 = 0.4; y2 < 3.0; y2 += 0.5) {
      var r = new THREE.Mesh(new THREE.SphereGeometry(0.035, 6, 6), new THREE.MeshStandardMaterial({ color: 0x8a8f95, metalness: 0.9, roughness: 0.3 }));
      r.position.set(px + (px > 0 ? -0.16 : 0.16), y2, WALL_T / 2 + 0.13);
      g.add(r);
    }
  });
  var lintel = new THREE.Mesh(new THREE.BoxGeometry(2.7, 0.42, WALL_T + 0.15), frameMat);
  lintel.position.set(0, 3.0, 0);
  g.add(lintel);

  var pivot = new THREE.Group(); pivot.position.set(-1.05, 0, 0);

  var leafMat = new THREE.MeshStandardMaterial({ map: dTex, roughness: 0.55, metalness: 0.6 });
  var leaf = new THREE.Mesh(new THREE.BoxGeometry(2.08, 2.7, 0.14), leafMat);
  leaf.position.set(1.04, 1.35, 0);
  leaf.castShadow = leaf.receiveShadow = true;
  pivot.add(leaf);

  var edgeMat = new THREE.MeshStandardMaterial({ color: 0x1a1d21, roughness: 0.8, metalness: 0.4 });
  var edge = new THREE.Mesh(new THREE.BoxGeometry(0.06, 2.7, 0.14), edgeMat);
  edge.position.set(1.01, 0, 0);
  leaf.add(edge);

  var winFrameMat = new THREE.MeshStandardMaterial({ color: 0x0a0a0e, roughness: 0.4, metalness: 0.85 });
  var winFrame = new THREE.Mesh(new THREE.BoxGeometry(0.7, 0.85, 0.05), winFrameMat);
  winFrame.position.set(0.15, 0.4, 0.075);
  leaf.add(winFrame);
  var winGlass = new THREE.Mesh(new THREE.PlaneGeometry(0.6, 0.72), new THREE.MeshBasicMaterial({ color: 0x080010 }));
  winGlass.position.set(0.15, 0.4, 0.101);
  leaf.add(winGlass);
  for (var kk = -1; kk <= 1; kk++) {
    var bar = new THREE.Mesh(new THREE.BoxGeometry(0.04, 0.78, 0.03), winFrameMat);
    bar.position.set(0.15 + kk * 0.18, 0.4, 0.104);
    leaf.add(bar);
  }
  for (var kk2 = -1; kk2 <= 1; kk2++) {
    var bar2 = new THREE.Mesh(new THREE.BoxGeometry(0.58, 0.04, 0.03), winFrameMat);
    bar2.position.set(0.15, 0.4 + kk2 * 0.2, 0.104);
    leaf.add(bar2);
  }

  var handleMat = new THREE.MeshStandardMaterial({ color: 0xa08040, metalness: 0.95, roughness: 0.25 });
  var handleBase = new THREE.Mesh(new THREE.CylinderGeometry(0.045, 0.045, 0.05, 10), handleMat);
  handleBase.rotation.x = Math.PI / 2;
  handleBase.position.set(0.85, 0.05, 0.09);
  leaf.add(handleBase);
  var handleBar = new THREE.Mesh(new THREE.CylinderGeometry(0.028, 0.028, 0.24, 8), handleMat);
  handleBar.position.set(0.85, 0.05, 0.17);
  handleBar.rotation.z = Math.PI / 2;
  leaf.add(handleBar);

  pivot.add(leaf);
  g.add(pivot);
  scene.add(g);

  var data = {
    pivot: pivot,
    isOpen: false, isAnimating: false, targetRotation: 0,
    type: 'door', pos: new THREE.Vector3(x, floorBase, z),
    hasSearched: false, fuseSpawned: false
  };
  leaf.userData = data;
  interactables.push(leaf);
  doors.push(data);

  var hw = rotationY === 0 ? 1.35 : 0.2;
  var hd = rotationY === 0 ? 0.2 : 1.35;
  colliders.push({ minX: x - hw, maxX: x + hw, minZ: z - hd, maxZ: z + hd, floorY: floorBase, door: data });
}

function pushCircleOutOfBoxes(p, r, isMonster){
  // A 2-D collider must only affect the floor it was built for; otherwise downstairs walls block the loft.
  var referenceY = isMonster ? p.y + 1.65 : p.y;
  var hereFloor = getWalkableFloorHeight(p.x,p.z,referenceY);
  var onUpperFloor = referenceY > 4.5 && hereFloor >= 7.1;
  colliders.forEach(function(c){
    if (c.door && c.door.isOpen) return;
    if (!isMonster && c.windowRef && c.windowRef.broken) return;
    // Someone high on the stairs is above the ground-floor walls; those must not squeeze them.
    if (!isMonster && !c.stairRail && (c.floorY || 0) < 3.6 && referenceY > 5.3) return;
    if (isMonster && c.stairRail) return;   // the flight's side rails are for the player; the Warden walks the centre line
    if (c.minY !== undefined && referenceY < c.minY) return;
    if (isMonster && monsterUsingStairs && (c.floorY || 0) < 3.6) return;
    if ((c.floorY || 0) >= 3.6 && !onUpperFloor) return;
    if ((c.floorY || 0) < 3.6 && onUpperFloor) return;
    var cx = Math.max(c.minX, Math.min(p.x, c.maxX));
    var cz = Math.max(c.minZ, Math.min(p.z, c.maxZ));
    var dx = p.x - cx, dz = p.z - cz, d2 = dx * dx + dz * dz;
    if (d2 >= r * r) return;
    if (d2 > 1e-6) {
      var d = Math.sqrt(d2);
      p.x += dx / d * (r - d);
      p.z += dz / d * (r - d);
    } else {
      var l = p.x - c.minX, rr = c.maxX - p.x, t = p.z - c.minZ, b = c.maxZ - p.z;
      var m = Math.min(l, rr, t, b);
      if (m === l) p.x = c.minX - r;
      else if (m === rr) p.x = c.maxX + r;
      else if (m === t) p.z = c.minZ - r;
      else p.z = c.maxZ + r;
    }
  });
}
function resolveCollisions(){ pushCircleOutOfBoxes(camera.position, 0.38, false); }
function resolveMonsterCollisions(){ pushCircleOutOfBoxes(entityPosition, 0.6, true); }

/* ============ FUSES ============ */
function makeFuse(x, z, id, floorY){
  var group = new THREE.Group();
  floorY = floorY || 0;
  group.position.set(x, floorY, z);

  var crateMat = new THREE.MeshStandardMaterial({ color: 0x3a2d1e, roughness: 0.9 });
  var crate = new THREE.Mesh(new THREE.BoxGeometry(0.75, 0.55, 0.75), crateMat);
  crate.position.y = 0.275;
  crate.castShadow = crate.receiveShadow = true;
  group.add(crate);

  var ringMat = new THREE.MeshBasicMaterial({ color: 0x00ffcc, transparent: true, opacity: 0.45, side: THREE.DoubleSide });
  var ring = new THREE.Mesh(new THREE.TorusGeometry(0.38, 0.035, 8, 26), ringMat);
  ring.rotation.x = Math.PI / 2; ring.position.y = 0.6;
  group.add(ring);

  var ring2 = new THREE.Mesh(new THREE.TorusGeometry(0.3, 0.02, 8, 24), ringMat);
  ring2.rotation.x = Math.PI / 2; ring2.position.y = 0.62;
  group.add(ring2);

  var discMat = new THREE.MeshBasicMaterial({ color: 0x00ffcc, transparent: true, opacity: 0.3, side: THREE.DoubleSide });
  var disc = new THREE.Mesh(new THREE.CircleGeometry(0.36, 18), discMat);
  disc.rotation.x = -Math.PI / 2; disc.position.y = 0.605;
  group.add(disc);

  var coreMat = new THREE.MeshStandardMaterial({ color: 0x00ffcc, emissive: 0x00bbaa, emissiveIntensity: 1.4, roughness: 0.2, metalness: 0.7 });
  var core = new THREE.Mesh(new THREE.CylinderGeometry(0.085, 0.085, 0.38, 18), coreMat);
  core.position.y = 0.82; core.castShadow = true;
  group.add(core);

  var capMat = new THREE.MeshStandardMaterial({ color: 0xdcffff, emissive: 0x88ffd8, emissiveIntensity: 1.0, metalness: 0.9, roughness: 0.15 });
  var capTop = new THREE.Mesh(new THREE.CylinderGeometry(0.105, 0.095, 0.05, 18), capMat);
  capTop.position.y = 1.005; group.add(capTop);
  var capBot = new THREE.Mesh(new THREE.CylinderGeometry(0.095, 0.105, 0.05, 18), capMat);
  capBot.position.y = 0.635; group.add(capBot);

  var light = new THREE.PointLight(0x00ffcc, 1.7, 6.5, 1.5);
  light.position.y = 0.82;
  group.add(light);

  group.userData = { type: 'fuse', id: id, ring: ring, ring2: ring2, disc: disc, core: core, light: light, baseY: 0.82, phase: Math.random() * Math.PI * 2, floorY: floorY };
  scene.add(group);
  interactables.push(group);
  fuseObjects.push(group);
  return group;
}
function spawnFuses(){
  // Six fuses are scattered each run. Randomly split them between both floors.
  var groundSpots = [
    [-42,-42], [42,-42], [42,42], [-42,42], [-25,-40], [25,-40],
    [-40,18], [40,18], [-22,25], [22,25], [0,-38], [0,38],
    [-35,-5], [35,-5], [-42,0], [42,0], [0,-42], [0,42], [-28,8], [28,-8],
    [-34,27], [34,27], [-30,-22], [30,22], [-15,38], [15,38]
  ];
  var upperSpots = [[8,-8],[22,-8],[8,-22],[22,-22],[10,-14],[20,-14],[6,-17],[24,-17],[8,5],[22,5]];
  function shuffle(a){for(var i=a.length-1;i>0;i--){var j=Math.floor(Math.random()*(i+1)),t=a[i];a[i]=a[j];a[j]=t;}return a;}
  shuffle(groundSpots); shuffle(upperSpots);
  var chosen=[], upstairsCount=1+Math.floor(Math.random()*3);
  for(var u=0;u<upstairsCount && u<upperSpots.length;u++){
    var up=upperSpots[u]; chosen.push({x:up[0],z:up[1],y:7.2});
  }
  var minDistance=13;
  for(var c=0;c<groundSpots.length && chosen.length<6;c++){
    var q=groundSpots[c], ok=chosen.every(function(p){var dx=q[0]-p.x,dz=q[1]-p.z;return Math.sqrt(dx*dx+dz*dz)>=minDistance;});
    if(ok)chosen.push({x:q[0],z:q[1],y:0});
  }
  // Always produce six fuses even if the random spacing filter leaves too few ground spots.
  for(var g=0;chosen.length<6 && g<groundSpots.length;g++){
    var a=groundSpots[g];
    if(!chosen.some(function(p){return p.y===0 && Math.abs(p.x-a[0])<2 && Math.abs(p.z-a[1])<2;})) chosen.push({x:a[0],z:a[1],y:0});
  }
  for(var k=0;k<chosen.length && k<6;k++){
    var spot=chosen[k];
    makeFuse(spot.x+(Math.random()-.5)*1.4,spot.z+(Math.random()-.5)*1.4,'fuse_'+(k+1),spot.y);
  }
}

function trySpawnFuseFromDoor(data){
  if (data.fuseSpawned || data.hasSearched) return;
  data.hasSearched = true;
  if (fusesCollected + fuseObjects.length >= 6) return;
  if (Math.random() < 0.35) {
    data.fuseSpawned = true;
    var p = data.pos;
    var off = new THREE.Vector3(0, 0, -1.4);
    var spawn = p.clone().add(off);
    makeFuse(spawn.x, spawn.z, 'door_fuse_' + Math.random().toString(36).slice(2, 7));
    showTransientMsg("Something glints behind the door...");
    playSound(880, 'sine', 0.2, 0.12);
  }
}

/* ============ NOTES ============ */
function spawnNotes(){
  // Every run gets a fresh five-digit code; each clue reveals one digit.
  var digits = [0,1,2,3,4,5,6,7,8,9].sort(function(){ return Math.random() - 0.5; }).slice(0,5);
  secretCode = digits.join('');
  var defs = [
    { x: -42, z: -10, i: 0, d: String(digits[0]), title:'NURSE MOREAU // CODE FRAGMENT I', t: 'NURSE MOREAU\'S LOG: The first digit of the emergency code is ' + digits[0] + '. I have written it here because the terminal keeps erasing the records.' },
    { x: 42, z: 10, i: 1, d: String(digits[1]), title:'SECURITY MEMO // CODE FRAGMENT II', t: 'SECURITY MEMO: Second code digit: ' + digits[1] + '. Never write the complete code in one place.' },
    { x: -10, z: 42, i: 2, d: String(digits[2]), title:'CRATE SCRATCHING // CODE FRAGMENT III', t: 'Scratched into the crate: Third security digit is ' + digits[2] + '. The Warden comes when the scratching stops.' },
    { x: 8, z: -8, y: 7.2, i: 3, d: String(digits[3]), title:'UPPER ARCHIVE // CODE FRAGMENT IV', t: 'A page torn from the upper archive ledger. Fourth code digit: ' + digits[3] + '. The doors upstairs were never meant to be opened after dark.' },
    { x: 22, z: -22, y: 7.2, i: 4, d: String(digits[4]), title:'WARDEN CASE FILE // CODE FRAGMENT V', t: 'Final security digit: ' + digits[4] + '. Silas Crane memorized the code. Staff believe he still whispers it while he patrols the rooms.' },
    { x: -42, z: -39, i: -1, d: '', title:'SHIFT REPORT // 02:13 A.M.', t:'The east wing lights went out at 02:13. The emergency generator was still running, but every camera showed the same empty corridor. At 02:14, every camera showed a face pressed against the lens. No one was standing in the corridor.' },
    { x: 39, z: -40, i: -1, d: '', title:'ORDERLY CRANE: PERSONNEL FILE', t:'Name: Silas Crane. Position: Night orderly.\n\nCrane volunteered for the Echo Treatment after the first patient began repeating sounds recorded hours earlier. Following the procedure, Crane stopped speaking. He began listening at doors. Staff reported hearing their own voices from inside locked rooms.' },
    { x: 0, z: 43, i: -1, d: '', title:'MAINTENANCE NOTE: WINDOWS', t:'Do not board over the observation windows. The frames are old, but the lower sashes still open. In an emergency, climb through rather than waste time with the locks. If you hear fingernails tapping from the other side of the glass, do not look for the hand.' },
    { x: -39, z: 39, i: -1, d: '', title:'PATIENT 419 // TRANSCRIPT', t:'PATIENT: It knows when I am afraid.\nDOCTOR: What does?\nPATIENT: The thing behind my eyes.\nDOCTOR: There is nothing behind your eyes.\nPATIENT: Then why is it looking out through yours?' },
    { x: 15, z: -15, y: 7.2, i: -1, d: '', title:'UPPER ARCHIVE // DO NOT ENTER', t:'The upper archive was sealed after the staff began finding fresh footprints in the dust. They led up the stairs, crossed the loft, and stopped at the railing. No footprints came back down. Someone has been moving the furniture upstairs. The night guards refuse to go near it.' },
    { x: -18, z: 18, i: -1, d: '', title:'TORN LETTER', t:'If you find this, Mara, take the elevator. Do not trust the security monitor. The image is delayed by eleven seconds. If you see yourself standing still on the screen, you have already moved.' }
  ];
  var crateMat = new THREE.MeshStandardMaterial({ color: 0x3a2d1e, roughness: 0.9 });
  defs.forEach(function(n){
    var baseY=n.y||0;
    box(0.9, 0.5, 0.9, n.x, baseY+0.25, n.z, crateMat, false);
    var paper = new THREE.Mesh(
      new THREE.BoxGeometry(0.4, 0.03, 0.5),
      new THREE.MeshStandardMaterial({ color: 0xe8dcb0, emissive: 0x3a3418 })
    );
    paper.position.set(n.x, baseY+0.52, n.z);
    paper.rotation.y = Math.random();
    paper.userData = { type: 'note', i: n.i, d: n.d, t: n.t, title: n.title || ('RECOVERED NOTE 0' + (n.i+1)), read: false };
    scene.add(paper);
    interactables.push(paper);
  });
}

/* ============ ELEVATOR SYSTEM ============ */
function spawnElevatorSystem(){
  // Security terminal on north wall
  var consoleMesh = new THREE.Mesh(
    new THREE.BoxGeometry(1.4, 1.1, 0.8),
    new THREE.MeshStandardMaterial({ color: 0x122012, metalness: 0.5 })
  );
  consoleMesh.position.set(0, 0.55, -HALF + 1.5);
  var screen = new THREE.Mesh(new THREE.PlaneGeometry(0.7, 0.45), new THREE.MeshBasicMaterial({ color: 0x00ff66 }));
  screen.position.set(0, 0.2, 0.41);
  consoleMesh.add(screen);
  consoleMesh.userData = { type: 'console' };
  scene.add(consoleMesh);
  interactables.push(consoleMesh);
  colliders.push({ minX: -0.7, maxX: 0.7, minZ: -HALF + 1.1, maxZ: -HALF + 1.9 });

  // Elevator (south wall)
  var elevGroup = new THREE.Group();
  elevGroup.position.set(0, 0, HALF - 1.5);
  var steel = new THREE.MeshStandardMaterial({ color: 0x343940, roughness: 0.42, metalness: 0.88 });
  var darkSteel = new THREE.MeshStandardMaterial({ color: 0x11151a, roughness: 0.6, metalness: 0.72 });
  var trim = new THREE.MeshStandardMaterial({ color: 0x777d82, roughness: 0.28, metalness: 0.95 });
  // A proper elevator surround, recessed cabin, floor and ceiling.
  var header = new THREE.Mesh(new THREE.BoxGeometry(3.65,0.28,0.48),steel); header.position.set(0,3.28,0.02); elevGroup.add(header);
  var jambL = new THREE.Mesh(new THREE.BoxGeometry(0.22,3.05,0.48),steel); jambL.position.set(-1.72,1.58,0.02); elevGroup.add(jambL);
  var jambR = jambL.clone(); jambR.position.x=1.72; elevGroup.add(jambR);
  var cabinBack = new THREE.Mesh(new THREE.BoxGeometry(3.05,2.95,0.12),darkSteel); cabinBack.position.set(0,1.5,-1.35); elevGroup.add(cabinBack);
  var cabinSideL = new THREE.Mesh(new THREE.BoxGeometry(0.12,2.95,2.55),steel); cabinSideL.position.set(-1.48,1.5,-1.1); elevGroup.add(cabinSideL);
  var cabinSideR = cabinSideL.clone(); cabinSideR.position.x=1.48; elevGroup.add(cabinSideR);
  var cabinFloor = new THREE.Mesh(new THREE.BoxGeometry(2.95,0.12,2.55),new THREE.MeshStandardMaterial({color:0x45494d,metalness:.75,roughness:.45})); cabinFloor.position.set(0,.08,-1.1); elevGroup.add(cabinFloor);
  var ceiling = new THREE.Mesh(new THREE.BoxGeometry(2.95,0.1,2.55),darkSteel); ceiling.position.set(0,2.98,-1.1); elevGroup.add(ceiling);
  // Brushed-metal door leaves with recessed center seam and protective kick plates.
  var leftDoor = new THREE.Mesh(new THREE.BoxGeometry(1.48,2.92,0.13),new THREE.MeshStandardMaterial({ color:0x73797e, metalness:.94, roughness:.24 }));
  leftDoor.position.set(-0.74,1.48,0.08); elevGroup.add(leftDoor);
  var rightDoor = new THREE.Mesh(new THREE.BoxGeometry(1.48,2.92,0.13),new THREE.MeshStandardMaterial({ color:0x73797e, metalness:.94, roughness:.24 }));
  rightDoor.position.set(0.74,1.48,0.08); elevGroup.add(rightDoor);
  [-1,1].forEach(function(side){var groove=new THREE.Mesh(new THREE.BoxGeometry(.025,2.65,.015),darkSteel);groove.position.set(side*.74,1.48,.155);elevGroup.add(groove);});
  var indicator = new THREE.Mesh(new THREE.BoxGeometry(.62,.32,.08),darkSteel); indicator.position.set(0,3.55,.18); elevGroup.add(indicator);
  var indicatorFace = new THREE.Mesh(new THREE.PlaneGeometry(.48,.19),new THREE.MeshBasicMaterial({color:0xff3b20})); indicatorFace.position.set(0,3.55,.225); elevGroup.add(indicatorFace);
  var callPanel = new THREE.Mesh(new THREE.BoxGeometry(.24,.62,.12),darkSteel); callPanel.position.set(2.02,1.55,.15); elevGroup.add(callPanel);
  var callButton = new THREE.Mesh(new THREE.CircleGeometry(.065,16),new THREE.MeshStandardMaterial({color:0x9a1c17,emissive:0x330400,metalness:.5})); callButton.position.set(2.02,1.65,.225); elevGroup.add(callButton);
  var callLight = new THREE.PointLight(0xff3425,.25,1.8); callLight.position.set(2.02,1.65,.38); elevGroup.add(callLight);
  var leftDoor = new THREE.Mesh(
    new THREE.BoxGeometry(1.35, 2.9, 0.16),
    new THREE.MeshStandardMaterial({ color: 0x424248, metalness: 0.9, roughness: 0.3 })
  );
  leftDoor.position.set(-0.7, 1.45, 0.05);
  elevGroup.add(leftDoor);
  var rightDoor = new THREE.Mesh(
    new THREE.BoxGeometry(1.35, 2.9, 0.16),
    new THREE.MeshStandardMaterial({ color: 0x424248, metalness: 0.9, roughness: 0.3 })
  );
  rightDoor.position.set(0.7, 1.45, 0.05);
  elevGroup.add(rightDoor);
  var dangerLight = new THREE.PointLight(0xff0000, 0, 6);
  dangerLight.position.set(0, 3.2, 0.6);
  elevGroup.add(dangerLight);
  var signPlane = new THREE.Mesh(new THREE.PlaneGeometry(1.8, 0.35), new THREE.MeshBasicMaterial({ color: 0x440000 }));
  signPlane.position.set(0, 3.35, 0.22);
  elevGroup.add(signPlane);
  scene.add(elevGroup);

  var elevTrigger = new THREE.Mesh(new THREE.BoxGeometry(3.4, 3.0, 1.5), new THREE.MeshBasicMaterial({ visible: false }));
  elevTrigger.position.set(0, 1.5, HALF - 1.5);
  elevTrigger.userData = { type: 'elevator', pos: new THREE.Vector3(0, 0, HALF - 1.5) };
  scene.add(elevTrigger);
  interactables.push(elevTrigger);
  elevatorMesh = {
    leftDoor: leftDoor, rightDoor: rightDoor, dangerLight: dangerLight,
    indicatorFace: indicatorFace, callLight: callLight,
    openProgress: 0, opening: false
  };

  // Fuse box (west)
  var fbGroup = new THREE.Group();
  fbGroup.position.set(-7, 0, HALF - 1.5);
  var fbBody = new THREE.Mesh(
    new THREE.BoxGeometry(1.6, 2.0, 0.5),
    new THREE.MeshStandardMaterial({ color: 0x2a2a30, metalness: 0.7, roughness: 0.4 })
  );
  fbBody.position.y = 1.4;
  fbBody.castShadow = true;
  fbGroup.add(fbBody);
  var fbSignCanvas=document.createElement('canvas');fbSignCanvas.width=512;fbSignCanvas.height=128;var fbsg=fbSignCanvas.getContext('2d');fbsg.fillStyle='#07100a';fbsg.fillRect(0,0,512,128);fbsg.strokeStyle='#54d66a';fbsg.lineWidth=8;fbsg.strokeRect(5,5,502,118);fbsg.fillStyle='#b8ffc2';fbsg.font='bold 52px monospace';fbsg.textAlign='center';fbsg.fillText('FUSE BOX  •  6 SLOTS',256,82);var fbSignMesh=new THREE.Mesh(new THREE.PlaneGeometry(2.8,.7),new THREE.MeshBasicMaterial({map:new THREE.CanvasTexture(fbSignCanvas),transparent:true,side:THREE.DoubleSide}));fbSignMesh.position.set(0,2.75,.28);fbGroup.add(fbSignMesh);
  var slotLights = [];
  for (var i = 0; i < 3; i++) {
    var slot = new THREE.Mesh(
      new THREE.CylinderGeometry(0.11, 0.11, 0.14, 14),
      new THREE.MeshStandardMaterial({ color: 0x111318, emissive: 0x001100, emissiveIntensity: 0.4, roughness: 0.3 })
    );
    slot.rotation.x = Math.PI / 2;
    slot.position.set(-0.5 + i * 0.5, 1.4, 0.28);
    fbGroup.add(slot);
    var slotLight = new THREE.PointLight(0x00ff88, 0.15, 1.5);
    slotLight.position.set(-0.5 + i * 0.5, 1.4, 0.4);
    fbGroup.add(slotLight);
    slotLights.push({ slot: slot, slotLight: slotLight });
  }
  var fbScreen = new THREE.Mesh(new THREE.PlaneGeometry(1.4, 0.3), new THREE.MeshBasicMaterial({ color: 0x002200 }));
  fbScreen.position.set(0, 0.75, 0.26);
  fbGroup.add(fbScreen);
  scene.add(fbGroup);
  fuseBoxMesh = { group: fbGroup, slots: slotLights, screen: fbScreen };

  var fbTrigger = new THREE.Mesh(new THREE.BoxGeometry(2.2, 2.5, 1.5), new THREE.MeshBasicMaterial({ visible: false }));
  fbTrigger.position.set(-7, 1.2, HALF - 1.5);
  fbTrigger.userData = { type: 'fusebox', pos: new THREE.Vector3(-7, 0, HALF - 1.5) };
  scene.add(fbTrigger);
  interactables.push(fbTrigger);

  // Lever (east)
  var leverGroup = new THREE.Group();
  leverGroup.position.set(7, 0, HALF - 1.5);
  var leverBase = new THREE.Mesh(
    new THREE.BoxGeometry(0.7, 1.6, 0.4),
    new THREE.MeshStandardMaterial({ color: 0x1f1f24, metalness: 0.85, roughness: 0.35 })
  );
  leverBase.position.y = 1.0;
  leverBase.castShadow = true;
  leverGroup.add(leverBase);
  var leverPivot = new THREE.Group();
  leverPivot.position.set(0, 1.0, 0);
  var leverArm = new THREE.Mesh(
    new THREE.CylinderGeometry(0.045, 0.045, 0.9, 8),
    new THREE.MeshStandardMaterial({ color: 0xa0a4a8, metalness: 0.95, roughness: 0.2 })
  );
  leverArm.position.y = 0.45;
  leverPivot.add(leverArm);
  var leverKnob = new THREE.Mesh(
    new THREE.SphereGeometry(0.11, 12, 12),
    new THREE.MeshStandardMaterial({ color: 0xcc2020, emissive: 0x330000, metalness: 0.6, roughness: 0.3 })
  );
  leverKnob.position.y = 0.9;
  leverPivot.add(leverKnob);
  leverGroup.add(leverPivot);
  scene.add(leverGroup);
  leverMesh = { group: leverGroup, pivot: leverPivot, pulled: false };

  var leverTrigger = new THREE.Mesh(new THREE.BoxGeometry(1.6, 2.2, 1.4), new THREE.MeshBasicMaterial({ visible: false }));
  leverTrigger.position.set(7, 1.1, HALF - 1.5);
  leverTrigger.userData = { type: 'lever', pos: new THREE.Vector3(7, 0, HALF - 1.5) };
  scene.add(leverTrigger);
  interactables.push(leverTrigger);
}

function updateObjective(){
  var o = document.getElementById('objective');
  if(currentFloor===2){if(o)o.innerText=archiveSealsFound>=3?'OBJECTIVE: ALL 3 ARCHIVE SEALS RECOVERED. FIND THE WAY FORWARD.':'OBJECTIVE: Recover the 3 ARCHIVE SEALS ('+archiveSealsFound+'/3). They are hidden in the archive rooms.';return;}
  if (exitUnlocked) {
    o.innerText = 'OBJECTIVE: THE ELEVATOR IS POWERED. GO TO THE ELEVATOR.';
    return;
  }
  var parts = [];
  if (!fusesInserted) parts.push('Insert ' + fusesCollected + '/6 fuses at the FUSE BOX on the SOUTH WALL (left of the lever)');
  else parts.push('✓ Fuses inserted');
  if (!codeEntered) parts.push('Enter code (' + notesFound + '/3 digits) at TERMINAL (north)');
  else parts.push('✓ Code entered');
  if (!leverPulled) parts.push('Pull LEVER (east)');
  else parts.push('✓ Lever pulled');
  o.innerText = 'OBJECTIVE: ' + parts.join(' · ');
}

/* ================== MONSTER ================== */
function spawnAnimatedMonster(){
  entityMesh = new THREE.Group();
  var S=xmasState;S.wBulbs=[];S.wBeard=[];S.wTatters=[];S.wFingersL=[];S.wFingersR=[];
  var M=function(g,m,x,y,z,parent){var o=new THREE.Mesh(g,m);o.position.set(x,y,z);parent.add(o);return o;};
  var G=function(x,y,z,parent){var o=new THREE.Group();o.position.set(x,y,z);parent.add(o);return o;};
  var skinTex=xTexSkin(),coatTex=xTexCoat(),furTex=xTexFur();
  var skin=new THREE.MeshStandardMaterial({map:skinTex,bumpMap:skinTex,bumpScale:1.2,color:0xbfc2b2,emissive:0x140808,roughness:.95});
  var coat=new THREE.MeshStandardMaterial({map:coatTex,bumpMap:coatTex,bumpScale:1.5,roughness:1,side:THREE.DoubleSide});
  var fur=new THREE.MeshStandardMaterial({map:furTex,bumpMap:furTex,bumpScale:2,roughness:1});
  var furBlood=new THREE.MeshStandardMaterial({map:furTex,color:0xc08080,roughness:1});
  var pants=new THREE.MeshStandardMaterial({color:0x0e0d10,roughness:1});
  var leather=new THREE.MeshStandardMaterial({color:0x0a0808,roughness:.5,metalness:.2});
  var voidMat=new THREE.MeshBasicMaterial({color:0x000000});
  var bone=new THREE.MeshStandardMaterial({color:0xd8d2bb,roughness:.6,emissive:0x1a1810});
  var hornMat=new THREE.MeshStandardMaterial({color:0x171210,roughness:.45,metalness:.25,side:THREE.DoubleSide});
  var blood=new THREE.MeshStandardMaterial({color:0x4a0000,roughness:.4,emissive:0x1a0000});
  var gold=new THREE.MeshStandardMaterial({color:0xb8921e,metalness:.85,roughness:.35});
  var wire=new THREE.MeshStandardMaterial({color:0x050505,roughness:.9});
  var sack=new THREE.MeshStandardMaterial({color:0x5a4730,roughness:1});
  var redEye=new THREE.MeshBasicMaterial({color:0xff1208}),greenEye=new THREE.MeshBasicMaterial({color:0x22ff44});
  var P=entityParts;

  var hips=G(0,1.09,0,entityMesh);hips.scale.setScalar(.88);P.hips=hips;
  // ---------- legs: thigh -> knee -> shin -> fur-cuffed boot ----------
  [-1,1].forEach(function(side){
    var leg=G(side*.15,0,0,hips);
    M(new THREE.CylinderGeometry(.085,.06,.58,8),pants,0,-.29,0,leg);
    var knee=G(0,-.58,0,leg);
    M(new THREE.SphereGeometry(.065,7,6),pants,0,0,0,knee);
    var shin=M(new THREE.CylinderGeometry(.055,.045,.58,8),pants,0,-.29,0,knee);
    var boot=G(0,-.6,0,knee);
    M(new THREE.CylinderGeometry(.075,.085,.2,8),leather,0,.1,0,boot);
    M(new THREE.BoxGeometry(.13,.09,.3),leather,0,-.01,.07,boot);
    var cuff=M(new THREE.TorusGeometry(.085,.04,6,10),fur,0,.2,0,boot);cuff.rotation.x=Math.PI/2;
    M(new THREE.SphereGeometry(.03,6,6),gold,0.0,.12,.1,boot);
    if(side<0){P.legL=leg;P.kneeL=knee;}else{P.legR=leg;P.kneeR=knee;}
  });
  // ---------- torso: torn Santa coat revealing ribs ----------
  var torso=G(0,.05,0,hips);P.torso=torso;
  M(new THREE.CylinderGeometry(.22,.13,.5,10),skin,0,.28,0,torso);                       // starved waist
  var body=M(new THREE.CylinderGeometry(.27,.34,.82,12,1,true),coat,0,.55,0,torso);       // coat shell
  var chestHole=M(new THREE.SphereGeometry(.15,10,8),new THREE.MeshStandardMaterial({color:0x2a0a0c,roughness:.7}),0,.78,.19,torso);chestHole.scale.set(1,1.3,.4);
  for(var r=0;r<5;r++){var rib=M(new THREE.TorusGeometry(.16-r*.012,.014,5,12,Math.PI*1.1),bone,0,.9-r*.075,.2,torso);rib.rotation.x=Math.PI/2;rib.rotation.z=Math.PI*.05;}
  M(new THREE.BoxGeometry(.11,.78,.06),fur,0,.5,.3,torso).rotation.z=.02;                  // matted fur placket
  var hemFur=M(new THREE.TorusGeometry(.33,.06,7,16),furBlood,0,.14,0,torso);hemFur.rotation.x=Math.PI/2;
  var collarFur=M(new THREE.TorusGeometry(.2,.07,7,14),fur,0,.97,.03,torso);collarFur.rotation.x=Math.PI/2.4;
  M(new THREE.CylinderGeometry(.285,.285,.07,12),leather,0,.35,0,torso);                  // belt
  M(new THREE.BoxGeometry(.13,.11,.03),gold,0,.35,.29,torso);
  for(var bi=0;bi<3;bi++){M(new THREE.SphereGeometry(.022,6,6),gold,-.12+bi*.12,.19+bi%2*.06,.3,torso);}
  for(var tt=0;tt<9;tt++){                                                                // swaying coat tatters
    var tg=G(Math.cos(tt/9*6.283)*.32,.12,Math.sin(tt/9*6.283)*.32,torso);tg.rotation.y=-tt/9*6.283+Math.PI/2;
    var strip=M(new THREE.ConeGeometry(.07,.5+Math.random()*.25,4),coat,0,-.28,0,tg);strip.rotation.x=Math.PI;S.wTatters.push(tg);
  }
  // sack of presents (and something moving inside) on his back
  var sk=M(new THREE.SphereGeometry(.34,10,8),sack,0,.55,-.38,torso);sk.scale.set(1,1.25,.8);
  M(new THREE.CylinderGeometry(.06,.1,.18,6),sack,0,1.05,-.38,torso);
  var sackHand=G(0,.34,0,sk);P.sackHand=sackHand;sackHand.position.set(0,.5,0);
  M(new THREE.CylinderGeometry(.018,.012,.32,5),skin,0,.18,0,sackHand);
  for(var f=0;f<3;f++){var fc=M(new THREE.ConeGeometry(.008,.1,4),bone,(f-1)*.02,.36,0,sackHand);}
  for(var d=0;d<4;d++){M(new THREE.CylinderGeometry(.012,.008,.3+d*.08,4),blood,-.2+d*.13,.18,-.17,sk);}
  // ---------- neck + head ----------
  var neck=G(0,.98,.06,torso);P.neck=neck;
  M(new THREE.CylinderGeometry(.045,.065,.3,7),skin,0,.12,0,neck);
  var skull=M(new THREE.SphereGeometry(1,16,14),skin,0,.34,.06,neck);skull.scale.set(.2,.31,.23);
  var brow=M(new THREE.BoxGeometry(.3,.045,.08),skin,0,.42,.2,neck);brow.rotation.z=0;
  var browL=M(new THREE.BoxGeometry(.15,.04,.07),skin,-.08,.43,.2,neck);browL.rotation.z=-.4;
  var browR=M(new THREE.BoxGeometry(.15,.04,.07),skin,.08,.43,.2,neck);browR.rotation.z=.4;
  [-1,1].forEach(function(side){
    var sock=M(new THREE.SphereGeometry(.06,10,8),voidMat,side*.075,.37,.2,neck);sock.scale.z=.55;
    var eye=M(new THREE.SphereGeometry(.03,8,8),side<0?redEye:greenEye,side*.075,.37,.25,neck);
    var halo=new THREE.Sprite(new THREE.SpriteMaterial({map:xmasState.haloTex||(xmasState.haloTex=(function(){var c=document.createElement('canvas');c.width=c.height=64;var g=c.getContext('2d');var q=g.createRadialGradient(32,32,0,32,32,32);q.addColorStop(0,'rgba(255,255,255,1)');q.addColorStop(.3,'rgba(255,255,255,.4)');q.addColorStop(1,'rgba(255,255,255,0)');g.fillStyle=q;g.fillRect(0,0,64,64);return new THREE.CanvasTexture(c);})()),color:side<0?0xff2010:0x20ff40,transparent:true,blending:THREE.AdditiveBlending,depthWrite:false,opacity:.9}));
    halo.scale.set(.32,.32,.32);halo.position.set(side*.075,.37,.27);neck.add(halo);
    M(new THREE.ConeGeometry(.02,.1,4),voidMat,side*.03,.27,.255,neck).rotation.x=-Math.PI/2.2;   // nose pits
    // horns: arcs that rise from the skull and sweep outward, with bone tips
    var hg=G(0,0,0,neck);hg.scale.x=side;
    var horn=M(new THREE.TorusGeometry(.45,.04,6,16,1.15),hornMat,.57,.45,0,hg);horn.rotation.z=Math.PI-1.15;
    var tip=M(new THREE.ConeGeometry(.035,.2,6),bone,.39+.06,.86+.03,0,hg);tip.rotation.z=-1.14;
    // cheek spikes
    var ch=M(new THREE.ConeGeometry(.03,.17,5),bone,side*.15,.24,.14,neck);ch.rotation.z=side*-Math.PI/2.3;
    // stitched grin
    for(var st=0;st<4;st++){M(new THREE.BoxGeometry(.007,.045,.008),wire,side*(.07+st*.02),.15+(st%2)*.005,.2,neck);}
  });
  // jaw (animated) + teeth + tongue
  var jaw=G(0,.2,.1,neck);P.jaw=jaw;
  M(new THREE.BoxGeometry(.17,.05,.18),skin,0,-.07,.05,jaw);
  var tongue=M(new THREE.BoxGeometry(.045,.012,.1),new THREE.MeshStandardMaterial({color:0x5a1822,roughness:.4}),0,-.035,.06,jaw);P.tongue=tongue;
  for(var ti=-4;ti<=4;ti++){
    M(new THREE.ConeGeometry(.008,.07+(ti%2?.03:0),4),bone,ti*.019,-.01,.13,jaw);
    M(new THREE.ConeGeometry(.008,.08+(ti%2?0:.03),4),bone,ti*.019,.17,.21,neck).rotation.x=Math.PI;
  }
  // matted blood-stained beard
  for(var bd=0;bd<22;bd++){
    var a=-1.25+bd*(2.5/21);var bg=G(Math.sin(a)*.12,-.03,.1+Math.cos(a)*.06,jaw);
    var len=.28+Math.random()*.5;var bm=M(new THREE.CylinderGeometry(.014,.003,len,4),bd%4===0?furBlood:fur,0,-len/2,0,bg);S.wBeard.push(bg);
  }
  // tattered Santa hat (bendy, drooping) with fur brim and rotting pompom
  var hatBase=G(0,.56,.02,neck);hatBase.rotation.x=-.12;
  var brimF=M(new THREE.TorusGeometry(.21,.055,7,16),fur,0,0,0,hatBase);brimF.rotation.x=Math.PI/2;
  M(new THREE.CylinderGeometry(.17,.215,.26,12,1,true),coat,0,.13,0,hatBase);
  var hatMid=G(0,.26,0,hatBase);P.hatMid=hatMid;hatMid.rotation.z=.55;
  M(new THREE.CylinderGeometry(.1,.17,.24,10,1,true),coat,0,.12,0,hatMid);
  var hatTip=G(0,.24,0,hatMid);P.hatTip=hatTip;hatTip.rotation.z=.9;
  M(new THREE.ConeGeometry(.1,.3,10,1,true),coat,0,.15,0,hatTip);
  var pom=M(new THREE.SphereGeometry(.07,8,7),furBlood,0,.33,0,hatTip);
  var pb=M(new THREE.SphereGeometry(.07,6,6),gold,0.02,.4,0,hatTip);pb.scale.setScalar(.35);
  // tangled string lights wound round neck + horns
  var wr=M(new THREE.TorusGeometry(.1,.007,5,14),wire,0,.1,0,neck);wr.rotation.x=Math.PI/2;
  var bpos=[[.1,.1,0],[-.1,.1,.03],[0,.1,.1],[.14,.55,0],[-.2,.62,0],[.22,.72,.02],[-.3,.78,0],[.07,.1,-.09]];
  bpos.forEach(function(p,i){var col=[0xff2a2a,0x2aff5a,0xffc23a][i%3];var m=M(new THREE.SphereGeometry(.026,6,5),new THREE.MeshBasicMaterial({color:col}),p[0],p[1],p[2],neck);S.wBulbs.push({m:m,col:new THREE.Color(col)});});
  // ---------- arms: shoulder -> elbow -> hand w/ claws ----------
  [-1,1].forEach(function(side){
    var arm=G(side*.34,.88,0,torso);arm.rotation.z=side*.12;
    M(new THREE.SphereGeometry(.07,8,7),coat,0,0,0,arm);
    M(new THREE.CylinderGeometry(.052,.04,.72,8),coat,0,-.36,0,arm);
    var elbow=G(0,-.72,0,arm);
    M(new THREE.SphereGeometry(.045,7,6),skin,0,0,0,elbow);
    M(new THREE.CylinderGeometry(.04,.026,.78,7),skin,0,-.39,0,elbow);
    var cuff=M(new THREE.TorusGeometry(.05,.032,6,10),furBlood,0,-.05,0,elbow);cuff.rotation.x=Math.PI/2;
    var hand=G(0,-.8,0,elbow);
    M(new THREE.SphereGeometry(.045,7,6),skin,0,0,0,hand);
    for(var k=-1;k<=1;k++){
      var fg=G(k*.03,-.03,.02,hand);
      M(new THREE.CylinderGeometry(.01,.008,.14,4),skin,0,-.07,0,fg);
      M(new THREE.ConeGeometry(.012,.22,4),bone,0,-.22,0,fg).rotation.x=Math.PI;
      (side<0?S.wFingersL:S.wFingersR).push(fg);
    }
    M(new THREE.SphereGeometry(.03,6,6),blood,side*.02,-.3,.03,elbow);
    if(side<0){P.armL=arm;P.elbowL=elbow;}else{P.armR=arm;P.elbowR=elbow;
      // blood-tipped candy cane held like a crook
      var cg=G(0,.02,.04,hand);P.cane=cg;
      var tex=new THREE.CanvasTexture((function(){var c=document.createElement('canvas');c.width=16;c.height=64;var g=c.getContext('2d');g.fillStyle='#e8e4dc';g.fillRect(0,0,16,64);g.fillStyle='#a8101a';for(var i=-2;i<8;i++){g.beginPath();g.moveTo(0,i*8);g.lineTo(16,i*8-6);g.lineTo(16,i*8+2);g.lineTo(0,i*8+8);g.fill();}return c;})());tex.wrapS=tex.wrapT=THREE.RepeatWrapping;tex.repeat.set(1,4);
      var cm=new THREE.MeshStandardMaterial({map:tex,roughness:.3,metalness:.1});
      M(new THREE.CylinderGeometry(.03,.03,1.7,8),cm,0,-.2,0,cg);
      var hk=M(new THREE.TorusGeometry(.17,.032,7,12,Math.PI*1.25),cm,.17,.65,0,cg);
      M(new THREE.ConeGeometry(.03,.14,6),blood,.07,.5,0,cg).rotation.z=2.2;
    }
  });
  entityMesh.scale.setScalar(0.85);
  entityMesh.position.copy(entityPosition);
  entityMesh.traverse(function(o){if(o.isMesh)o.castShadow=true;});
  scene.add(entityMesh);
}

/* ============ CAMERAS ============ */
function setupSecurityCameras(){
  camScene = scene;
  securityCams = [
    new THREE.PerspectiveCamera(60, 300 / 190, 0.5, 80),
    new THREE.PerspectiveCamera(60, 300 / 190, 0.5, 80),
    new THREE.PerspectiveCamera(60, 300 / 190, 0.5, 80)
  ];
  securityCams[0].position.set(-30, 3.4, -30); securityCams[0].lookAt(-15, 1, -15);
  securityCams[1].position.set(30, 3.4, -35); securityCams[1].lookAt(15, 1, -15);
  securityCams[2].position.set(0, 3.4, 35); securityCams[2].lookAt(0, 1, 0);
  var canvas = document.getElementById('cam-canvas');
  camRenderer = new THREE.WebGLRenderer({ canvas: canvas, antialias: false });
  camRenderer.setSize(300, 190);
}
function switchCam(idx){
  activeCamIdx = idx;
  document.querySelectorAll('.cam-btn').forEach(function(btn, i){
    btn.classList.toggle('active', i === idx);
  });
  var names = ["CAM 01 - EAST WING", "CAM 02 - WEST VAULT", "CAM 03 - SOUTH ELEVATOR"];
  document.getElementById('cam-name').innerText = names[idx];
}

/* ================== CONTROLS ================== */
function clearMovementInput(){
  moveForward = moveBackward = moveLeft = moveRight = false;
  turnL = turnR = lookU = lookD = false;
  isSprinting = false;
  isCranking = false;
  updateStanceUISafe();
}
function updateStanceUISafe(){
  var s=document.getElementById('stance-indicator');
  if(s) s.innerText=isCrouching?'STANCE: CROUCHING (STEALTH)':'STANCE: WALKING';
}
function setupControls(){
  if (controlsBound) return;
  controlsBound = true;
  document.addEventListener('keydown', function(e){
    if (isDead || !gameStarted) return;
    if(isNoteOpen){ if(e.code==='Escape'||e.code==='KeyE'){e.preventDefault();closeNoteReader();} return; }
    if (isPaused && e.code !== 'KeyP') return;
    switch (e.code) {
      case 'KeyP': togglePause(); break;
      case 'KeyW': moveForward = true; break;
      case 'KeyS': moveBackward = true; break;
      case 'KeyA': moveLeft = true; break;
      case 'KeyD': moveRight = true; break;
      case 'Space':
        if (isGrounded && !isVaulting) checkOrTriggerVault();
        break;
      case 'ShiftLeft':
      case 'ShiftRight':
        if (stamina > 5) { isSprinting = true; isCrouching = false; }
        updateStanceUI(); break;
      case 'KeyC':
        isCrouching = true; isSprinting = false;
        updateStanceUI(); break;
      case 'KeyF':
        isCranking = true;
        alertMonsterToNoise(camera.position, 20);
        break;
      case 'KeyE': handleInteraction(); break;
      case 'KeyG': throwHarvestGourd(); break;
      case 'ArrowLeft': turnL = true; break;
      case 'ArrowRight': turnR = true; break;
      case 'ArrowUp': lookU = true; break;
      case 'ArrowDown': lookD = true; break;
    }
  });
  document.addEventListener('keyup', function(e){
    // Key-up can be missed when the browser loses focus; always stop that key immediately.
    switch (e.code) {
      case 'KeyW': moveForward = false; break;
      case 'KeyS': moveBackward = false; break;
      case 'KeyA': moveLeft = false; break;
      case 'KeyD': moveRight = false; break;
      case 'ShiftLeft':
      case 'ShiftRight': isSprinting = false; updateStanceUI(); break;
      case 'KeyC': isCrouching = false; updateStanceUI(); break;
      case 'KeyF': isCranking = false; break;
      case 'ArrowLeft': turnL = false; break;
      case 'ArrowRight': turnR = false; break;
      case 'ArrowUp': lookU = false; break;
      case 'ArrowDown': lookD = false; break;
    }
  });
  window.addEventListener('blur', clearMovementInput);
  document.addEventListener('visibilitychange', function(){ if(document.hidden) clearMovementInput(); });
  window.addEventListener('pagehide', clearMovementInput);
  document.addEventListener('pointerlockchange', function(){ if(!document.pointerLockElement) clearMovementInput(); });
  document.addEventListener('click', function(){
    if (!document.body.classList.contains('touch-device') && gameStarted && !isDead && !isTerminalOpen && !isNoteOpen && !isPaused && document.pointerLockElement !== document.body) {
      try {
        var r = document.body.requestPointerLock();
        if (r && r.catch) r.catch(function(){});
      } catch (e) {}
    }
  });
  var lastMouseX = null, lastMouseY = null;
  document.addEventListener('mousemove', function(e){
    var active = !document.body.classList.contains('touch-device') && !(renderer && renderer.xr && renderer.xr.isPresenting) && !isDead && gameStarted && !isTerminalOpen && !isNoteOpen && !isPaused;
    if (!active) { lastMouseX = e.clientX; lastMouseY = e.clientY; return; }
    var locked = document.pointerLockElement === document.body || (renderer && renderer.domElement && document.pointerLockElement === renderer.domElement);
    var dx = locked ? (e.movementX || 0) : (lastMouseX === null ? 0 : e.clientX - lastMouseX);
    var dy = locked ? (e.movementY || 0) : (lastMouseY === null ? 0 : e.clientY - lastMouseY);
    lastMouseX = e.clientX; lastMouseY = e.clientY;
    // If pointer lock is unavailable, moving the mouse still turns the camera.
    if (!locked && e.buttons !== 0) return;
    camera.rotation.order = 'YXZ';
    camera.rotation.y -= dx * 0.0022 * settings.sens;
    camera.rotation.x -= dy * 0.0022 * settings.sens * (settings.invertY ? -1 : 1);
    camera.rotation.x = Math.max(-Math.PI / 2.3, Math.min(Math.PI / 2.3, camera.rotation.x));
  });
}
function updateStanceUI(){
  var s = document.getElementById('stance-indicator');
  if (isSprinting) s.innerText = "STANCE: SPRINTING (NOISY)";
  else if (isCrouching) s.innerText = "STANCE: CROUCHING (STEALTH)";
  else s.innerText = "STANCE: WALKING";
}
function findVaultWindow(){
  var f = new THREE.Vector3(0, 0, -1).applyQuaternion(camera.quaternion);
  f.y = 0; f.normalize();
  for (var wi = 0; wi < windows.length; wi++) {
    var w = windows[wi];
    var rel = camera.position.clone().sub(w.position); rel.y = 0;
    var along = new THREE.Vector3(w.normal.z, 0, w.normal.x);
    if (Math.abs(rel.dot(w.normal)) < 1.5 && Math.abs(rel.dot(along)) < 1.2 && Math.abs(f.dot(w.normal)) > 0.5) return w;
  }
  return null;
}
function breakWindowGlass(w){
  if(!w || w.broken) return false;
  playGlassShatterSound();
  w.broken=true;
  if(w.glassMesh){
    var old=w.glassMesh;
    scene.remove(old);
    interactables=interactables.filter(function(o){return o!==old;});
    if(old.material && old.material.dispose) old.material.dispose();
    if(old.geometry && old.geometry.dispose) old.geometry.dispose();
    w.glassMesh=null;
  }
  // A brief spray of shards sells the break, then the opening remains clear and safe.
  for(var i=0;i<13;i++){
    var shard=new THREE.Mesh(new THREE.TetrahedronGeometry(0.08+Math.random()*0.11),new THREE.MeshBasicMaterial({color:i%3===0?0xb8d7dd:0x6f9ba5,transparent:true,opacity:.82}));
    shard.position.set(w.position.x+(Math.random()-.5)*1.9,w.position.y+1.15+Math.random()*1.1,w.position.z+(Math.random()-.5)*.12);
    scene.add(shard); windowShards.push({mesh:shard,vel:new THREE.Vector3((Math.random()-.5)*4,1+Math.random()*3,(Math.random()-.5)*4),life:.85});
  }
  try{playSound(880,'triangle',0.22,0.32);setTimeout(function(){playSound(190,'sawtooth',0.45,0.22);},55);}catch(e){}
  return true;
}
function vaultThroughWindow(w){
  if(!w || isVaulting) return;
  var firstBreak=breakWindowGlass(w);
  var rel=camera.position.clone().sub(w.position);rel.y=0;
  var relN=rel.dot(w.normal);var side=relN>=0?-1:1;
  isVaulting=true;vaultProgress=0;vaultStartPos=camera.position.clone();
  // Snap to the centreline of the actual window opening before crossing. The old
  // camera-relative endpoint could leave the player beside the opening and inside
  // the perpendicular end wall on the upstairs landing.
  vaultEndPos.copy(w.position).addScaledVector(w.normal,side*2.15);
  vaultEndPos.y=(vrSessionActive()?0:(isCrouching?CROUCH_HEIGHT:STAND_HEIGHT)) + (w.floorY || 0);
  playVaultSound();
  if(firstBreak){
    // The first shatter is a loud event: the Warden is drawn to the broken window.
    // Target a reachable floor cell beside the window, not the glass/wall itself.
    // A target embedded in a wall can leave the pathfinder with no route and make him appear frozen.
    if(!navGrids) buildNavGrids();
    var noiseLevel=(w.floorY>3.6)?1:0;
    var noiseCell=navNearest(navGrids[noiseLevel],w.position.x,w.position.z,7);
    if(noiseCell>=0){
      glassNoisePos.set(NAV_MIN+(noiseCell%NAV_N)+0.5,noiseLevel?4.2:0,NAV_MIN+Math.floor(noiseCell/NAV_N)+0.5);
    } else { glassNoisePos.copy(w.position); }
    glassNoiseTimer=14;
    monsterTargetPos.copy(glassNoisePos); monsterState='investigate';
    monsterPath=null; monsterRepathTimer=0; monsterPathIdx=0; monsterPatrolSet=false;
    showTransientMsg('GLASS SHATTERED! THE WARDEN HEARD IT — HIDE!');
  } else {
    showTransientMsg('BROKEN WINDOW — THE OPENING IS CLEAR. VAULT THROUGH SAFELY.');
  }
}
function updateWindowShards(delta){
  for(var i=windowShards.length-1;i>=0;i--){
    var sh=windowShards[i];sh.life-=delta;sh.vel.y-=9.8*delta;sh.mesh.position.addScaledVector(sh.vel,delta);sh.mesh.rotation.x+=delta*7;sh.mesh.rotation.z+=delta*5;
    if(sh.mesh.material)sh.mesh.material.opacity=Math.max(0,sh.life/.85);
    if(sh.life<=0){scene.remove(sh.mesh);sh.mesh.geometry.dispose();sh.mesh.material.dispose();windowShards.splice(i,1);}
  }
}

function checkOrTriggerVault(){
  var w=findVaultWindow();
  if(w){vaultThroughWindow(w);}else{playerVelocityY=JUMP_STRENGTH;isGrounded=false;alertMonsterToNoise(camera.position,14);}
}
function alertMonsterToNoise(pos, radius){
  if (entityPosition.distanceTo(pos) < radius) {
    if (monsterState === 'patrol' || monsterState === 'stalk') {
      monsterTargetPos.copy(pos);
      monsterTargetPos.y = getWalkableFloorHeight(pos.x, pos.z, pos.y);
      monsterState = 'investigate';
    } else if (monsterState === 'investigate') {
      monsterTargetPos.copy(pos);
      monsterTargetPos.y = getWalkableFloorHeight(pos.x, pos.z, pos.y);
    }
  }
}

/* ================== INTERACTIONS ================== */
function handleInteraction(){
  if (isNoteOpen) { closeNoteReader(); return; }
  if (isTerminalOpen) return;
  var raycaster = new THREE.Raycaster();
  raycaster.setFromCamera(new THREE.Vector2(0, 0), camera);
  var hits = raycaster.intersectObjects(interactables, true);
  if (hits.length === 0 || hits[0].distance >= 3.2) return;

  var obj = hits[0].object;
  while (obj && !obj.userData.type && obj.parent) obj = obj.parent;
  var data = obj.userData;

  if (data.type === 'door') {
    if (!data.isAnimating) {
      data.isOpen = !data.isOpen;
      data.targetRotation = data.isOpen ? Math.PI / 2 : 0;
      data.isAnimating = true;
      playDoorCreak();
      alertMonsterToNoise(data.pos, 16);
      if (data.isOpen) trySpawnFuseFromDoor(data);
    }
  } else if (data.type === 'archiveSeal') {
    if(obj.userData.collected)return;
    obj.userData.collected=true;obj.visible=false;if(obj.parent)obj.parent.visible=false;archiveSealsFound++;
    playSound(420+archiveSealsFound*110,'triangle',.28,.16);
    showTransientMsg('ARCHIVE SEAL RECOVERED ('+archiveSealsFound+'/3).');
    updateObjective();
  } else if (data.type === 'fuse') {
    scene.remove(obj);
    interactables = interactables.filter(function(i){ return i !== obj; });
    fuseObjects = fuseObjects.filter(function(f){ return f !== obj; });
    fusesCollected++;
    playSound(520, 'sine', 0.2, 0.15);
    alertMonsterToNoise(camera.position, 45);
    showTransientMsg('Fuse taken (' + fusesCollected + '/6). Insert them at the FUSE BOX on the south wall (left of the lever).');
    updateObjective();
  } else if (data.type === 'note') {
    if (!data.read) { data.read = true; if (data.i >= 0 && data.i < 5) { notesFound++; codeDigits[data.i] = data.d; } }
    openNoteReader(data.title || 'RECOVERED DOCUMENT', data.t);
    playSound(330, 'triangle', 0.15, 0.1);
    updateObjective();
  } else if (data.type === 'console') {
    openTerminal();
  } else if (data.type === 'fusebox') {
    if (fusesInserted) { showTransientMsg("Fuses already inserted."); return; }
    if (fusesCollected < 6) { showTransientMsg("FUSE BOX: Need all 6 fuses. You have " + fusesCollected + "/6."); return; }
    fusesInserted = true;
    if (fuseBoxMesh) {
      fuseBoxMesh.slots.forEach(function(s){
        s.slot.material.color.setHex(0x00ff88);
        s.slot.material.emissive.setHex(0x00aa55);
        s.slot.material.emissiveIntensity = 1.3;
        s.slotLight.color.setHex(0x00ff88);
        s.slotLight.intensity = 1.2;
      });
      fuseBoxMesh.screen.material.color.setHex(0x00ff66);
    }
    playSound(620, 'sine', 0.5, 0.2);
    setTimeout(function(){ playSound(880, 'sine', 0.4, 0.15); }, 120);
    showTransientMsg("FUSES INSERTED. Enter the security code, then pull the lever to power the elevator.");
    alertMonsterToNoise(camera.position, 40);
    updateObjective();
    checkElevatorActivation();
  } else if (data.type === 'lever') {
    if (leverMesh && leverMesh.pulled) { showTransientMsg("Lever already pulled."); return; }
    if (!fusesInserted) { showTransientMsg("LEVER: Fuses not inserted at the fuse box."); return; }
    if (!codeEntered) { showTransientMsg("LEVER: Code not entered at the terminal."); return; }
    leverMesh.pulled = true;
    leverPulled = true;
    if (leverMesh.pivot) leverMesh.pivot.rotation.x = -Math.PI * 0.42;
    playSound(180, 'sawtooth', 0.6, 0.28);
    setTimeout(function(){ playSound(90, 'sine', 0.8, 0.3); }, 160);
    setTimeout(function(){ playSound(650, 'triangle', 0.5, 0.22); }, 420);
    exitUnlocked = true;
    alarmActive = true;
    if (elevatorMesh) {
      elevatorMesh.opening = true;
      elevatorMesh.dangerLight.intensity = 2.5;
      elevatorMesh.dangerLight.color.setHex(0x00ff44);
    }
    showTransientMsg("THE ELEVATOR IS POWERED. GO TO THE ELEVATOR.");
    updateObjective();
  } else if (data.type === 'elevator') {
    if (exitUnlocked) enterElevatorStory();
    else showTransientMsg("ELEVATOR: Insert all fuses, enter the code, and pull the lever first.");
  } else if (data.type === 'window') {
    var targetWindow=data.windowRef || findVaultWindow();
    if(targetWindow){ vaultThroughWindow(targetWindow); } else { showTransientMsg('MOVE CLOSER TO THE WINDOW TO VAULT THROUGH IT.'); }
  }
}
function openNoteReader(title,body){
  isNoteOpen=true;clearMovementInput();
  try{document.exitPointerLock();}catch(e){}
  document.getElementById('note-title').innerText=title;
  document.getElementById('note-body').innerText=body;
  document.getElementById('note-reader').classList.add('open');
}
function closeNoteReader(){
  var reader=document.getElementById('note-reader');if(!reader)return;
  reader.classList.remove('open');isNoteOpen=false;clearMovementInput();
  if(!document.body.classList.contains('touch-device')&&gameStarted&&!isDead&&!isPaused&&!isTerminalOpen){try{var r=document.body.requestPointerLock();if(r&&r.catch)r.catch(function(){});}catch(e){}}
}
function showTransientMsg(t){
  var el = document.getElementById('toast');
  if (!el) {
    el = document.createElement('div');
    el.id = 'toast';
    el.style.cssText = 'position:absolute;top:18%;left:50%;transform:translateX(-50%);background:rgba(0,0,0,.9);border:1px solid #b30000;color:#fff;padding:10px 18px;font-size:13px;letter-spacing:1px;z-index:12;max-width:560px;text-align:center;line-height:1.5;pointer-events:none;transition:opacity .3s;border-radius:4px';
    document.getElementById('game-container').appendChild(el);
  }
  el.innerText = t;
  el.style.opacity = '1';
  clearTimeout(el._t);
  el._t = setTimeout(function(){ el.style.opacity = '0'; }, Math.min(11000, 2200 + t.length * 45));
}
function openTerminal(){
  isTerminalOpen = true;
  try { document.exitPointerLock(); } catch(e) {}
  document.getElementById('terminal-ui').style.display = 'block';
  document.getElementById('term-hint').innerText = 'RECOVERED DIGITS: ' + codeDigits.join(' ');
  document.getElementById('term-input').focus();
}
function closeTerminal(){
  isTerminalOpen = false;
  document.getElementById('terminal-ui').style.display = 'none';
  try {
    var r = document.body.requestPointerLock();
    if (r && r.catch) r.catch(function(){});
  } catch(e) {}
}
function toggleRemoteDoors(){
  doors.forEach(function(d){
    d.isOpen = true;
    d.targetRotation = Math.PI / 2;
    d.isAnimating = true;
  });
  playDoorCreak();
  showTransientMsg("REMOTE COMMAND: ALL ARCHIVE DOORS OPENED");
}
function submitTerminalCode(){
  var input = document.getElementById('term-input').value.trim();
  if (input === secretCode) {
    codeEntered = true;
    playSound(650, 'sine', 0.5, 0.25);
    closeTerminal();
    showTransientMsg(fusesInserted ? "CODE ACCEPTED. THE ELEVATOR IS POWERED. GO TO THE ELEVATOR." : "CODE ACCEPTED. Now insert all 6 fuses into the fuse box.");
    updateObjective();
    checkElevatorActivation();
  } else {
    playSound(150, 'sawtooth', 0.3, 0.2);
    showTransientMsg("INVALID CODE. ACCESS DENIED.");
  }
}
function checkElevatorActivation(){
  if (fusesInserted && codeEntered && !exitUnlocked) {
    exitUnlocked = true;
    if(elevatorMesh){
      elevatorMesh.opening = true;
      elevatorMesh.dangerLight.intensity = 2.5;
      elevatorMesh.dangerLight.color.setHex(0x00ff44);
    }
    showTransientMsg("THE ELEVATOR IS POWERED. GO TO THE ELEVATOR.");
    updateObjective();
  }
}
function addWardenAntlers(){ /* horns, hat and lights are now part of the Warden's rig */ }
function addHarvestFloorDecor(){
  if(!scene||scene.getObjectByName('xmas-floor-decor'))return;
  var root=new THREE.Group();root.name='xmas-floor-decor';scene.add(root);
  var coat=new THREE.MeshStandardMaterial({color:0x6a1016,roughness:1}),hatM=new THREE.MeshStandardMaterial({color:0x8a0f16,roughness:1}),fur=new THREE.MeshStandardMaterial({color:0xcfc9b8,roughness:1}),skin=new THREE.MeshStandardMaterial({color:0x8d8b7c,roughness:1}),blood=new THREE.MeshStandardMaterial({color:0x3a0408,roughness:.35,polygonOffset:true,polygonOffsetFactor:-2,polygonOffsetUnits:-2});
  function victim(x,y,z,rot){var g=new THREE.Group();g.position.set(x,y,z);g.rotation.y=rot;root.add(g);
    var pool=new THREE.Mesh(new THREE.CircleGeometry(.9,12),blood);pool.rotation.x=-Math.PI/2;pool.position.set(.15,.025,0);g.add(pool);
    var torso=new THREE.Mesh(new THREE.CylinderGeometry(.3,.33,.8,8),coat);torso.rotation.z=Math.PI/2;torso.position.y=.3;g.add(torso);
    var belt=new THREE.Mesh(new THREE.CylinderGeometry(.34,.34,.08,8),new THREE.MeshStandardMaterial({color:0x0a0a0a}));belt.rotation.z=Math.PI/2;belt.position.set(.05,.3,0);g.add(belt);
    var head=new THREE.Mesh(new THREE.SphereGeometry(.2,8,7),skin);head.position.set(.62,.28,0);g.add(head);
    var hat=new THREE.Mesh(new THREE.ConeGeometry(.2,.5,8),hatM);hat.position.set(.78,.36,0);hat.rotation.z=-1.25;g.add(hat);
    var brim=new THREE.Mesh(new THREE.TorusGeometry(.2,.05,6,10),fur);brim.position.set(.68,.3,0);brim.rotation.y=Math.PI/2;g.add(brim);
    var pom=new THREE.Mesh(new THREE.SphereGeometry(.07,6,6),fur);pom.position.set(1.04,.28,0);g.add(pom);
    var legs=new THREE.Mesh(new THREE.CylinderGeometry(.12,.1,.9,6),new THREE.MeshStandardMaterial({color:0x0e0d10}));legs.rotation.z=Math.PI/2;legs.position.set(-.8,.12,.1);g.add(legs);
    var sk=new THREE.Mesh(new THREE.SphereGeometry(.4,8,6),new THREE.MeshStandardMaterial({color:0x5a4730,roughness:1}));sk.scale.set(1,.8,.8);sk.position.set(-.1,.3,.55);g.add(sk);
  }
  [[-25,0,9],[30,0,-8],[5,0,34],[-38,0,-10],[8,7.2,12],[23,7.2,18],[25,7.2,6]].forEach(function(a,i){victim(a[0],a[1]+.18,a[2],i*.8);});
  var shardMat=new THREE.MeshStandardMaterial({color:0xa0141c,roughness:.15,metalness:.9,side:THREE.DoubleSide});
  [[-16,0,18],[18,0,-16],[35,0,34],[-34,0,-28],[8,7.2,20],[22,7.2,8],[25,7.2,24],[6,7.2,25]].forEach(function(a){
    for(var i=0;i<14;i++){var sh=new THREE.Mesh(new THREE.TetrahedronGeometry(.04+Math.random()*.05),shardMat);sh.position.set(a[0]+(Math.random()-.5)*1.4,a[1]+.04,a[2]+(Math.random()-.5)*1.4);sh.rotation.set(Math.random()*3,Math.random()*3,Math.random()*3);root.add(sh);}
  });
}
var archiveSealsFound=0, archiveSealObjects=[];
function spawnFloor2Objectives(){
  archiveSealObjects.forEach(function(o){if(o&&o.parent)scene.remove(o);});archiveSealObjects=[];archiveSealsFound=0;
  // Three distinct archive records replace the fuse/code task on the second floor.
  [[7,7.2,-7],[23,7.2,-8],[15,7.2,-24]].forEach(function(v,i){
    var group=new THREE.Group();group.position.set(v[0],v[1]+1.05,v[2]);
    var core=new THREE.Mesh(new THREE.OctahedronGeometry(.34,0),new THREE.MeshStandardMaterial({color:0xb58b45,emissive:0x4b2608,emissiveIntensity:.9,metalness:.55,roughness:.35}));group.add(core);
    var ring=new THREE.Mesh(new THREE.TorusGeometry(.55,.035,8,20),new THREE.MeshBasicMaterial({color:0xd9b36c}));ring.rotation.x=Math.PI/2;group.add(ring);
    var trigger=new THREE.Mesh(new THREE.SphereGeometry(.9,8,6),new THREE.MeshBasicMaterial({visible:false}));trigger.userData={type:'archiveSeal',sealIndex:i};group.add(trigger);scene.add(group);archiveSealObjects.push(group);interactables.push(trigger);
  });
  updateObjective();
}
function transitionToFloor2(){
  var screen=document.getElementById('elevator-story-screen');if(screen)screen.style.display='none';
  isDead=false;gameStarted=true;currentFloor=2;camera.position.set(15,7.2+STAND_HEIGHT,10);playerVelocityY=0;isGrounded=true;
  var ui=document.getElementById('ui-overlay');if(ui)ui.style.display='flex';var cross=document.getElementById('crosshair');if(cross)cross.style.display='block';var mc=document.getElementById('mobile-controls');if(mc&&document.body.classList.contains('touch-device'))mc.style.display='flex';
  if(entityMesh){entityPosition.set(22,7.2,22);entityMesh.position.copy(entityPosition);monsterState='hunt';monsterTargetPos.set(15,7.2,10);}
  if(wallShadow){wallShadow.visible=false;shadowState='hidden';shadowTimer=18+Math.random()*20;}
  if(typeof initGhost==='function'){ghostTimer=18;}
  spawnFloor2Objectives();
  showTransientMsg('THE ELEVATOR DESCENDS INTO THE LOWER ARCHIVES. FIND THE 3 ARCHIVE SEALS.');
}
function disposeThreeScene(oldScene){
  if (!oldScene || !oldScene.traverse) return;
  var geometries = new Set(), materials = new Set(), textures = new Set();
  oldScene.traverse(function(o){
    if (o.geometry) geometries.add(o.geometry);
    if (o.material) {
      var list = Array.isArray(o.material) ? o.material : [o.material];
      list.forEach(function(m){
        if (!m || materials.has(m)) return;
        materials.add(m);
        Object.keys(m).forEach(function(k){ if (m[k] && m[k].isTexture) textures.add(m[k]); });
      });
    }
  });
  textures.forEach(function(t){ try { t.dispose(); } catch(e){} });
  materials.forEach(function(m){ try { m.dispose(); } catch(e){} });
  geometries.forEach(function(g){ try { g.dispose(); } catch(e){} });
}

/* Restart in-place instead of reloading the Apps Script iframe, which can show a blank/blue page. */
function retryGame(){
  var button = document.querySelector('#gameover-screen .btn');
  if (button) { button.disabled = true; button.textContent = 'REENTERING BLACKWOOD...'; }
  try {
    // Stop the old render loop and release its GPU resources.
    var oldRenderer = renderer, oldCamRenderer = camRenderer, oldScene = scene;
    if (oldRenderer) {
      try { oldRenderer.setAnimationLoop(null); } catch(e){}
      try { var xrSession = oldRenderer.xr && oldRenderer.xr.getSession && oldRenderer.xr.getSession(); if (xrSession) xrSession.end(); } catch(e){}
    }
    if (oldCamRenderer) { try { oldCamRenderer.dispose(); } catch(e){} }
    disposeThreeScene(oldScene);
    if (oldRenderer) {
      var oldCanvas = oldRenderer.domElement;
      try { oldRenderer.dispose(); } catch(e){}
      if (oldCanvas && oldCanvas.parentNode) oldCanvas.parentNode.removeChild(oldCanvas);
    }
    if (grainTimer) { clearInterval(grainTimer); grainTimer = null; }
    var grainOverlay = document.getElementById('film-grain-overlay');
    if (grainOverlay) grainOverlay.remove();

    // Reset all run-specific state before generating a brand-new randomized level.
    battery = 100; stamina = 100; fusesCollected = 0; notesFound = 0;
    isNoteOpen = false; fusesInserted = false; codeEntered = false; leverPulled = false;
    exitUnlocked = false; alarmActive = false; moveForward = moveBackward = moveLeft = moveRight = false;
    isSprinting = false; isCrouching = false; isCranking = false; isTerminalOpen = false;
    isDead = false; isPaused = false; gameStarted = true;
    isVaulting = false; vaultProgress = 0; vaultStartPos = null; vaultEndPos = null;
    playerVelocityY = 0; isGrounded = true; velocity.set(0,0,0); direction.set(0,0,0);
    turnL = turnR = lookU = lookD = false;
    codeDigits = ['?','?','?','?','?']; stepTimer = 0; lastCrank = 0;
    interactables = []; doors = []; windows = []; windowShards = []; fuseObjects = [];
    colliders = []; flickerLights = []; securityCams = []; activeCamIdx = 0;
    monsterState = 'patrol'; monsterTargetPos.set(0,0,0); entityPosition.set(15,0,2.5);
    entityMesh = null; entityParts = {}; monsterStairDirection = 0; monsterStairPhase = 0; monsterUsingStairs = false;
    stalkTimer = 0; stalkAngle = 0; stalkDir = 1; stalkRadius = 9;
    lastStalkSound = 0; stalkingCooldown = 0; lastMonsterPos.set(40,0,40); stuckTimer = 0;
    monsterScareCooldown = 0; monsterAnimTime = 0; monsterLastGrowl = 0;
    glassNoiseTimer = 0; glassNoisePos.set(0,0,0); prevTime = performance.now();
    isCranking = false; duckAmount = 0;
    fuseBoxMesh = null; leverMesh = null; elevatorMesh = null;

    var overlay = document.getElementById('jumpscare-overlay');
    if (overlay) { overlay.style.display = 'none'; overlay.setAttribute('aria-hidden','true'); overlay.classList.remove('scare-active'); }
    var gameOver = document.getElementById('gameover-screen');
    if (gameOver) {
      gameOver.style.display = 'none';
      var title = gameOver.querySelector('.death-title');
      var sub = gameOver.querySelector('.death-sub');
      var btn = gameOver.querySelector('.btn');
      if (title) { title.innerText = 'YOU WERE CONSUMED'; title.style.cssText = ''; }
      if (sub) sub.innerText = 'The entity found you in the darkness of Floor B3.';
      if (btn) { btn.innerText = 'TRY AGAIN'; btn.setAttribute('onclick','retryGame()'); btn.disabled = false; }
    }
    var term = document.getElementById('terminal-ui'); if (term) term.style.display = 'none';
    var noteReader = document.getElementById('note-reader'); if (noteReader) noteReader.classList.remove('open');
    var termInput = document.getElementById('term-input'); if (termInput) termInput.value = '';
    var toast = document.getElementById('toast'); if (toast) toast.style.opacity = '0';
    var objective = document.getElementById('objective'); if (objective) objective.innerText = 'OBJECTIVE: Collect 6 fuses and find 5 code notes.';
    var titleScreen = document.getElementById('title-screen'); if (titleScreen) titleScreen.style.display = 'none';
    var settingsScreen = document.getElementById('settings-screen'); if (settingsScreen) settingsScreen.style.display = 'none';
    var pauseMenu = document.getElementById('pause-screen'); if (pauseMenu) pauseMenu.style.display = 'none';
    var ui = document.getElementById('ui-overlay'); if (ui) ui.style.display = 'flex';
    var crosshair = document.getElementById('crosshair'); if (crosshair) crosshair.style.display = 'block';
    document.body.classList.add('game-active');

    scene = null; camera = null; renderer = null; flashlight = null; flashlightTarget = null;
    camRenderer = null; camScene = null; alarmLight = null; audioPrimed = audioPrimed || false;
    initScene();
    if (camera) { camera.position.set(0, STAND_HEIGHT, 0); camera.rotation.set(0,0,0); camera.rotation.order = 'YXZ'; }
    if (button) { button.disabled = false; }
    if (!document.body.classList.contains('touch-device') && !(renderer && renderer.xr && renderer.xr.isPresenting)) {
      try { var lock = document.body.requestPointerLock(); if (lock && lock.catch) lock.catch(function(){}); } catch(e){}
    }
  } catch(err) {
    console.error('Retry failed:', err);
    if (button) { button.disabled = false; button.textContent = 'TRY AGAIN'; }
    showTransientMsg('Restart failed. Please refresh the game page once and try again.');
  }
}

function triggerVictory(){
  isDead = true;
  try { document.exitPointerLock(); } catch(e) {}
  var g = document.getElementById('gameover-screen');
  g.querySelector('.death-title').innerText = 'YOU ESCAPED';
  g.querySelector('.death-title').style.cssText = 'color:#00ff66;text-shadow:0 0 15px #00ff66';
  g.querySelector('.death-sub').innerText = 'The elevator groans upward. Behind the sealed door, Daniel is alive. Below, the Warden goes silent... for now.';
  g.querySelector('.btn').innerText = 'PLAY AGAIN';
  g.querySelector('.btn').setAttribute('onclick', 'retryGame()');
  g.style.display = 'flex';
}

/* ================== PLAYER ================== */
function getWalkableFloorHeight(x,z,referenceY){
  // referenceY prevents the overlapping loft footprint from teleporting ground-floor players upward.
  if(referenceY===undefined || referenceY===null) referenceY=STAND_HEIGHT;
  // A broad, forgiving stair lane reaches the floor on both ends; height matches the visible treads.
  if(x>12.9 && x<17.1 && z<=3.2 && z>=-15.1){
    var ramp=Math.max(0,Math.min(7.2,((3-z)/18)*7.2));
    // Only treat it as a stair if the body is up at stair height; otherwise you're walking under the flight.
    if(referenceY>=ramp+0.6) return ramp;
  }
  // The archive loft spans the actual walled rectangle, and only players already at loft height can use it.
  if(x>=2.3 && x<=27.7 && z<=-2.3 && z>=-27.7 && referenceY>4.5) return 7.2;
  return 0;
}
function updatePlayer(delta){
  if (!gameStarted || isDead || isPaused || isTerminalOpen || isNoteOpen) {
    moveForward=moveBackward=moveLeft=moveRight=false;
    isSprinting=false; isCranking=false;
    return;
  }
  if (isVaulting) {
    vaultProgress += delta * 2.5;
    camera.position.lerpVectors(vaultStartPos, vaultEndPos, vaultProgress);
    camera.position.y += Math.sin(vaultProgress * Math.PI) * 0.4;
    if (vaultProgress >= 1.0) {
      isVaulting = false;
      camera.position.copy(vaultEndPos);
    }
    return;
  }
  if (gameStarted && !isTerminalOpen) {
    camera.rotation.y += ((turnL ? 1 : 0) - (turnR ? 1 : 0)) * 2.0 * delta;
    camera.rotation.x = Math.max(-1.2, Math.min(1.2, camera.rotation.x + ((lookU ? 1 : 0) - (lookD ? 1 : 0)) * 1.5 * delta));
  }

  playerVelocityY += GRAVITY * delta; camera.position.y += playerVelocityY * delta;
  var targetEyeHeight = (vrSessionActive() ? 0 : (isCrouching ? CROUCH_HEIGHT : STAND_HEIGHT)) + getWalkableFloorHeight(camera.position.x,camera.position.z,camera.position.y);
  if (camera.position.y <= targetEyeHeight) {
    camera.position.y = targetEyeHeight;
    playerVelocityY = 0;
    if (!isGrounded) { playThudSound(); alertMonsterToNoise(camera.position, 12); }
    isGrounded = true;
  } else isGrounded = false;

  currentFloor=camera.position.y>9?2:1;
  flashlight.position.copy(camera.position);
  var dir = new THREE.Vector3(0, 0, -1).applyQuaternion(camera.quaternion);
  flashlightTarget.position.copy(camera.position).add(dir);

  if (isCranking) {
    battery = Math.min(100, battery + 0.9);
    playCrankSound();
  } else {
    battery = Math.max(0, battery - 0.035);
  }
  flashlight.intensity = (battery / 100) * 6;
  document.getElementById('battery-level').style.width = battery + '%';

  var isMoving = moveForward || moveBackward || moveLeft || moveRight;
  if (isSprinting && isMoving && stamina > 0) {
    stamina = Math.max(0, stamina - 0.45);
    if (stamina <= 0) { isSprinting = false; updateStanceUI(); }
    alertMonsterToNoise(camera.position, 22);
  } else {
    stamina = Math.min(100, stamina + 0.25);
  }
  document.getElementById('stamina-level').style.width = stamina + '%';

  if (!isTerminalOpen) {
    direction.z = Number(moveForward) - Number(moveBackward);
    direction.x = Number(moveRight) - Number(moveLeft);
    direction.normalize();
    var speed = 3.7;
    if (isSprinting) speed = 6.1;
    else if (isCrouching) speed = 2.0;
    var yaw = camera.rotation.y;
    if(vrSessionActive()){
      try{
        var xrCam=renderer.xr.getCamera(camera);
        var hd=new THREE.Vector3();xrCam.getWorldDirection(hd);
        yaw=Math.atan2(-hd.x,-hd.z);
      }catch(e){}
    }
    var dx = (direction.x * Math.cos(yaw) - direction.z * Math.sin(yaw)) * speed * delta;
    var dz = (-direction.x * Math.sin(yaw) - direction.z * Math.cos(yaw)) * speed * delta;
    var prevZ = camera.position.z;
    camera.position.x += dx;
    resolveCollisions();
    var resolvedX = camera.position.x;
    camera.position.z = prevZ;
    camera.position.x = resolvedX;
    camera.position.z += dz;
    resolveCollisions();
    if (isMoving && isGrounded) {
      stepTimer -= delta;
      if (stepTimer <= 0) {
        stepTimer = isSprinting ? 0.27 : isCrouching ? 0.75 : 0.5;
        var onStairs = camera.position.x > 12.8 && camera.position.x < 17.2 && camera.position.z <= 3 && camera.position.z >= -15;
        if(onStairs){
          // Heavy hollow wooden tread plus a short iron rattle; triggered on each stair step.
          playSound(isSprinting?105:82,'triangle',.16,isSprinting?.24:.18);
          playSound(420,'square',.045,.035);
          alertMonsterToNoise(camera.position,isSprinting?19:11);
        } else playFootstep(isSprinting, isCrouching);
      }
    } else stepTimer = 0;
  }
}

/* ================== DOORS ANIMATION ================== */
function updateElevator(){
  if(!elevatorMesh || !elevatorMesh.opening) return;
  elevatorMesh.openProgress=Math.min(1,elevatorMesh.openProgress+0.035);
  var slide=elevatorMesh.openProgress*0.78;
  elevatorMesh.leftDoor.position.x=-0.74-slide;
  elevatorMesh.rightDoor.position.x=0.74+slide;
  if(elevatorMesh.indicatorFace) elevatorMesh.indicatorFace.material.color.setHex(0x36ff83);
  if(elevatorMesh.callLight) elevatorMesh.callLight.intensity=1.1;
}
function enterElevatorStory(){
  if(isDead) return;
  isDead=true;
  clearMovementInput();
  try{document.exitPointerLock();}catch(e){}
  var screen=document.getElementById('elevator-story-screen');
  if(screen) screen.style.display='flex';
  var ui=document.getElementById('ui-overlay'); if(ui) ui.style.display='none';
  var cross=document.getElementById('crosshair'); if(cross) cross.style.display='none';
  var interaction=document.getElementById('interaction-msg'); if(interaction) interaction.style.display='none';
  var controls=document.getElementById('mobile-controls'); if(controls) controls.style.display='none';
  if(typeof stopMenuMusic==='function') stopMenuMusic();
  var story=document.querySelector('#elevator-story-screen .story-line');if(story)story.innerHTML="THE ELEVATOR DESCENDS...<br><br>YOU REALLY THOUGHT YOU COULD FIND YOUR BROTHER IN HERE?<br><br>YOU DON'T KNOW WHAT HAPPENED TO THIS PLACE.<br><br>KEEP GOING DEEPER.";
  setTimeout(transitionToFloor2,6500);
}
function updateDoors(){
  doors.forEach(function(d){
    if (d.isAnimating) {
      var diff = d.targetRotation - d.pivot.rotation.y;
      d.pivot.rotation.y += diff * 0.1;
      if (Math.abs(diff) < 0.008) {
        d.pivot.rotation.y = d.targetRotation;
        d.isAnimating = false;
      }
    }
  });
}

/* ================== FUSE ANIM ================== */
function updateFuses(t){
  fuseObjects.forEach(function(f){
    var u = f.userData;
    if (u.ring) u.ring.rotation.z += 0.02;
    if (u.ring2) u.ring2.rotation.z -= 0.03;
    if (u.core) {
      u.core.rotation.y += 0.03;
      u.core.position.y = u.baseY + Math.sin(t * 0.002 + u.phase) * 0.05;
    }
    if (u.light) u.light.intensity = 1.1 + Math.sin(t * 0.005 + u.phase) * 0.5;
  });
}


/* ================== WALL SHADOW: NEW HUNTING ENTITY ==================
   It begins as a flat silhouette on a wall. Looking directly at it in time makes it
   retreat. If ignored, it peels away from the wall and pursues the player. Glass
   ornaments are deliberately fantastical distraction props: a hit makes it retreat. */
var shadowWallSpots=[
  {x:0,y:1.72,z:-49.05,ry:0,home:[0,0,-46.6]},
  {x:-49.05,y:1.72,z:2,ry:Math.PI/2,home:[-46.6,0,2]},
  {x:49.05,y:1.72,z:-3,ry:-Math.PI/2,home:[46.6,0,-3]},
  {x:3.08,y:8.92,z:-9,ry:0,home:[3.08,7.2,-6.6]},
  {x:26.92,y:8.92,z:-20,ry:Math.PI,home:[26.92,7.2,-17.6]},
  {x:15.25,y:8.92,z:-27.05,ry:0,home:[15.25,7.2,-24.6]},
  {x:3.05,y:8.92,z:-20,ry:Math.PI/2,home:[5.5,7.2,-20]},
  {x:26.95,y:8.92,z:-8,ry:-Math.PI/2,home:[24.5,7.2,-8]}
];
function makeShadowSprite(){
  var c=document.createElement('canvas');c.width=256;c.height=512;var g=c.getContext('2d');
  g.clearRect(0,0,256,512);g.fillStyle='#020203';g.shadowColor='#000';g.shadowBlur=16;
  g.beginPath();g.ellipse(128,83,42,55,0,0,Math.PI*2);g.fill();
  g.beginPath();g.moveTo(84,50);g.quadraticCurveTo(92,8,138,0);g.quadraticCurveTo(182,-2,196,44);g.lineTo(180,40);g.quadraticCurveTo(152,22,128,34);g.lineTo(172,52);g.closePath();g.fill();g.strokeStyle='rgba(210,20,30,.6)';g.lineWidth=2;g.stroke();g.fillStyle='#d8d4c6';g.beginPath();g.arc(196,50,9,0,6.28);g.fill();g.fillStyle='#020203';
  g.beginPath();g.moveTo(93,128);g.quadraticCurveTo(58,145,60,245);g.lineTo(78,300);g.lineTo(178,300);g.lineTo(196,245);g.quadraticCurveTo(198,145,163,128);g.closePath();g.fill();
  g.beginPath();g.moveTo(75,150);g.lineTo(34,280);g.lineTo(48,292);g.lineTo(103,210);g.fill();
  g.beginPath();g.moveTo(181,150);g.lineTo(222,280);g.lineTo(208,292);g.lineTo(153,210);g.fill();
  g.beginPath();g.moveTo(90,285);g.lineTo(82,490);g.lineTo(111,490);g.lineTo(130,320);g.lineTo(145,490);g.lineTo(174,490);g.lineTo(166,285);g.closePath();g.fill();
  g.shadowBlur=0;g.fillStyle='#ff2a22';g.beginPath();g.ellipse(111,88,7,11,-.12,0,Math.PI*2);g.ellipse(145,88,7,11,.12,0,Math.PI*2);g.fill();
  var tex=new THREE.CanvasTexture(c);tex.needsUpdate=true;
  return new THREE.Mesh(new THREE.PlaneGeometry(1.7,3.45),new THREE.MeshBasicMaterial({map:tex,transparent:true,depthWrite:false,side:THREE.DoubleSide}));
}
function initWallShadow(){
  shadowProjectiles.forEach(function(p){scene.remove(p.mesh);});shadowProjectiles=[];
  if(shadowBody){scene.remove(shadowBody);shadowBody=null;}
  if(wallShadow){scene.remove(wallShadow);} wallShadow=makeShadowSprite();
  var spot=shadowWallSpots[Math.floor(Math.random()*shadowWallSpots.length)];
  wallShadow.position.set(spot.x,spot.y,spot.z);wallShadow.rotation.y=spot.ry;wallShadow.material.opacity=.88;wallShadow.visible=false;scene.add(wallShadow);
  shadowHome=spot;shadowPos.set(spot.home[0],spot.home[1],spot.home[2]);
  shadowState='hidden';shadowTimer=75+Math.random()*45;shadowChaseTime=0;shadowLookProgress=0;shadowThrowCooldown=0;
}
function spawnShadowBody(){
  var root=new THREE.Group(),black=new THREE.MeshBasicMaterial({color:0x010102}),eye=new THREE.MeshBasicMaterial({color:0xff2a22});
  function part(geo,x,y,z,sx,sy,sz,mat){var m=new THREE.Mesh(geo,mat);m.position.set(x,y,z);m.scale.set(sx,sy,sz);root.add(m);return m;}
  part(new THREE.SphereGeometry(.34,12,10),0,1.62,0,1,1.55,.72,black);
  part(new THREE.CylinderGeometry(.27,.34,1.12,9),0,.78,0,1.12,1,.68,black);
  part(new THREE.CylinderGeometry(.055,.09,.95,6),-.39,.72,0,1,1,1,black).rotation.z=-.2;
  part(new THREE.CylinderGeometry(.055,.09,.95,6),.39,.72,0,1,1,1,black).rotation.z=.2;
  part(new THREE.CylinderGeometry(.075,.1,.85,6),-.16,-.13,0,1,1,1,black).rotation.z=-.04;
  part(new THREE.CylinderGeometry(.075,.1,.85,6),.16,-.13,0,1,1,1,black).rotation.z=.04;
  part(new THREE.SphereGeometry(.075,10,8),-.12,1.68,.23,1.2,1,1,eye);
  part(new THREE.SphereGeometry(.075,10,8),.12,1.68,.23,1.2,1,1,eye);
  part(new THREE.ConeGeometry(.3,.62,8),.05,2.2,0,1,1,.8,black).rotation.z=-.35;
  return root;
}
var shadowBody=null;
function shadowRetreat(message){
  if(shadowBody){scene.remove(shadowBody);shadowBody=null;}
  shadowState='cooldown';shadowTimer=60;shadowChaseTime=0;
  if(wallShadow){wallShadow.visible=false;wallShadow.material.opacity=.88;}
  showTransientMsg(message||'THE SHADOW SLIPS BACK INTO THE WALL.');
}
function throwHarvestGourd(){
  if(!gameStarted||isPaused||isDead||!camera||shadowThrowCooldown>0)return;
  shadowThrowCooldown=.75;
  var g=new THREE.Group();
  var orange=new THREE.MeshStandardMaterial({color:0xb0121c,roughness:.12,metalness:.9});
  var dark=new THREE.MeshStandardMaterial({color:0xc9a227,roughness:.3,metalness:.85});
  var body=new THREE.Mesh(new THREE.SphereGeometry(.17,10,8),orange);body.scale.set(1,1,1);g.add(body);
  var stem=new THREE.Mesh(new THREE.CylinderGeometry(.04,.04,.06,8),dark);stem.position.y=.18;g.add(stem);
  var dir=new THREE.Vector3(0,0,-1).applyQuaternion(camera.quaternion).normalize();
  g.position.copy(camera.position).add(dir.clone().multiplyScalar(.7));g.position.y-=.08;scene.add(g);
  shadowProjectiles.push({mesh:g,vel:dir.multiplyScalar(18).add(new THREE.Vector3(0,2.8,0)),life:2.4});
  try{playSound(260,'triangle',.12,.09);}catch(e){}
}
function updateWallShadow(delta){
  if(!wallShadow||!camera)return;
  shadowThrowCooldown=Math.max(0,shadowThrowCooldown-delta);
  for(var i=shadowProjectiles.length-1;i>=0;i--){
    var q=shadowProjectiles[i];q.life-=delta;q.vel.y-=9.5*delta;q.mesh.position.addScaledVector(q.vel,delta);q.mesh.rotation.x+=delta*7;q.mesh.rotation.z+=delta*5;
    if(shadowState==='chasing'&&q.mesh.position.distanceTo(shadowPos.clone().add(new THREE.Vector3(0,1,0)))<1.35){shadowRetreat('THE ORNAMENT SHATTERS... THE SHADOW RECOILS INTO THE WALL!');q.life=0;}
    if(q.life<=0){scene.remove(q.mesh);shadowProjectiles.splice(i,1);}
  }
  if(shadowState==='hidden'){
    // It never appears at round start; each appearance is delayed and randomized.
    shadowTimer-=delta;
    if(shadowTimer<=0){
      var firstSpot=shadowWallSpots[Math.floor(Math.random()*shadowWallSpots.length)];
      shadowHome=firstSpot;shadowPos.set(firstSpot.home[0],firstSpot.home[1],firstSpot.home[2]);
      wallShadow.position.set(firstSpot.x,firstSpot.y,firstSpot.z);wallShadow.rotation.y=firstSpot.ry;
      wallShadow.visible=true;wallShadow.material.opacity=.88;shadowState='watching';
      shadowTimer=12+Math.random()*10;shadowLookProgress=0;
      showTransientMsg('SOMETHING IS WATCHING FROM THE WALLS...');
    }
  }else if(shadowState==='watching'){
    shadowTimer-=delta;
    var ray=new THREE.Raycaster();ray.setFromCamera(new THREE.Vector2(0,0),camera);
    // The player must actually illuminate the wall figure with the flashlight beam.
    var beamActive=!!flashlight && battery>5 && flashlight.intensity>.35;
    var looking=beamActive && ray.intersectObject(wallShadow,false).length>0 && camera.position.distanceTo(wallShadow.position)<22;
    shadowLookProgress=looking?shadowLookProgress+delta:Math.max(0,shadowLookProgress-delta*1.8);
    if(shadowLookProgress>.55){shadowRetreat('YOUR FLASHLIGHT CAUGHT THE WHITE EYES. THE SHADOW VANISHED.');return;}
    if(shadowTimer<=0){
      wallShadow.visible=false;shadowState='chasing';shadowBody=spawnShadowBody();shadowBody.position.copy(shadowPos);scene.add(shadowBody);
      showTransientMsg('IT LEFT THE WALL. RUN — THROW AN ORNAMENT WITH G!');
      try{playSound(72,'sawtooth',.45,.7);}catch(e){}
    }
  }else if(shadowState==='cooldown'){
    shadowTimer-=delta;if(shadowTimer<=0){
      // The full 60-second protection period has elapsed. Wait a further random interval.
      shadowState='hidden';shadowTimer=30+Math.random()*35;
    }
  }else if(shadowState==='chasing'&&shadowBody){
    shadowChaseTime+=delta;
    var targetFloor=getWalkableFloorHeight(camera.position.x,camera.position.z,camera.position.y);
    var target=new THREE.Vector3(camera.position.x,targetFloor,camera.position.z);
    var dx=target.x-shadowPos.x,dz=target.z-shadowPos.z,dist=Math.hypot(dx,dz);
    if(dist>.01){var step=Math.min(dist,4.35*delta);shadowPos.x+=dx/dist*step;shadowPos.z+=dz/dist*step;}
    shadowPos.y=target.y>3.6?7.2:0;shadowBody.position.copy(shadowPos);shadowBody.rotation.y=Math.atan2(dx,dz);
    shadowBody.position.y+=Math.sin(shadowChaseTime*8)*.06;
    if(dist<1.55){
      shadowState='caught';triggerJumpscare();
      setTimeout(function(){var go=document.getElementById('gameover-screen');if(go){go.querySelector('.death-title').innerText='THE WALL SHADOW FOUND YOU';go.querySelector('.death-sub').innerText='It was watching from the wall. The white eyes never blinked.';}},3350);
    }
  }
}

/* ================== ALIEN GHOST (non-lethal scare that calls the Warden) ================== */
var GHOST_INTERVAL = 120;          // seconds of play between appearances (about 2 minutes)
var ghostTimer = 120, ghostShowing = false, ghostAlertTimer = 0, ghostEl = null;
function initGhost(){
  ghostTimer = GHOST_INTERVAL + (Math.random() * 20 - 10);
  ghostShowing = false; ghostAlertTimer = 0;
  if (!document.getElementById('ghost-style')) {
    var st = document.createElement('style'); st.id = 'ghost-style';
    st.textContent =
      '#ghost-overlay{position:absolute;inset:0;z-index:99;display:none;align-items:center;justify-content:center;pointer-events:none;overflow:hidden;background:radial-gradient(ellipse at center,rgba(120,255,230,.22),rgba(0,10,12,.9) 75%)}' +
      '#ghost-overlay.on{display:flex;animation:ghostFlicker .09s steps(2,end) infinite}' +
      '#ghost-overlay.on .alien{animation:ghostLunge 2.25s cubic-bezier(.02,.92,.08,1) both}' +
      '.alien{position:relative;width:min(46vh,70vw);height:min(62vh,92vw);filter:drop-shadow(0 0 40px rgba(110,255,220,.8)) blur(.4px);opacity:.88}' +
      '.alien .head{position:absolute;inset:0;background:radial-gradient(ellipse at 50% 38%,#b8cfc6 0%,#7f9a91 55%,#37514a 100%);border-radius:50% 50% 46% 46% / 38% 38% 62% 62%;clip-path:ellipse(50% 50% at 50% 50%)}' +
      '.alien .eye{position:absolute;top:36%;width:30%;height:19%;background:radial-gradient(ellipse at 40% 35%,#1b2b2a 0%,#000 55%);border-radius:50%;box-shadow:inset 0 0 18px #000,0 0 22px rgba(130,255,230,.55)}' +
      '.alien .eye.l{left:10%;transform:rotate(24deg)}.alien .eye.r{right:10%;transform:rotate(-24deg)}' +
      '.alien .nose{position:absolute;top:60%;left:46%;width:8%;height:3%;border-radius:50%;background:#1e302c;box-shadow:-10px 0 0 #1e302c}' +
      '.alien .mouth{position:absolute;top:73%;left:38%;width:24%;height:2.2%;background:#0b1513;border-radius:50%;animation:ghostMouth .12s steps(2,end) infinite alternate}' +
      '#ghost-overlay .gtxt{position:absolute;bottom:9%;width:100%;text-align:center;color:#9ff;font:bold clamp(16px,3vw,32px) monospace;letter-spacing:.5em;text-shadow:0 0 14px #0ff,0 0 30px #088}' +
      '@keyframes ghostLunge{0%{transform:scale(.25) translateY(30%) skewX(0)}12%{transform:scale(1.1) translateY(0)}30%{transform:scale(.95) skewX(5deg)}55%{transform:scale(1.25) skewX(-6deg)}85%{transform:scale(1.4);opacity:.9}100%{transform:scale(1.6);opacity:0}}' +
      '@keyframes ghostFlicker{0%{filter:brightness(1) hue-rotate(0)}50%{filter:brightness(1.8) hue-rotate(25deg);transform:translate(3px,-2px)}100%{filter:brightness(.7);transform:translate(-3px,2px)}}' +
      '@keyframes ghostMouth{from{transform:scaleY(1) scaleX(1)}to{transform:scaleY(5) scaleX(1.15)}}';
    document.head.appendChild(st);
  }
  ghostEl = document.getElementById('ghost-overlay');
  if (ghostEl) ghostEl.remove();
  ghostEl = document.createElement('div'); ghostEl.id = 'ghost-overlay';
  ghostEl.innerHTML = '<div class="alien"><div class="santa-hat"><i class="pom"></i></div><div class="head"></div><div class="eye l"></div><div class="eye r"></div><div class="nose"></div><div class="mouth"></div><div class="fangs"></div><div class="xlights"><b style="left:6.0%;top:8.0%;background:#ff2a2a;box-shadow:0 0 20px 7px #ff2a2a;animation-delay:0.00s"></b><b style="left:14.0%;top:13.6%;background:#2aff5a;box-shadow:0 0 20px 7px #2aff5a;animation-delay:0.02s"></b><b style="left:22.0%;top:18.9%;background:#ffc23a;box-shadow:0 0 20px 7px #ffc23a;animation-delay:0.04s"></b><b style="left:30.0%;top:23.9%;background:#4a7aff;box-shadow:0 0 20px 7px #4a7aff;animation-delay:0.06s"></b><b style="left:38.0%;top:28.5%;background:#ff2a2a;box-shadow:0 0 20px 7px #ff2a2a;animation-delay:0.08s"></b><b style="left:46.0%;top:32.5%;background:#2aff5a;box-shadow:0 0 20px 7px #2aff5a;animation-delay:0.10s"></b><b style="left:54.0%;top:32.5%;background:#ffc23a;box-shadow:0 0 20px 7px #ffc23a;animation-delay:0.12s"></b><b style="left:62.0%;top:28.5%;background:#4a7aff;box-shadow:0 0 20px 7px #4a7aff;animation-delay:0.14s"></b><b style="left:70.0%;top:23.9%;background:#ff2a2a;box-shadow:0 0 20px 7px #ff2a2a;animation-delay:0.16s"></b><b style="left:78.0%;top:18.9%;background:#2aff5a;box-shadow:0 0 20px 7px #2aff5a;animation-delay:0.18s"></b><b style="left:86.0%;top:13.6%;background:#ffc23a;box-shadow:0 0 20px 7px #ffc23a;animation-delay:0.20s"></b><b style="left:94.0%;top:8.0%;background:#4a7aff;box-shadow:0 0 20px 7px #4a7aff;animation-delay:0.22s"></b></div><div class="tinsel"></div></div><div class="gtxt">MERRY CHRISTMAS... IT FOUND YOU</div>';
  document.getElementById('game-container').appendChild(ghostEl);
}
function playGhostSound(){
  if (!audioCtx) return;
  try {
    var now = audioCtx.currentTime;
    [[2400,260,.34,1.4,'sawtooth'],[1700,190,.26,1.3,'triangle'],[90,40,.4,1.2,'square']].forEach(function(l,i){
      var o = audioCtx.createOscillator(), g = audioCtx.createGain(), f = audioCtx.createBiquadFilter();
      var lfo = audioCtx.createOscillator(), lg = audioCtx.createGain();
      lfo.frequency.value = 38 + i * 9; lg.gain.value = l[0] * 0.08; lfo.connect(lg); lg.connect(o.frequency);
      o.type = l[4]; o.frequency.setValueAtTime(l[0], now); o.frequency.exponentialRampToValueAtTime(l[1], now + l[3]);
      f.type = i === 2 ? 'lowpass' : 'bandpass'; f.frequency.value = i === 2 ? 200 : 1400;
      g.gain.setValueAtTime(0.0001, now); g.gain.exponentialRampToValueAtTime(l[2], now + 0.03); g.gain.exponentialRampToValueAtTime(0.0001, now + l[3]);
      o.connect(f); f.connect(g); g.connect(OUT());
      o.start(now); lfo.start(now); o.stop(now + l[3] + .05); lfo.stop(now + l[3] + .05);
    });
  } catch(e){}
}
function triggerGhostScare(){
  if (ghostShowing || isDead) return;
  ghostShowing = true;
  if (ghostEl) { ghostEl.classList.remove('on'); void ghostEl.offsetWidth; ghostEl.classList.add('on'); }
  playGhostSound();
  // The shriek carries: the Warden is sent straight to you and keeps tracking you for a while.
  ghostAlertTimer = 25;
  showTransientMsg('SOMETHING SCREAMED... THE WARDEN IS COMING FOR YOU. MOVE!');
  setTimeout(function(){ if (ghostEl) ghostEl.classList.remove('on'); ghostShowing = false; }, 2250);
}
function updateGhost(delta){
  if (ghostAlertTimer > 0) ghostAlertTimer = Math.max(0, ghostAlertTimer - delta);
  if (ghostShowing) return;
  ghostTimer -= delta;
  if (ghostTimer > 0) return;
  if (isTerminalOpen || isNoteOpen || isVaulting) return;     // wait for a calmer moment
  if (Math.random() < 0.85) { triggerGhostScare(); ghostTimer = GHOST_INTERVAL + (Math.random() * 20 - 10); }
  else ghostTimer = 20;                                       // it held back this time; try again soon
}

/* ================== MONSTER AI ================== */
function hasLineOfSight(from,to){
  // Keep visibility conservative and stable; nearby walls still physically block movement.
  return true;
}
var monsterScareCooldown=0, monsterAnimTime=0, monsterLastGrowl=0;

/* ---- Navigation grids (1x1 cells). Level 0 = ground floor, level 1 = upstairs loft. ---- */
var NAV_MIN=-52, NAV_N=104, navGrids=null;
var _navG=new Float32Array(NAV_N*NAV_N), _navP=new Int32Array(NAV_N*NAV_N), _navC=new Uint8Array(NAV_N*NAV_N);
var monsterPath=null, monsterPathIdx=0, monsterPathLevel=0, monsterPathGoal=new THREE.Vector3(1e9,0,1e9), monsterRepathTimer=0;
var monsterPatrolSet=false, monsterMoving=false, monsterStuckTimer=0, monsterStuckStrikes=0, monsterStuckPos=new THREE.Vector3();
var STAIR_ENTRY_LOW=new THREE.Vector3(15,0,2.6), STAIR_ENTRY_HIGH=new THREE.Vector3(15,7.2,-15.5);
var STAIR_EXIT_HIGH=new THREE.Vector3(15,7.2,-15.4), STAIR_EXIT_LOW=new THREE.Vector3(15,0,2.9);

function navMarkRect(g,minX,maxX,minZ,maxZ,val){
  var x0=Math.max(0,Math.ceil(minX-NAV_MIN-.5)), x1=Math.min(NAV_N-1,Math.floor(maxX-NAV_MIN-.5));
  var z0=Math.max(0,Math.ceil(minZ-NAV_MIN-.5)), z1=Math.min(NAV_N-1,Math.floor(maxZ-NAV_MIN-.5));
  for(var cz=z0;cz<=z1;cz++) for(var cx=x0;cx<=x1;cx++) g[cz*NAV_N+cx]=val;
}
function buildNavGrids(){
  var r=0.62, g0=new Uint8Array(NAV_N*NAV_N), g1=new Uint8Array(NAV_N*NAV_N); g1.fill(1);
  navMarkRect(g1,3.1,26.9,-26.9,-3.1,0);                       // loft floor
  colliders.forEach(function(c){
    if(c.door||c.stairRail) return;                              // doors are passable (the Warden opens them)
    var upper=(c.floorY||0)>=3.6;                                // windows are walls for him either way
    navMarkRect(upper?g1:g0,c.minX-r,c.maxX+r,c.minZ-r,c.maxZ+r,1);
  });
  navMarkRect(g0,12.5,17.5,0.2,2.0,1);                           // the foot of the flight: only enterable on a real stair trip (he can still walk beneath the stairs at z<0)
  navMarkRect(g1,12.4,17.6,-15.0,-2.8,1);                        // the stairwell hole
  navGrids=[g0,g1];
}
function navFree(g,cx,cz){ return cx>=0&&cz>=0&&cx<NAV_N&&cz<NAV_N&&g[cz*NAV_N+cx]===0; }
function navNearest(g,x,z,maxR){
  var cx=Math.floor(x-NAV_MIN), cz=Math.floor(z-NAV_MIN);
  if(navFree(g,cx,cz)) return cz*NAV_N+cx;
  for(var r=1;r<=maxR;r++){
    var best=-1,bd=1e9;
    for(var dz=-r;dz<=r;dz++) for(var dx=-r;dx<=r;dx++){
      if(Math.max(Math.abs(dx),Math.abs(dz))!==r) continue;
      if(!navFree(g,cx+dx,cz+dz)) continue;
      var d=Math.hypot(NAV_MIN+cx+dx+.5-x,NAV_MIN+cz+dz+.5-z);
      if(d<bd){bd=d;best=(cz+dz)*NAV_N+cx+dx;}
    }
    if(best>=0) return best;
  }
  return -1;
}
function navLineClear(g,x0,z0,x1,z1){
  var dx=x1-x0,dz=z1-z0,d=Math.hypot(dx,dz),n=Math.max(1,Math.ceil(d/0.3));
  for(var i=1;i<=n;i++){
    var t=i/n; if(t*d<0.5) continue;
    if(!navFree(g,Math.floor(x0+dx*t-NAV_MIN),Math.floor(z0+dz*t-NAV_MIN))) return false;
  }
  return true;
}
function navFindPath(level,sx,sz,gx,gz){
  var g=navGrids[level], s=navNearest(g,sx,sz,10), t=navNearest(g,gx,gz,14);
  if(s<0||t<0) return null;
  var tx=t%NAV_N, tz=(t/NAV_N)|0;
  var H=function(i){return Math.hypot((i%NAV_N)-tx,((i/NAV_N)|0)-tz);};
  _navG.fill(Infinity); _navC.fill(0);
  var hk=[],hv=[];
  var push=function(v,k){var i=hk.length;hk.push(k);hv.push(v);while(i>0){var pr=(i-1)>>1;if(hk[pr]<=hk[i])break;var tk=hk[pr];hk[pr]=hk[i];hk[i]=tk;var tv=hv[pr];hv[pr]=hv[i];hv[i]=tv;i=pr;}};
  var pop=function(){var v=hv[0],lk=hk.pop(),lv=hv.pop();if(hk.length){hk[0]=lk;hv[0]=lv;var i=0,n=hk.length;for(;;){var l=2*i+1,r=l+1,m=i;if(l<n&&hk[l]<hk[m])m=l;if(r<n&&hk[r]<hk[m])m=r;if(m===i)break;var tk=hk[m];hk[m]=hk[i];hk[i]=tk;var tv=hv[m];hv[m]=hv[i];hv[i]=tv;i=m;}}return v;};
  _navG[s]=0; _navP[s]=-1; push(s,H(s));
  var best=s,bestH=H(s);
  while(hk.length){
    var cur=pop(); if(_navC[cur]) continue; _navC[cur]=1;
    if(cur===t){best=t;break;}
    var hc=H(cur); if(hc<bestH){bestH=hc;best=cur;}
    var cx=cur%NAV_N, cz=(cur/NAV_N)|0;
    for(var dz=-1;dz<=1;dz++) for(var dx=-1;dx<=1;dx++){
      if(!dx&&!dz) continue;
      var nx=cx+dx,nz=cz+dz; if(!navFree(g,nx,nz)) continue;
      if(dx&&dz&&(!navFree(g,cx+dx,cz)||!navFree(g,cx,cz+dz))) continue;   // no corner cutting
      var ni=nz*NAV_N+nx, ng=_navG[cur]+(dx&&dz?1.414:1);
      if(ng<_navG[ni]){_navG[ni]=ng;_navP[ni]=cur;push(ni,ng+H(ni));}
    }
  }
  var pts=[]; for(var c2=best;c2!==-1;c2=_navP[c2]) pts.push({x:NAV_MIN+(c2%NAV_N)+.5,z:NAV_MIN+((c2/NAV_N)|0)+.5});
  pts.reverse();
  // string-pull so he walks straight lines instead of zig-zagging cell to cell
  var out=[],px=sx,pz=sz,i=0;
  while(i<pts.length){
    var j=pts.length-1;
    while(j>i && !navLineClear(g,px,pz,pts[j].x,pts[j].z)) j--;
    out.push(pts[j]); px=pts[j].x; pz=pts[j].z; i=j+1;
  }
  return out;
}
// Real wall test for kills: windows, walls and closed doors all block him from grabbing you.
function monsterWallBetween(x0,z0,x1,z1,upper){
  for(var i=0;i<colliders.length;i++){
    var c=colliders[i];
    if(c.stairRail) continue;
    if(c.door && c.door.isOpen) continue;
    if(((c.floorY||0)>=3.6)!==upper) continue;
    var tmin=0,tmax=1,dx=x1-x0,dz=z1-z0,hit=true;
    if(Math.abs(dx)<1e-9){ if(x0<c.minX||x0>c.maxX) hit=false; }
    else { var a=(c.minX-x0)/dx,b=(c.maxX-x0)/dx; if(a>b){var t=a;a=b;b=t;} tmin=Math.max(tmin,a); tmax=Math.min(tmax,b); }
    if(hit){
      if(Math.abs(dz)<1e-9){ if(z0<c.minZ||z0>c.maxZ) hit=false; }
      else { var a2=(c.minZ-z0)/dz,b2=(c.maxZ-z0)/dz; if(a2>b2){var t2=a2;a2=b2;b2=t2;} tmin=Math.max(tmin,a2); tmax=Math.min(tmax,b2); }
    }
    if(hit && tmin<=tmax) return true;
  }
  return false;
}

function chooseMonsterSpawn(){
  buildNavGrids();
  // Corner / edge rooms only, well away from the player's start, the stair room and the loft above it.
  var cands=[[-38,-38],[-38,38],[38,38],[-38,0],[0,38]].filter(function(c){
    return Math.hypot(c[0],c[1])>34 && Math.hypot(c[0]-15,c[1]+15)>34 && Math.hypot(c[0]-15,c[1]-2.5)>30;
  });
  var pick=cands[Math.floor(Math.random()*cands.length)];
  var idx=navNearest(navGrids[0],pick[0],pick[1],8);
  if(idx>=0) entityPosition.set(NAV_MIN+(idx%NAV_N)+.5,0,NAV_MIN+((idx/NAV_N)|0)+.5);
  else entityPosition.set(pick[0],0,pick[1]);
  monsterStairDirection=0; monsterStairPhase=0; monsterUsingStairs=false;
  monsterPath=null; monsterPatrolSet=false; monsterState='patrol';
  monsterStuckTimer=0; monsterStuckStrikes=0; monsterStuckPos.copy(entityPosition);
  navGrids=null;   // rebuilt on first use, once every collider exists
}
function monsterPickPatrolTarget(level){
  if(level===1){
    var lp=[[8,-15],[22,-15],[6,-13],[24,-13],[15,-18]]; var q=lp[Math.floor(Math.random()*lp.length)];
    monsterTargetPos.set(q[0],7.2,q[1]);
  } else {
    var tries=0,w;
    do { w=WAYPOINTS[Math.floor(Math.random()*WAYPOINTS.length)]; tries++; }
    while(tries<8 && Math.hypot(w.x-entityPosition.x,w.z-entityPosition.z)<12);
    monsterTargetPos.set(w.x,0,w.z);
  }
  monsterPatrolSet=true;
}
function monsterOpenNearbyDoors(){
  if(entityPosition.y>3.6) return;
  doors.forEach(function(d){
    if(d.isOpen||d.isAnimating) return;
    if(Math.hypot(d.pos.x-entityPosition.x,d.pos.z-entityPosition.z)<2.4){
      d.isOpen=true; d.targetRotation=Math.PI/2; d.isAnimating=true;
      try{playDoorCreak();}catch(e){}
    }
  });
}
function monsterSteerPoint(level,tx,tz,delta){
  var g=navGrids[level], ex=entityPosition.x, ez=entityPosition.z;
  monsterRepathTimer-=delta;
  if(Math.hypot(tx-ex,tz-ez)<1.2 || navLineClear(g,ex,ez,tx,tz)){ monsterPath=null; return {x:tx,z:tz}; }
  if(!monsterPath || monsterRepathTimer<=0 || monsterPathLevel!==level || Math.hypot(tx-monsterPathGoal.x,tz-monsterPathGoal.z)>2.5){
    monsterPath=navFindPath(level,ex,ez,tx,tz); monsterPathIdx=0; monsterPathLevel=level;
    monsterPathGoal.set(tx,0,tz); monsterRepathTimer=0.7;
  }
  if(!monsterPath || !monsterPath.length) return null;
  while(monsterPathIdx<monsterPath.length-1 && Math.hypot(monsterPath[monsterPathIdx].x-ex,monsterPath[monsterPathIdx].z-ez)<0.7) monsterPathIdx++;
  var wp=monsterPath[monsterPathIdx];
  if(monsterPathIdx===monsterPath.length-1 && Math.hypot(wp.x-ex,wp.z-ez)<0.4) return null;   // as close as he can get (e.g. you're behind a window)
  return {x:wp.x,z:wp.z};
}
function updateMonster(delta){
  if(!entityMesh || !camera || isDead) return;
  if(!navGrids) buildNavGrids();
  monsterAnimTime += delta;
  monsterScareCooldown=Math.max(0,monsterScareCooldown-delta);
  var playerFloor=getWalkableFloorHeight(camera.position.x,camera.position.z,camera.position.y);
  var p=new THREE.Vector3(camera.position.x,playerFloor,camera.position.z);
  var monsterFloor=getWalkableFloorHeight(entityPosition.x,entityPosition.z,entityPosition.y+1.65);
  entityPosition.y=monsterFloor;
  var m=entityPosition.clone();
  var dist=m.distanceTo(p);
  if(ghostAlertTimer>0){
    monsterState='hunt'; monsterTargetPos.copy(p);
  } else if(glassNoiseTimer>0){
    glassNoiseTimer=Math.max(0,glassNoiseTimer-delta);
    monsterState='investigate'; monsterTargetPos.copy(glassNoisePos);
    if(entityPosition.distanceTo(glassNoisePos)<1.7) glassNoiseTimer=0;
  } else if(dist<48){
    monsterState = dist<13 ? 'hunt' : 'stalk';
    monsterTargetPos.copy(p);
  } else if(monsterState==='investigate' && entityPosition.distanceTo(monsterTargetPos)<1.2){
    monsterState='patrol'; monsterPatrolSet=false;
  }
  if(monsterState!=='patrol') monsterPatrolSet=false;

  var curLevel=entityPosition.y>3.6?1:0;
  if(monsterState==='patrol' && (!monsterPatrolSet || Math.hypot(monsterTargetPos.x-entityPosition.x,monsterTargetPos.z-entityPosition.z)<2.5 || (monsterTargetPos.y>3.6?1:0)!==curLevel)) monsterPickPatrolTarget(curLevel);
  var targetLevel=monsterTargetPos.y>3.6?1:0;

  // ---- Floor changes: walk to the foot/head of the stairs on the current floor, then climb the flight ----
  if(monsterStairDirection===0){
    if(monsterState!=='patrol' && targetLevel!==curLevel){ monsterStairDirection=targetLevel>curLevel?1:-1; monsterStairPhase=0; }
  } else if(monsterStairPhase===0 && targetLevel===curLevel){ monsterStairDirection=0; }
  var navTarget=monsterTargetPos, navLevel=curLevel, climbing=false, moveX=null, moveZ=null;
  if(monsterStairDirection!==0){
    if(monsterStairPhase===0){
      navTarget=monsterStairDirection===1?STAIR_ENTRY_LOW:STAIR_ENTRY_HIGH;
      navLevel=monsterStairDirection===1?0:1;
      if(Math.hypot(entityPosition.x-navTarget.x,entityPosition.z-navTarget.z)<1.0) monsterStairPhase=1;
    }
    if(monsterStairPhase===1){
      var exitP=monsterStairDirection===1?STAIR_EXIT_HIGH:STAIR_EXIT_LOW;
      if(monsterStairDirection===1?entityPosition.z<=exitP.z+0.25:entityPosition.z>=exitP.z-0.25){
        monsterStairDirection=0; monsterStairPhase=0; monsterPath=null;
      } else { climbing=true; moveX=exitP.x; moveZ=exitP.z; entityPosition.x+=(15-entityPosition.x)*Math.min(1,delta*5); }
    }
  }
  monsterUsingStairs=climbing;

  if(!climbing){
    monsterOpenNearbyDoors();
    var sp=monsterSteerPoint(navLevel,navTarget.x,navTarget.z,delta);
    if(sp){moveX=sp.x;moveZ=sp.z;}
  }

  var dx=0,dz=0,d=0; monsterMoving=false;
  if(moveX!==null){ dx=moveX-entityPosition.x; dz=moveZ-entityPosition.z; d=Math.sqrt(dx*dx+dz*dz); }
  if(d>0.12){
    var speed=monsterState==='hunt'?3.65:monsterState==='stalk'?1.8:monsterState==='investigate'?2.35:0.85;
    // Slightly more forgiving chase speed, while keeping a dangerous close-range burst.
    if(dist<8) speed=4.55;
    if(dist<4.5 && Math.sin(monsterAnimTime*17)>0.35) speed=5.45;
    if(climbing) speed=Math.min(speed,4.4);
    var step=Math.min(d,speed*delta);
    entityPosition.x += dx/d*step;
    entityPosition.z += dz/d*step;
    resolveMonsterCollisions();
    entityPosition.y=getWalkableFloorHeight(entityPosition.x,entityPosition.z,entityPosition.y+1.65);
    entityMesh.rotation.y=Math.atan2(dx,dz);
    monsterMoving=true;
  }

  // ---- Stuck recovery: repath, then snap to the nearest open floor cell ----
  monsterStuckTimer+=delta;
  if(monsterStuckTimer>1.2){
    var moved=Math.hypot(entityPosition.x-monsterStuckPos.x,entityPosition.z-monsterStuckPos.z);
    if(moved<0.3 && !climbing && d>0.5 && dist>2.5){
      monsterPath=null; monsterRepathTimer=0; monsterStuckStrikes++;
      if(monsterStuckStrikes>=2){
        var ci=navNearest(navGrids[curLevel],entityPosition.x,entityPosition.z,6);
        if(ci>=0){ entityPosition.x=NAV_MIN+(ci%NAV_N)+.5; entityPosition.z=NAV_MIN+((ci/NAV_N)|0)+.5; }
        monsterStuckStrikes=0;
      }
    } else monsterStuckStrikes=0;
    monsterStuckPos.copy(entityPosition); monsterStuckTimer=0;
  }
  entityMesh.position.copy(entityPosition);
  var horrorScale=dist<5?1.02:dist<14?0.90:0.83; // imposing close-up silhouette; no wall glow
  entityMesh.scale.setScalar(horrorScale);
  if(entityParts.torso){ entityParts.torso.rotation.z=Math.sin(monsterAnimTime*5.2)*0.07; entityParts.torso.rotation.x=Math.sin(monsterAnimTime*3.1)*0.04; }
  if(entityParts.neck){ entityParts.neck.rotation.x=dist<9?Math.sin(monsterAnimTime*17)*0.27:Math.sin(monsterAnimTime*2)*0.04; entityParts.neck.rotation.z=dist<5?Math.sin(monsterAnimTime*10)*0.28:Math.sin(monsterAnimTime*1.4)*0.055; }
  if(entityParts.jaw){ entityParts.jaw.rotation.x=dist<8?0.25+Math.abs(Math.sin(monsterAnimTime*15))*0.62:Math.abs(Math.sin(monsterAnimTime*2))*0.06; }
  if(entityParts.armL) entityParts.armL.rotation.x=Math.sin(monsterAnimTime*7)*0.18;
  if(entityParts.armR) entityParts.armR.rotation.x=-Math.sin(monsterAnimTime*7)*0.18;
  if(entityParts.legL) entityParts.legL.rotation.x=Math.sin(monsterAnimTime*8)*0.25*(monsterMoving?1:0.15);
  if(entityParts.legR) entityParts.legR.rotation.x=-Math.sin(monsterAnimTime*8)*0.25*(monsterMoving?1:0.15);
  if(typeof xmasWardenAnim==='function') xmasWardenAnim(monsterAnimTime,dist,monsterMoving,monsterState);
  // No proximity glow: the Warden should not cast a red halo on nearby walls.
  if(dist<2.05 && monsterScareCooldown<=0 && !monsterWallBetween(entityPosition.x,entityPosition.z,p.x,p.z,entityPosition.y>3.6)) triggerJumpscare();
  if(dist<32 && performance.now()-monsterLastGrowl>2600){ monsterLastGrowl=performance.now(); try{playSound(48,'sawtooth',0.55,0.55);}catch(e){} }
}
function triggerJumpscare(){
  if(isDead) return;
  // Sharper, full-screen scare pulse; keeps the existing Warden model and audio pipeline.
  var scareStyle=document.getElementById('warden-scare-upgrade');
  if(!scareStyle){scareStyle=document.createElement('style');scareStyle.id='warden-scare-upgrade';scareStyle.textContent='#jumpscare-overlay.scare-active{background:radial-gradient(ellipse at center,#5b0000 0%,#080000 58%,#000 100%)!important;animation:wardenImpact .11s steps(2,end) infinite!important}#jumpscare-overlay.scare-active>*{filter:contrast(1.65) brightness(1.25) drop-shadow(0 0 24px #b00000)!important;transform:scale(1.08);animation:wardenLunge .34s cubic-bezier(.08,.8,.12,1) both!important}@keyframes wardenImpact{0%{transform:translate(0,0)}25%{transform:translate(-9px,4px)}50%{transform:translate(8px,-5px)}75%{transform:translate(-4px,-2px)}100%{transform:translate(0,0)}}@keyframes wardenLunge{0%{transform:scale(.5) translateY(18vh)}65%{transform:scale(1.22) translateY(-2vh)}100%{transform:scale(1.08)}}';document.head.appendChild(scareStyle);}
  
  isDead=true; monsterScareCooldown=2;
  clearMovementInput();
  try{document.exitPointerLock();}catch(e){}
  var overlay=document.getElementById('jumpscare-overlay');
  overlay.style.display='flex';
  overlay.setAttribute('aria-hidden','false');
  overlay.classList.remove('scare-active');
  void overlay.offsetWidth;
  overlay.classList.add('scare-active');
  try{
    initAudio();
    // Use the layered jumpscare effect already defined in this game.
    playJumpscareSound();
  }catch(e){}
  setTimeout(function(){
    overlay.style.display='none';
    overlay.setAttribute('aria-hidden','true');
    overlay.classList.remove('scare-active');
    var g=document.getElementById('gameover-screen');
    g.querySelector('.death-title').innerText='THE WARDEN FOUND YOU';
    g.querySelector('.death-title').style.cssText='color:#ff0000;text-shadow:0 0 18px #f00,0 0 45px #900;animation:captionGlitch .07s steps(2,end) infinite';
    g.querySelector('.death-sub').innerText='You heard him breathing. You turned too late. He was already there.';
    g.querySelector('.btn').innerText='TRY AGAIN';
    g.querySelector('.btn').setAttribute('onclick','retryGame()');
    g.style.display='flex';
  },3300);
}

/* Adaptive mobile controls: touch-first devices get a joystick, drag-look and action buttons. */
function isTouchFirstDevice(){
  var ua=/Android|iPhone|iPad|iPod|Mobile/i.test(navigator.userAgent||'');
  var coarse=false;try{coarse=window.matchMedia('(pointer: coarse)').matches;}catch(e){}
  return ua || (navigator.maxTouchPoints>0 && coarse);
}
function setMobileMoveFromStick(dx,dy){
  var dead=0.22, nx=dx/48, ny=dy/48;
  moveForward=ny < -dead; moveBackward=ny > dead; moveLeft=nx < -dead; moveRight=nx > dead;
}
function setupMobileControls(){
  if(mobileControlsReady)return; mobileControlsReady=true;
  var mobile=isTouchFirstDevice();
  if(mobile){
    document.body.classList.add('touch-device');
    var cg=document.querySelector('.controls-grid');
    if(cg)cg.innerHTML='<div><span>LEFT JOYSTICK</span> MOVE</div><div><span>DRAG RIGHT SIDE</span> LOOK</div><div><span>JUMP / VAULT</span> BREAK WINDOWS</div><div><span>INTERACT</span> READ NOTES / USE OBJECTS</div><div><span>SPRINT</span> RUN LOUDLY</div><div><span>CROUCH</span> MOVE QUIETLY</div><div><span>HOLD LIGHT</span> CRANK FLASHLIGHT</div><div><span>THROW ORNAMENT</span> DISTRACT THE WALL SHADOW</div><div><span>PAUSE</span> STOP THE GAME</div>';
  }
  var pad=document.getElementById('move-pad'), thumb=document.getElementById('move-thumb');
  var stickId=null, centerX=0, centerY=0;
  if(pad){
    pad.addEventListener('pointerdown',function(e){if(!document.body.classList.contains('touch-device'))return; e.preventDefault();stickId=e.pointerId;pad.setPointerCapture(e.pointerId);var r=pad.getBoundingClientRect();centerX=r.left+r.width/2;centerY=r.top+r.height/2;moveStick(e.clientX,e.clientY);});
    pad.addEventListener('pointermove',function(e){if(e.pointerId===stickId){e.preventDefault();moveStick(e.clientX,e.clientY);}});
    function releaseStick(e){if(stickId!==null && (!e || e.pointerId===stickId)){stickId=null;moveForward=moveBackward=moveLeft=moveRight=false;thumb.style.transform='translate(-50%,-50%)';}}
    pad.addEventListener('pointerup',releaseStick);pad.addEventListener('pointercancel',releaseStick);pad.addEventListener('lostpointercapture',releaseStick);
  }
  function moveStick(x,y){var dx=x-centerX,dy=y-centerY,lim=39,len=Math.sqrt(dx*dx+dy*dy);if(len>lim){dx=dx/len*lim;dy=dy/len*lim;}thumb.style.transform='translate(calc(-50% + '+dx+'px),calc(-50% + '+dy+'px))';setMobileMoveFromStick(dx,dy);}
  function bindButton(id,down,up){var el=document.getElementById(id);if(!el)return;el.addEventListener('pointerdown',function(e){if(!document.body.classList.contains('touch-device'))return;e.preventDefault();el.classList.add('active');if(down)down(e);});var release=function(e){el.classList.remove('active');if(up)up(e);};el.addEventListener('pointerup',release);el.addEventListener('pointercancel',release);el.addEventListener('lostpointercapture',release);}
  bindButton('touch-vault',function(){if(gameStarted&&!isNoteOpen&&!isTerminalOpen&&!isPaused)checkOrTriggerVault();});
  bindButton('touch-interact',function(){if(gameStarted&&!isPaused){handleInteraction();}});
  bindButton('touch-sprint',function(){if(gameStarted){isSprinting=true;isCrouching=false;updateStanceUI();}},function(){isSprinting=false;updateStanceUI();});
  bindButton('touch-crouch',function(){isCrouching=!isCrouching;if(isCrouching)isSprinting=false;updateStanceUI();});
  bindButton('touch-flashlight',function(){if(gameStarted){isCranking=true;alertMonsterToNoise(camera.position,20);}},function(){isCranking=false;});
  bindButton('touch-throw',function(){if(gameStarted&&!isPaused&&!isDead)throwHarvestGourd();});
  bindButton('touch-pause',function(){if(gameStarted&&!isDead)togglePause();});
  // Touch-drag camera look only starts on the game canvas, not on buttons or joystick.
  var canvasArea=document.getElementById('canvas-container');
  if(canvasArea){
    canvasArea.addEventListener('pointerdown',function(e){if(!document.body.classList.contains('touch-device')||e.pointerType!=='touch'||!gameStarted||isPaused||isNoteOpen||isTerminalOpen)return;touchLookPointer=e.pointerId;touchLookX=e.clientX;touchLookY=e.clientY;try{canvasArea.setPointerCapture(e.pointerId);}catch(err){}});
    canvasArea.addEventListener('pointermove',function(e){if(e.pointerId!==touchLookPointer||!camera)return;e.preventDefault();var dx=e.clientX-touchLookX,dy=e.clientY-touchLookY;touchLookX=e.clientX;touchLookY=e.clientY;camera.rotation.y-=dx*.0055*settings.sens;camera.rotation.x-=dy*.0055*settings.sens*(settings.invertY?-1:1);camera.rotation.x=Math.max(-Math.PI/2.3,Math.min(Math.PI/2.3,camera.rotation.x));});
    var stopLook=function(e){if(!e||e.pointerId===touchLookPointer)touchLookPointer=null;};canvasArea.addEventListener('pointerup',stopLook);canvasArea.addEventListener('pointercancel',stopLook);canvasArea.addEventListener('lostpointercapture',stopLook);
  }
  window.addEventListener('blur',function(){if(document.body.classList.contains('touch-device')){moveForward=moveBackward=moveLeft=moveRight=false;isSprinting=false;isCranking=false;}});
}

/* WebXR VR mode: headset look + left-stick movement + controller actions. */
var vrButtonsPrev = {};
var vrSprintToggle = false;
var vrLastSnapTurn = 0;
var vrNoticeShown = false;
function vrSessionActive(){ return !!(renderer && renderer.xr && renderer.xr.isPresenting); }
function checkVRSupport(){
  var b=document.getElementById('vr-enter-btn');
  if(!b)return;
  if(navigator.xr && typeof navigator.xr.isSessionSupported==='function'){
    navigator.xr.isSessionSupported('immersive-vr').then(function(ok){b.style.display=ok?'inline-flex':'none';}).catch(function(){b.style.display='none';});
  }else b.style.display='none';
}
async function enterVR(){
  try{
    if(!navigator.xr || !navigator.xr.requestSession){
      showTransientMsg('VR needs a WebXR-compatible headset/browser and a secure HTTPS page.');
      return;
    }
    if(!scene){ initAudio(); initScene(); }
    var session=await navigator.xr.requestSession('immersive-vr',{optionalFeatures:['local-floor','bounded-floor','hand-tracking']});
    renderer.xr.setReferenceSpaceType('local-floor');
    // In WebXR the headset supplies the user's eye height; the Three.js camera is the moving rig.
    camera.position.y=0; playerVelocityY=0; isGrounded=true;
    await renderer.xr.setSession(session);
    document.body.classList.add('vr-device');
    document.body.classList.remove('touch-device');
    document.getElementById('mobile-controls').style.display='none';
    startGame();
    session.addEventListener('end',function(){
      document.body.classList.remove('vr-device');
      if(!isTouchFirstDevice()) document.body.classList.remove('touch-device');
      checkVRSupport();
    });
  }catch(err){
    console.warn('Could not enter VR:',err);
    showTransientMsg('Could not start VR. Try opening the game in your headset browser over HTTPS.');
  }
}
function updateVRControllerInput(){
  if(!vrSessionActive() || !gameStarted || isDead || isPaused || isNoteOpen || isTerminalOpen)return;
  var session=renderer.xr.getSession();
  if(!session)return;
  var sources=session.inputSources||[];
  var left=null,right=null;
  for(var i=0;i<sources.length;i++){
    var src=sources[i];
    if(!src.gamepad)continue;
    if(src.handedness==='left')left=src;
    else if(src.handedness==='right')right=src;
    else if(!left)left=src;
    else if(!right)right=src;
  }
  function axes(src){
    if(!src||!src.gamepad)return {x:0,y:0};
    var a=src.gamepad.axes||[];
    // WebXR controllers differ: some expose thumbsticks on axes 0/1, others on 2/3.
    var p0=Math.abs(a[0]||0)+Math.abs(a[1]||0), p2=Math.abs(a[2]||0)+Math.abs(a[3]||0);
    var use23=(a.length>=4 && p2>p0+0.04);
    return {x:(use23?(a[2]||0):(a[0]||0)),y:(use23?(a[3]||0):(a[1]||0))};
  }
  function pressed(src,index){return !!(src&&src.gamepad&&src.gamepad.buttons[index]&&src.gamepad.buttons[index].pressed);}
  function edge(key,now){var old=!!vrButtonsPrev[key];vrButtonsPrev[key]=now;return now&&!old;}
  var l=axes(left),r=axes(right),dead=0.22;
  moveForward=l.y < -dead; moveBackward=l.y > dead; moveLeft=l.x < -dead; moveRight=l.x > dead;
  // Right stick gives comfortable snap turning; head movement remains natural.
  var t=performance.now();
  if(t-vrLastSnapTurn>260){
    if(r.x < -0.72){camera.rotation.y+=Math.PI/6;vrLastSnapTurn=t;}
    else if(r.x > 0.72){camera.rotation.y-=Math.PI/6;vrLastSnapTurn=t;}
  }
  // Trigger: interact. A/X: jump or vault. B/Y toggles sprint.
  if(edge('vrInteract',pressed(right,0)||pressed(left,0)))handleInteraction();
  if(edge('vrVault',pressed(left,4)||pressed(right,4)) && isGrounded && !isVaulting)checkOrTriggerVault();
  if(edge('vrSprint',pressed(left,5)||pressed(right,5))){vrSprintToggle=!vrSprintToggle;isSprinting=vrSprintToggle; if(isSprinting)isCrouching=false;updateStanceUI();}
  isCrouching=pressed(left,1)||pressed(right,1);
  isCranking=pressed(left,0)||pressed(right,0);
  if(isCranking)alertMonsterToNoise(camera.position,20);
}
/* Menu and game lifecycle repairs */
function toggleGameFullscreen(){
  var target=document.getElementById('game-container')||document.documentElement;
  try{
    if(document.fullscreenElement){document.exitFullscreen();}
    else if(target.requestFullscreen){var p=target.requestFullscreen({navigationUI:'hide'});if(p&&p.catch)p.catch(function(){showTransientMsg('Use your browser menu to enter full screen.');});}
    else if(target.webkitRequestFullscreen){target.webkitRequestFullscreen();}
    else showTransientMsg('Full screen is not supported by this browser.');
  }catch(e){showTransientMsg('Use your browser menu to enter full screen.');}
}
function startGame(){
  ensureAudioRunning();
  var title = document.getElementById('title-screen');
  if (!scene) {
    try { initAudio(); initScene(); } catch(err) {
      console.error('Blackwood initialization error:',err);
      showTransientMsg('Could not load a game component. Refresh and try again; details are in the browser console.');
      return;
    }
  } else { try { initAudio(); } catch(e){} }
  stopMenuMusic();
  gameStarted = true;
  document.body.classList.add('game-active');
  title.style.display = 'none';
  document.getElementById('settings-screen').style.display = 'none';
  var pauseMenu=document.getElementById('pause-screen'); if(pauseMenu) pauseMenu.style.display='none';
  isPaused=false; settingsReturnToPause=false;
  document.getElementById('ui-overlay').style.display = 'flex';
  document.getElementById('crosshair').style.display = 'block';
  if(!(renderer && renderer.xr && renderer.xr.isPresenting)){
    try{var fsTarget=document.getElementById('game-container');if(fsTarget&&fsTarget.requestFullscreen&&!document.fullscreenElement){var fp=fsTarget.requestFullscreen({navigationUI:'hide'});if(fp&&fp.catch)fp.catch(function(){});}}catch(e){}
    if(!document.body.classList.contains('touch-device')){try { var p = document.body.requestPointerLock(); if(p && p.catch) p.catch(function(){}); } catch(e){}}
  }
}
function openSettings(){
  settingsReturnToPause=false;
  startMenuMusic();
  document.getElementById('settings-screen').style.display = 'flex';
  document.getElementById('title-screen').style.display = 'none';
  applySettings();
}
function closeSettings(){
  document.getElementById('settings-screen').style.display = 'none';
  if(settingsReturnToPause && gameStarted){
    settingsReturnToPause=false; isPaused=true;
    var pause=document.getElementById('pause-screen'); if(pause) pause.style.display='flex';
  } else if (!gameStarted) { document.getElementById('title-screen').style.display = 'flex'; startMenuMusic(); }
}
function applySettings(){
  var get=function(id){return document.getElementById(id)};
  settings.sens=+(get('s-sens').value||1);
  settings.vol=+(get('s-vol').value||1);
  settings.fov=+(get('s-fov').value||75);
  settings.bright=+(get('s-bright').value||1.25);
  settings.invertY=get('s-invert').checked;
  get('v-sens').textContent=settings.sens.toFixed(1);
  get('v-vol').textContent=Math.round(settings.vol*100)+'%';
  get('v-fov').textContent=settings.fov+'°';
  get('v-bright').textContent=settings.bright.toFixed(2);
  if(camera) camera.fov=settings.fov,camera.updateProjectionMatrix();
  if(renderer) renderer.toneMappingExposure=settings.bright;
  if(master) master.gain.value=settings.vol;
}
function setQuality(q){
  quality=q;
  if(renderer){
    // Chromebook preset prioritizes frame rate over visual detail.
    renderer.shadowMap.enabled=q>1;
    renderer.shadowMap.autoUpdate=q>1;
    var pixelCap = q<=-1 ? 0.7 : (q===0 ? 0.9 : (q===1 ? 1.0 : 1.5));
    renderer.setPixelRatio(Math.min(window.devicePixelRatio||1, pixelCap));
    renderer.setSize(window.innerWidth, window.innerHeight, false);
  }
  if(flashlight) flashlight.castShadow=q>1;
  if(alarmLight) alarmLight.castShadow=false;
  var qualitySelect=get('s-quality');
  if(qualitySelect && +qualitySelect.value!==q) qualitySelect.value=String(q);
}
function onWindowResize(){
  if(!camera||!renderer)return;
  camera.aspect=window.innerWidth/window.innerHeight;
  camera.updateProjectionMatrix(); renderer.setSize(window.innerWidth,window.innerHeight);
}
function initWhispers(){
  var el=document.getElementById('title-whisper');
  var words=['HE KNOWS IF YOU HAVE BEEN BAD','DO NOT LOOK BEHIND YOU','LISTEN... THE BELLS ARE CLOSER','DANIEL IS STILL BREATHING','HE SEES YOU WHEN YOU ARE SLEEPING'];
  var i=0;
  if (whispersTimer) clearInterval(whispersTimer);
  if(el) { el.textContent=words[0]; whispersTimer=setInterval(function(){i=(i+1)%words.length;if(el && !gameStarted)el.textContent=words[i];},4200); }
}
function togglePause(forceState){
  if(!gameStarted || isDead) return;
  isPaused=(typeof forceState==='boolean')?forceState:!isPaused;
  var pause=document.getElementById('pause-screen');
  if(pause) pause.style.display=isPaused?'flex':'none';
  if(isPaused){
    moveForward=moveBackward=moveLeft=moveRight=false; isSprinting=false; isCranking=false;
    try{if(document.pointerLockElement)document.exitPointerLock();}catch(e){}
  } else {
    if(!document.body.classList.contains('touch-device')){try{document.body.requestPointerLock()}catch(e){}}
  }
}
function openPauseSettings(){
  settingsReturnToPause=true;
  var pause=document.getElementById('pause-screen'); if(pause) pause.style.display='none';
  document.getElementById('settings-screen').style.display='flex';
  applySettings();
}
function returnToMainMenu(){
  isPaused=false; gameStarted=false; settingsReturnToPause=false;
  var pause=document.getElementById('pause-screen'); if(pause) pause.style.display='none';
  var settingsScreen=document.getElementById('settings-screen'); if(settingsScreen) settingsScreen.style.display='none';
  var title=document.getElementById('title-screen'); if(title) title.style.display='flex';
  var ui=document.getElementById('ui-overlay'); if(ui) ui.style.display='none';
  var cross=document.getElementById('crosshair'); if(cross) cross.style.display='none';
  var term=document.getElementById('terminal-ui'); if(term) term.style.display='none';
  document.body.classList.remove('game-active');
  try{if(document.pointerLockElement)document.exitPointerLock();}catch(e){}
  startMenuMusic();
}
function animate(){
  if(!renderer||!scene||!camera)return;
  updateVRControllerInput();
  var now=performance.now(),delta=Math.min((now-prevTime)/1000,0.05);prevTime=now;
  if(gameStarted&&!isDead&&!isPaused){
    updatePlayer(delta); updateDoors(); updateElevator(); updateFuses(now); updateWindowShards(delta);
    updateGhost(delta);
    if(typeof updateMonster==='function') updateMonster(delta);
    updateWallShadow(delta);
    xmasUpdate(delta,now);
    if(alarmLight) alarmLight.intensity=alarmActive?(1+Math.sin(now*.018)*.8):0;
  }
  renderer.render(scene,camera);
}
window.addEventListener('DOMContentLoaded',function(){
  var titleScreen=document.getElementById('title-screen');
  if(titleScreen) titleScreen.addEventListener('pointerdown',function(){ if(!gameStarted) { initAudio(); startMenuMusic(); var b=document.getElementById('menu-music-btn'); if(b){b.textContent='♫ HORROR MUSIC ON';b.setAttribute('aria-pressed','true');} } });
  setupMobileControls();
  checkVRSupport();
  document.getElementById('ui-overlay').style.display='none';
  document.getElementById('crosshair').style.display='none';
  applySettings();
});
/* ================== MAIN MENU: BLACK CHRISTMAS ================== */
(function(){
  var cv=document.getElementById('xmas-menu-canvas');if(!cv)return;
  var ctx=cv.getContext('2d'),W=0,H=0,title=document.getElementById('title-screen');
  var mouse={x:-1,y:-1,has:false};
  function resize(){W=cv.width=window.innerWidth;H=cv.height=window.innerHeight;}
  resize();window.addEventListener('resize',resize);
  window.addEventListener('mousemove',function(e){mouse.x=e.clientX;mouse.y=e.clientY;mouse.has=true;});
  window.addEventListener('touchmove',function(e){if(e.touches[0]){mouse.x=e.touches[0].clientX;mouse.y=e.touches[0].clientY;mouse.has=true;}},{passive:true});
  var snow=[];for(var i=0;i<170;i++)snow.push({x:Math.random(),y:Math.random(),z:.25+Math.random()*.9,p:Math.random()*6.28});
  var bulbs=[];for(var b=0;b<28;b++)bulbs.push({t:b/27,col:['#ff2a2a','#2aff5a','#ffc23a','#4a7aff'][b%4],ph:Math.random()*50,dead:Math.random()<.3,spd:3+Math.random()*6});
  var baubles=[];for(var q=0;q<7;q++)baubles.push({x:.05+Math.random()*.9,len:.1+Math.random()*.3,ph:Math.random()*9,col:['#9d0f1a','#c9a227','#1b3f9a','#0f6b2e'][q%4],r:.012+Math.random()*.02});
  var st={t:0,c:.06,lights:1,black:0,nextBlack:5,scare:0,glitch:0,nextGlitch:3,flash:0,lastT:performance.now(),stepPulse:0};
  function lerp(a,b,t){return a+(b-a)*t;}

  function drawWarden(x,base,h,t,c){
    var u=function(v){return v*h;};
    var sway=Math.sin(t*.9)*.006*h,breathe=Math.sin(t*1.8)*.004;
    ctx.save();ctx.translate(x+sway,base);
    var body='#050305',rim='rgba(200,20,30,.55)';
    ctx.lineJoin='round';ctx.lineCap='round';
    // legs
    ctx.fillStyle='#030203';
    [[-.045,-1],[.045,1]].forEach(function(l){var lx=u(l[0]);ctx.beginPath();ctx.moveTo(lx-u(.03),0);ctx.lineTo(lx-u(.022),-u(.2));ctx.lineTo(lx-u(.026),-u(.44));ctx.lineTo(lx+u(.032),-u(.44));ctx.lineTo(lx+u(.022),-u(.2));ctx.lineTo(lx+u(.04),0);ctx.closePath();ctx.fill();
      ctx.fillStyle='#14100f';ctx.fillRect(lx-u(.04),-u(.012),u(.085),u(.014));ctx.fillStyle='#d8d3c0';ctx.fillRect(lx-u(.035),-u(.05),u(.07),u(.014));ctx.fillStyle='#030203';});
    // coat: tattered Santa coat
    var cg=ctx.createLinearGradient(0,-u(.8),0,-u(.4));cg.addColorStop(0,'#3a0508');cg.addColorStop(1,'#0c0204');
    ctx.fillStyle=cg;ctx.beginPath();ctx.moveTo(-u(.075),-u(.76));ctx.quadraticCurveTo(-u(.11),-u(.6),-u(.13),-u(.42));
    for(var k=0;k<7;k++){ctx.lineTo(-u(.13)+u(.0371)*(k+.5),-u(.38)+((k%2)?u(.0):u(.06)));ctx.lineTo(-u(.13)+u(.0371)*(k+1),-u(.42));}
    ctx.lineTo(u(.13),-u(.42));ctx.quadraticCurveTo(u(.11),-u(.6),u(.075),-u(.76));ctx.closePath();ctx.fill();
    ctx.fillStyle='rgba(215,208,185,.55)';ctx.fillRect(-u(.014),-u(.76),u(.028),u(.36));                   // fur placket
    ctx.fillStyle='rgba(215,208,185,.45)';ctx.fillRect(-u(.13),-u(.44),u(.26),u(.02));                      // hem fur
    ctx.fillStyle='#0a0808';ctx.fillRect(-u(.1),-u(.52),u(.2),u(.016));ctx.fillStyle='#b8921e';ctx.fillRect(-u(.015),-u(.526),u(.03),u(.026));
    // sack behind shoulder
    ctx.fillStyle='#0b0907';ctx.beginPath();ctx.ellipse(u(.07),-u(.7),u(.075),u(.1),.3,0,6.28);ctx.fill();
    // arms: long, hanging, with claws
    [[-1,0],[1,1]].forEach(function(a){var s=a[0];var ax=s*u(.085),swing=Math.sin(t*1.1+a[1]*2)*u(.012);
      ctx.strokeStyle='#0a0506';ctx.lineWidth=u(.022);ctx.beginPath();ctx.moveTo(ax,-u(.75));ctx.lineTo(ax+s*u(.045)+swing,-u(.55));ctx.lineTo(ax+s*u(.05)+swing*1.4,-u(.34));ctx.stroke();
      ctx.lineWidth=u(.012);ctx.strokeStyle='#4a4238';ctx.beginPath();ctx.moveTo(ax+s*u(.05)+swing*1.4,-u(.34));ctx.lineTo(ax+s*u(.05)+swing*1.4,-u(.3));ctx.stroke();
      ctx.strokeStyle='#cfc8b0';ctx.lineWidth=u(.0045);
      for(var f=-1;f<=1;f++){ctx.beginPath();ctx.moveTo(ax+s*u(.05)+swing*1.4+f*u(.008),-u(.31));ctx.lineTo(ax+s*u(.05)+swing*1.6+f*u(.016)+s*u(.008),-u(.235)-Math.sin(t*3+f)*u(.006));ctx.stroke();}
    });
    // candy-cane crook in the right hand
    var cx=u(.135)+Math.sin(t*1.1+2)*u(.012)*1.4;
    ctx.lineWidth=u(.012);for(var cs=0;cs<14;cs++){ctx.strokeStyle=cs%2?'#7a0a12':'#9c968a';ctx.beginPath();ctx.moveTo(cx,-u(.1)-cs*u(.0525));ctx.lineTo(cx,-u(.1)-(cs+1)*u(.0525));ctx.stroke();}
    ctx.strokeStyle='#8a0a12';ctx.beginPath();ctx.arc(cx+u(.03),-u(.84),u(.03),Math.PI,Math.PI*2.2);ctx.stroke();
    // neck + head
    var hy=-u(.855+breathe),tilt=Math.sin(t*.5)*.05+(c>.5?Math.sin(t*9)*.03*(c-.4):0);
    ctx.save();ctx.translate(0,hy);ctx.rotate(tilt);
    ctx.fillStyle='#060405';ctx.fillRect(-u(.014),u(.03),u(.028),u(.05));
    // horns
    ctx.strokeStyle='#120d0d';ctx.lineWidth=u(.012);
    [-1,1].forEach(function(s){ctx.beginPath();ctx.moveTo(s*u(.03),-u(.02));ctx.quadraticCurveTo(s*u(.075),-u(.075),s*u(.1),-u(.045));ctx.stroke();ctx.strokeStyle='#8a8468';ctx.lineWidth=u(.005);ctx.beginPath();ctx.moveTo(s*u(.092),-u(.052));ctx.lineTo(s*u(.108),-u(.043));ctx.stroke();ctx.strokeStyle='#120d0d';ctx.lineWidth=u(.012);});
    // skull
    var sg=ctx.createRadialGradient(-u(.01),-u(.01),u(.004),0,0,u(.05));sg.addColorStop(0,'#59604f');sg.addColorStop(1,'#0c0d0a');
    ctx.fillStyle=sg;ctx.beginPath();ctx.ellipse(0,0,u(.03),u(.042),0,0,6.28);ctx.fill();
    // hat
    ctx.fillStyle='#4a070c';ctx.beginPath();ctx.moveTo(-u(.034),-u(.02));ctx.quadraticCurveTo(-u(.03),-u(.07),u(.01),-u(.085));ctx.quadraticCurveTo(u(.05),-u(.07),u(.06),-u(.03));ctx.lineTo(u(.05),-u(.025));ctx.quadraticCurveTo(u(.03),-u(.045),u(.0),-u(.05));ctx.lineTo(u(.034),-u(.02));ctx.closePath();ctx.fill();
    ctx.fillStyle='#bfb9a4';ctx.fillRect(-u(.036),-u(.026),u(.072),u(.012));
    ctx.fillStyle='#d6d1bc';ctx.beginPath();ctx.arc(u(.058),-u(.018)+Math.sin(t*2)*u(.003),u(.011),0,6.28);ctx.fill();
    // beard strands
    ctx.strokeStyle='rgba(205,200,180,.7)';ctx.lineWidth=u(.0032);
    for(var bs=0;bs<13;bs++){var bx=-u(.026)+bs*u(.0045);ctx.beginPath();ctx.moveTo(bx,u(.022));ctx.lineTo(bx+Math.sin(t*2+bs)*u(.004),u(.05)+(bs%3)*u(.012)+u(.02)+Math.sin(t*1.5+bs)*u(.003));ctx.stroke();}
    // mouth: stitched grin, opens as he gets near
    var open=c>.4?Math.abs(Math.sin(t*(6+c*14)))*u(.012)*(c-.3)*3:0;
    ctx.strokeStyle='#d0cab4';ctx.lineWidth=u(.0025);ctx.beginPath();ctx.moveTo(-u(.022),u(.018));ctx.lineTo(-u(.01),u(.022)+open);ctx.lineTo(u(.0),u(.018)+open);ctx.lineTo(u(.01),u(.022)+open);ctx.lineTo(u(.022),u(.018));ctx.stroke();
    ctx.restore();
    ctx.restore();
    return {ex:x+sway,ey:base+hy-u(.0),eyeDx:u(.0155),eyeR:u(.0065)};
  }

  function frame(){
    if(!title||title.style.display==='none'||document.hidden){setTimeout(function(){requestAnimationFrame(frame);},350);st.lastT=performance.now();return;}
    var now=performance.now(),dt=Math.min(.05,(now-st.lastT)/1000);st.lastT=now;st.t+=dt;var t=st.t;
    var VX=W*.64,VY=H*.47,dw=W*.075,dh=H*.19;       // vanishing doorway
    // ---------- timeline: lights die, he steps closer in the dark ----------
    st.nextBlack-=dt;
    if(st.black>0){st.black-=dt;if(st.black<=0){st.lights=1;}}
    else if(st.nextBlack<=0&&st.scare<=0){st.black=.35+Math.random()*.7;st.lights=0;st.nextBlack=5+Math.random()*4;st.c+=.1+Math.random()*.07;st.stepPulse=1;
      if(typeof menuMusic!=='undefined'&&menuMusic&&typeof playSound==='function'){try{playSound(52,'sine',.5,.35);}catch(e){}}
      if(st.c>.8&&st.scare<=0){st.scare=1.1;st.flash=1;
        if(typeof menuMusic!=='undefined'&&menuMusic&&typeof playChaseScream==='function'){try{playChaseScream();}catch(e){}}}}
    if(st.scare>0){st.scare-=dt;if(st.scare<=0){st.c=.06;st.black=1.2;st.lights=0;st.nextBlack=7;}}
    st.nextGlitch-=dt;if(st.nextGlitch<=0){st.glitch=.12+Math.random()*.2;st.nextGlitch=2.5+Math.random()*4;}
    if(st.glitch>0)st.glitch-=dt;st.stepPulse=Math.max(0,st.stepPulse-dt*2.5);st.flash=Math.max(0,st.flash-dt*3);

    ctx.setTransform(1,0,0,1,0,0);ctx.globalCompositeOperation='source-over';ctx.clearRect(0,0,W,H);
    ctx.fillStyle='#030305';ctx.fillRect(0,0,W,H);
    // ---------- corridor (one-point perspective) ----------
    var amb=st.lights?1:.25;
    function poly(pts,fill){ctx.fillStyle=fill;ctx.beginPath();ctx.moveTo(pts[0][0],pts[0][1]);for(var i=1;i<pts.length;i++)ctx.lineTo(pts[i][0],pts[i][1]);ctx.closePath();ctx.fill();}
    poly([[0,0],[W,0],[VX+dw,VY-dh],[VX-dw,VY-dh]],'#0b0c10');                     // ceiling
    poly([[0,H],[W,H],[VX+dw,VY+dh],[VX-dw,VY+dh]],'#0c1a12');                     // floor (green tile)
    var wl=ctx.createLinearGradient(0,0,VX,0);wl.addColorStop(0,'#1c0509');wl.addColorStop(1,'#0a0305');
    poly([[0,0],[VX-dw,VY-dh],[VX-dw,VY+dh],[0,H]],wl);                              // left wall
    var wr=ctx.createLinearGradient(W,0,VX,0);wr.addColorStop(0,'#1c0509');wr.addColorStop(1,'#0a0305');
    poly([[W,0],[VX+dw,VY-dh],[VX+dw,VY+dh],[W,H]],wr);                              // right wall
    ctx.strokeStyle='rgba(120,20,26,.22)';ctx.lineWidth=1;                          // wallpaper stripes
    for(var s=1;s<14;s++){var f=1-Math.pow(1-s/14,1.7);
      var lx=lerp(0,VX-dw,f),lt=lerp(0,VY-dh,f),lb=lerp(H,VY+dh,f);ctx.beginPath();ctx.moveTo(lx,lt);ctx.lineTo(lx,lb);ctx.stroke();
      var rx=lerp(W,VX+dw,f);ctx.beginPath();ctx.moveTo(rx,lt);ctx.lineTo(rx,lb);ctx.stroke();}
    ctx.strokeStyle='rgba(180,190,170,.1)';                                           // floor tile lines
    for(var fl=0;fl<14;fl++){var ff=1-Math.pow(1-fl/14,1.9);var fy=lerp(H,VY+dh,ff);ctx.beginPath();ctx.moveTo(lerp(0,VX-dw,ff),fy);ctx.lineTo(lerp(W,VX+dw,ff),fy);ctx.stroke();}
    for(var fx=-6;fx<=6;fx++){ctx.beginPath();ctx.moveTo(W/2+fx*W*.16,H);ctx.lineTo(VX+fx*dw*.34,VY+dh);ctx.stroke();}
    // far door with wreath and red light seeping under it
    ctx.fillStyle='#050203';ctx.fillRect(VX-dw,VY-dh,dw*2,dh*2);
    var dg=ctx.createRadialGradient(VX,VY+dh,2,VX,VY+dh,dw*3);dg.addColorStop(0,'rgba(255,20,20,'+(.42*amb+.12)+')');dg.addColorStop(1,'rgba(255,20,20,0)');ctx.fillStyle=dg;ctx.fillRect(VX-dw*3,VY-dh,dw*6,dh*2.6);
    ctx.strokeStyle='#0e3a1c';ctx.lineWidth=dw*.1;ctx.beginPath();ctx.arc(VX,VY-dh*.1,dw*.55,0,6.28);ctx.stroke();ctx.fillStyle='#a8101a';ctx.beginPath();ctx.arc(VX,VY+dw*.45,dw*.09,0,6.28);ctx.fill();
    // ---------- dying Christmas lights strung down both walls ----------
    ctx.globalCompositeOperation='lighter';
    [[0,0,VX-dw,VY-dh+dh*.12,-1],[W,0,VX+dw,VY-dh+dh*.12,1]].forEach(function(L){
      bulbs.forEach(function(bu,i){var tt=bu.t,x=lerp(L[0],L[2],tt),y=lerp(H*.13,L[3],tt)+Math.sin(tt*Math.PI*5)*H*.025*(1-tt)+H*.02;
        var on=bu.dead?(Math.sin(t*bu.spd*2+bu.ph)>.93?1:.05):(Math.sin(t*bu.spd+bu.ph)>-.3?1:.1);on*=(st.lights?1:(bu.dead?0:.35));
        var r=lerp(H*.017,H*.004,tt)*(.6+on*.6);var g=ctx.createRadialGradient(x,y,0,x,y,r*7);g.addColorStop(0,bu.col);g.addColorStop(.2,bu.col);g.addColorStop(1,'rgba(0,0,0,0)');ctx.globalAlpha=.07+on*.4;ctx.fillStyle=g;ctx.fillRect(x-r*7,y-r*7,r*14,r*14);ctx.globalAlpha=on;ctx.fillStyle='#fff';ctx.beginPath();ctx.arc(x,y,r*.45,0,6.28);ctx.fill();});});
    ctx.globalAlpha=1;ctx.globalCompositeOperation='source-over';
    // hanging baubles swaying near the camera
    baubles.forEach(function(bb){var x=bb.x*W+Math.sin(t*.8+bb.ph)*W*.006,y=H*bb.len*1.1;ctx.strokeStyle='rgba(0,0,0,.8)';ctx.lineWidth=1;ctx.beginPath();ctx.moveTo(bb.x*W,0);ctx.lineTo(x,y);ctx.stroke();
      var r=bb.r*H*2.2;var gg=ctx.createRadialGradient(x-r*.3,y-r*.3,r*.1,x,y,r);gg.addColorStop(0,'rgba(255,255,255,.55)');gg.addColorStop(.35,bb.col);gg.addColorStop(1,'#050202');ctx.fillStyle=gg;ctx.beginPath();ctx.arc(x,y+r,r,0,6.28);ctx.fill();});
    // snow
    ctx.fillStyle='rgba(215,225,245,.8)';
    snow.forEach(function(p){p.y+=dt*.045*p.z;p.x+=Math.sin(t*.6+p.p)*dt*.012;if(p.y>1){p.y=-.02;p.x=Math.random();}var r=p.z*2.1;ctx.globalAlpha=.25+p.z*.5;ctx.beginPath();ctx.arc(p.x*W,p.y*H,r,0,6.28);ctx.fill();});ctx.globalAlpha=1;
    // ---------- the Warden walks down the hall ----------
    var c=st.scare>0?1:st.c;
    var wH=lerp(dh*1.45,H*1.12,Math.pow(c,1.6)),wBase=lerp(VY+dh,H*1.0+H*.08,Math.pow(c,1.6)),wX=lerp(VX,W*.57,Math.pow(c,1.6));
    var vis=(st.lights?1:.55);ctx.globalAlpha=Math.min(1,.4+vis*.6);
    var hd=drawWarden(wX,wBase,wH,t,c);ctx.globalAlpha=1;
    // ---------- darkness with a hand-held flashlight cone ----------
    var mx=mouse.has?mouse.x:W*(.45+.18*Math.sin(t*.37)),my=mouse.has?mouse.y:H*(.5+.12*Math.sin(t*.53+1));
    var R=Math.min(W,H)*(.36+(Math.sin(t*23)*Math.sin(t*7.3)>.8?-.06:0)+(st.lights?0:-.12));
    var dark=ctx.createRadialGradient(mx,my,R*.05,mx,my,R*1.25);dark.addColorStop(0,'rgba(0,0,0,0)');dark.addColorStop(.45,'rgba(0,0,0,.4)');dark.addColorStop(1,'rgba(0,0,2,'+(st.lights?.88:.97)+')');
    ctx.fillStyle=dark;ctx.fillRect(0,0,W,H);
    // flashlight warm spill
    var spill=ctx.createRadialGradient(mx,my,0,mx,my,R);spill.addColorStop(0,'rgba(255,235,200,.1)');spill.addColorStop(1,'rgba(255,235,200,0)');ctx.globalCompositeOperation='lighter';ctx.fillStyle=spill;ctx.fillRect(0,0,W,H);ctx.globalCompositeOperation='source-over';
    // ---------- glowing eyes always burn through the dark (red + green) ----------
    var blink=(Math.sin(t*3.1)>.97||Math.sin(t*1.3+2)>.992)?.1:1;
    ctx.globalCompositeOperation='lighter';
    [[-1,'#ff1a10'],[1,'#20ff48']].forEach(function(e){
      var ex=hd.ex+e[0]*hd.eyeDx,ey=hd.ey+wH*.0,r=hd.eyeR*(1+c*.8)*blink;var g=ctx.createRadialGradient(ex,ey,0,ex,ey,r*10);g.addColorStop(0,e[1]);g.addColorStop(.12,e[1]);g.addColorStop(.35,'rgba(255,0,0,.18)');g.addColorStop(1,'rgba(0,0,0,0)');
      ctx.globalAlpha=.8*blink+.1;ctx.fillStyle=g;ctx.fillRect(ex-r*10,ey-r*10,r*20,r*20);ctx.globalAlpha=blink;ctx.fillStyle='#fff';ctx.beginPath();ctx.ellipse(ex,ey,r*.8,r*.45,e[0]*.25,0,6.28);ctx.fill();});
    ctx.globalAlpha=1;
    // grin glow + teeth when he is close
    if(c>.35){var mg=Math.min(1,(c-.35)*2);ctx.fillStyle='rgba(235,230,210,'+(.5*mg)+')';var my2=hd.ey+wH*.025;for(var tq=-5;tq<=5;tq++){ctx.beginPath();ctx.moveTo(hd.ex+tq*wH*.0042-wH*.002,my2);ctx.lineTo(hd.ex+tq*wH*.0042+wH*.002,my2);ctx.lineTo(hd.ex+tq*wH*.0042,my2+wH*.012*(1+(tq%2?.5:0)));ctx.fill();}}
    ctx.globalCompositeOperation='source-over';
    // blackout step shake + red pulse
    if(st.stepPulse>0){ctx.fillStyle='rgba(160,0,8,'+(st.stepPulse*.18)+')';ctx.fillRect(0,0,W,H);}
    // ---------- the scare: lunge, strobing flash, shuddering ----------
    if(st.scare>0){var p=1-st.scare/1.1;var sh=Math.sin(t*90)*W*.008*(1-p);ctx.save();ctx.translate(sh,Math.cos(t*77)*H*.006);
      if(Math.floor(t*30)%3===0){ctx.fillStyle='rgba(255,255,255,'+(.5*(1-p))+')';ctx.fillRect(-20,-20,W+40,H+40);}else{ctx.fillStyle='rgba(120,0,6,'+(.35*(1-p))+')';ctx.fillRect(-20,-20,W+40,H+40);}
      ctx.restore();}
    if(st.flash>0){ctx.fillStyle='rgba(255,255,255,'+st.flash*.75+')';ctx.fillRect(0,0,W,H);}
    // ---------- glitch slices ----------
    if(st.glitch>0||st.scare>0){for(var gs=0;gs<7;gs++){var sy=Math.random()*H,sh2=6+Math.random()*50,dx=(Math.random()-.5)*W*.07;try{ctx.drawImage(cv,0,sy,W,sh2,dx,sy,W,sh2);}catch(e){}}
      ctx.globalCompositeOperation='lighter';ctx.fillStyle='rgba(255,0,0,.06)';ctx.fillRect(4,0,W,H);ctx.fillStyle='rgba(0,255,90,.05)';ctx.fillRect(-4,0,W,H);ctx.globalCompositeOperation='source-over';}
    requestAnimationFrame(frame);
  }
  requestAnimationFrame(frame);
})();

/* ---- Detuned music-box carol that drifts out of the menu drones ---- */
function xmasMusicBox(bus){
  var mel=[392,440,392,330, 392,440,392,330, 587,587,494, 523,523,392, 440,440,523,494,440, 392,440,392,330];
  var gaps={3:1,7:1,10:1,13:1,18:1};var i=0,warp=0,rest=0;
  return setInterval(function(){
    if(!audioCtx||!menuMusic)return;
    if(rest>0){rest--;if(rest===0){i=0;warp=Math.min(warp+.012,.07);}return;}
    var f=mel[i]*(1-warp*(i/mel.length))*(Math.random()<.07+warp?1.0595*1.0595:1);
    try{var t=audioCtx.currentTime;[1,2.01,3.02].forEach(function(h,k){var o=audioCtx.createOscillator(),g=audioCtx.createGain();o.type='sine';o.frequency.value=f*h;o.detune.value=(Math.random()-.5)*(30+warp*900);
      g.gain.setValueAtTime(0.0001,t);g.gain.exponentialRampToValueAtTime(.075/(k+1),t+.012);g.gain.exponentialRampToValueAtTime(.0001,t+(1.8-k*.5));o.connect(g);g.connect(bus);o.start(t);o.stop(t+2);});}catch(e){}
    i++;if(i>=mel.length){rest=7+Math.floor(Math.random()*6);}
  },gaps?1050:1050);
}


/* ---- Intro: studio logo then content warning ---- */
(function(){
  var seq=document.getElementById('intro-seq');if(!seq)return;
  var a=document.getElementById('intro-1'),b=document.getElementById('intro-2'),done=false,canSkip=false,timers=[];
  function at(ms,f){timers.push(setTimeout(f,ms));}
  function finish(){if(done)return;done=true;timers.forEach(clearTimeout);b.classList.remove('on');seq.classList.add('out');setTimeout(function(){seq.style.display='none';},1100);}
  at(500,function(){a.classList.add('on');});
  at(3700,function(){a.classList.remove('on');});
  at(5000,function(){b.classList.add('on');canSkip=true;});
  at(10500,finish);
  function skip(){if(canSkip)finish();}
  seq.addEventListener('pointerdown',skip);window.addEventListener('keydown',skip);
})();
</script>
</body>
</html>

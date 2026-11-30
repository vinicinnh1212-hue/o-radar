<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>O RADAR - Histórico</title>
<style>
*{box-sizing:border-box;margin:0;padding:0;font-family:Arial,sans-serif}
body{background:#0a0014;color:#fff;padding:10px}
.top{background:#16002e;border:1px solid #2d005a;border-radius:16px;padding:12px 14px;display:flex;justify-content:space-between;align-items:center}
.top b{font-size:22px;color:#ff2d55;font-style:italic}
.top b span{color:#fff;font-size:13px;display:block;font-style:normal;font-weight:400}
.live{display:flex;align-items:center;gap:6px;background:#12002a;border:1px solid #333;padding:6px 10px;border-radius:20px;font-size:12px;font-weight:900}
.dot{width:9px;height:9px;background:#00ff88;border-radius:50%;animation:piscar 1s infinite}
@keyframes piscar{50%{opacity:.3}}
.hora{font-size:18px;font-weight:900;text-align:right}
.hora small{display:block;font-size:11px;color:#aaa;font-weight:400}

.painel{background:radial-gradient(circle at 50% 0%, #2a0066, #0f0026);border:1px solid #3a00aa;border-radius:20px;margin-top:10px;padding:16px 12px 10px;text-align:center;overflow:hidden;position:relative}
.aviao{font-size:32px;position:absolute;left:-40px;top:18px;animation:voar 4s linear infinite}
@keyframes voar{to{left:110%}}
#velaGrande{font-size:68px;font-weight:900;line-height:1;text-shadow:0 0 25px currentColor}
.rosa{color:#ff2d55}.roxo{color:#c86bff}.verde{color:#00ff88}
#horaGrande{margin-top:8px;color:#ddd;font-size:14px}
#status{font-size:11px;color:#888;margin-top:4px}

.historico{margin-top:10px;background:#16002e;border:1px solid #2d005a;border-radius:16px;padding:12px}
.historico-top{display:flex;justify-content:space-between;font-size:14px;font-weight:700;margin-bottom:10px}
.chips{display:flex;gap:8px;overflow-x:auto;padding-bottom:4px;scrollbar-width:none}
.chip{min-width:78px;text-align:center;padding:8px 6px;border-radius:20px;font-weight:900;font-size:15px}
.chip small{display:block;font-size:10px;font-weight:400;opacity:.8}
.green{background:#0a2e1a;color:#00ff88;border:1px solid #00ff88}
.purple{background:#2a0066;color:#c86bff;border:1px solid #b04dff}
.pink{background:#3a001a;color:#ff2d55;border:1px solid #ff2d55}
.lista{margin-top:10px}
.row{display:flex;justify-content:space-between;align-items:center;padding:9px 6px;border-bottom:1px solid #222}
.row:last-child{border:none}
.pill{padding:5px 12px;border-radius:20px;font-weight:900;min-width:72px;text-align:center;font-size:14px}
</style>
</head>
<body>

<div class="top">
<div><b>✈ Aviator <span>O RADAR • Histórico das Rodadas</span></b></div>
<div><div class="live"><div class="dot"></div> AO VIVO</div><div class="hora"><span id="relogio">--:--:--</span><small id="dataHoje">--/--/----</small></div></div>
</div>

<div class="painel">
<div class="aviao">✈️</div>
<div style="font-size:11px;letter-spacing:2px;color:#bbb">VELA ATUAL</div>
<div id="velaGrande" class="rosa">39.95x</div>
<div id="horaGrande">🕐 20:57:42</div>
<div id="status">Só mostrando o histórico</div>
</div>

<div class="historico">
<div class="historico-top"><span>🕐 Histórico das Velas</span><span id="cont">7 velas</span></div>
<div class="chips" id="chips"></div>
<div class="lista" id="lista"></div>
</div>

<script>
let dados=[
  {v:39.95,hora:"20:57:42"},
  {v:1.38,hora:"20:57:10"},
  {v:3.14,hora:"20:56:45"},
  {v:2.01,hora:"20:56:12"},
  {v:8.45,hora:"20:55:50"},
  {v:1.12,hora:"20:55:20"},
  {v:15.20,hora:"20:54:55"},
];
let idx=0;
function cor(v){if(v>=8)return 'pink';if(v>=3)return 'purple';return 'green'}
function corG(v){if(v>=8)return 'rosa';if(v>=3)return 'roxo';return 'verde'}
function render(){
  document.getElementById('cont').textContent=dados.length+' velas';
  document.getElementById('chips').innerHTML=dados.map(d=>`<div class="chip ${cor(d.v)}">${d.v.toFixed(2)}x<small>${d.hora}</small></div>`).join('');
  document.getElementById('lista').innerHTML=dados.map(d=>`<div class="row"><span>🕐 ${d.hora}</span><span class="pill ${cor(d.v)}">${d.v.toFixed(2)}x</span></div>`).join('');
}
setInterval(()=>{
  idx++;if(idx>=dados.length)idx=0;
  let d=dados[idx];
  let el=document.getElementById('velaGrande');
  el.textContent=d.v.toFixed(2)+'x';el.className=corG(d.v);
  document.getElementById('horaGrande').textContent='🕐 '+d.hora;
},2000);
setInterval(()=>{
  let a=new Date();
  document.getElementById('relogio').textContent=a.toLocaleTimeString('pt-BR',{timeZone:'America/Sao_Paulo'});
  document.getElementById('dataHoje').textContent=a.toLocaleDateString('pt-BR',{timeZone:'America/Sao_Paulo'});
},1000);
render();
</script>
</body>
</html>

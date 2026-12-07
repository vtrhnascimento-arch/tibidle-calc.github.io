<!doctype html>
<html lang="pt-BR">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Calculadora de Hunt</title>
<style>
  :root { color-scheme: light dark; }
  * { box-sizing: border-box; }
  body {
    margin: 0;
    font-family: system-ui, -apple-system, "Segoe UI", Roboto, sans-serif;
    background: #f4f6fa;
    color: #1d1d1f;
    display: flex;
    justify-content: center;
    padding: 24px 16px;
  }
  .wrap { width: 100%; max-width: 440px; }
  h1 { font-size: 22px; font-weight: 600; margin: 0 0 16px; }
  .card { background: #fff; border-radius: 12px; padding: 18px; box-shadow: 0 1px 3px rgba(0,0,0,.06); }
  .f { display: flex; flex-direction: column; gap: 4px; margin-bottom: 12px; }
  .row { display: flex; gap: 10px; }
  .row .f { flex: 1; }
  label { font-size: 13px; color: #666; }
  input[type=number] {
    padding: 9px 10px; border: 1px solid #ccd2dc; border-radius: 8px;
    font-size: 16px; width: 100%; background: #fff; color: #1d1d1f;
  }
  .check { display: flex; align-items: center; gap: 8px; margin: 4px 0 14px; }
  .check input { width: 18px; height: 18px; }
  button {
    width: 100%; padding: 11px; border: none; border-radius: 8px;
    background: #3b6fd6; color: #fff; font-size: 16px; cursor: pointer;
  }
  button:hover { background: #2f5cb8; }
  button:disabled { background: #9aa3b2; cursor: default; }
  .out { margin-top: 16px; }
  .res { background: #eef3fc; border-radius: 10px; padding: 14px; }
  .big { font-size: 22px; font-weight: 600; margin: 4px 0; }
  .muted { font-size: 13px; color: #5c6470; }
  .err { color: #b42318; font-size: 14px; }
  .sec { margin-top: 10px; }
  .msg { font-size: 13px; color: #5c6470; margin-top: 6px; }
  @media (prefers-color-scheme: dark) {
    body { background: #14161b; color: #e8eaee; }
    .card { background: #1d2028; box-shadow: none; }
    label, .muted, .msg { color: #9aa3b2; }
    input[type=number] { background: #14161b; color: #e8eaee; border-color: #3a4150; }
    .res { background: #242a36; }
    .err { color: #ff8a80; }
  }
</style>
</head>
<body>
<div class="wrap">
  <h1>Calculadora de Hunt</h1>
  <div class="card">
    <div class="f">
      <label for="tot">Quantidade de monstros a matar</label>
      <input type="number" id="tot" value="50000" min="1">
    </div>
    <div class="row">
      <div class="f">
        <label for="lote">Monstros por lote</label>
        <input type="number" id="lote" value="8" min="1">
      </div>
      <div class="f">
        <label for="seg">Segundos por lote</label>
        <input type="number" id="seg" value="19" min="0.1" step="0.1">
      </div>
    </div>
    <div class="row">
      <div class="f">
        <label for="b1">Bônus 1 (%)</label>
        <input type="number" id="b1" value="50" min="0">
      </div>
      <div class="f">
        <label for="b2">Bônus 2 (%)</label>
        <input type="number" id="b2" value="130" min="0">
      </div>
    </div>
    <label class="check">
      <input type="checkbox" id="mult">
      Multiplicar os bônus (desmarcado = somar)
    </label>
    <button id="calc">Calcular</button>
    <div class="out" id="out"></div>
  </div>
</div>
<script>
  const $ = id => document.getElementById(id);
  let timer = null, endAt = null;

  function fmtDur(s) {
    s = Math.max(0, Math.round(s));
    const h = Math.floor(s / 3600), m = Math.floor(s % 3600 / 60), x = s % 60;
    return `${h} h ${String(m).padStart(2, "0")} min ${String(x).padStart(2, "0")} s`;
  }
  function fmtDate(d) {
    return d.toLocaleString("pt-BR", { day: "2-digit", month: "2-digit", hour: "2-digit", minute: "2-digit" });
  }

  function calc() {
    const tot = +$("tot").value, lote = +$("lote").value, seg = +$("seg").value;
    const b1 = +$("b1").value, b2 = +$("b2").value;
    if (!(tot > 0 && lote > 0 && seg > 0)) {
      $("out").innerHTML = '<p class="err">Preencha valores válidos.</p>';
      return;
    }
    const mult = $("mult").checked ? (1 + b1 / 100) * (1 + b2 / 100) : 1 + (b1 + b2) / 100;
    const dur = tot * seg / lote / mult;
    endAt = new Date(Date.now() + dur * 1000);

    $("out").innerHTML = `
      <div class="res">
        <div class="muted">Multiplicador: ×${mult.toFixed(2)}</div>
        <div class="big">${fmtDur(dur)}</div>
        <div class="muted">Termina às <b id="end">${fmtDate(endAt)}</b></div>
        <div class="muted" id="left"></div>
        <div class="sec"><button id="notif">Avisar quando terminar</button></div>
        <div class="msg" id="nmsg"></div>
      </div>`;
    $("notif").onclick = setNotif;
    tick();
    if (timer) clearInterval(timer);
    timer = setInterval(tick, 1000);
  }

  function tick() {
    const el = $("left");
    if (!el || !endAt) return;
    const left = (endAt - Date.now()) / 1000;
    el.textContent = left > 0 ? `Faltam ${fmtDur(left)}` : "Hunt concluída!";
  }

  async function setNotif() {
    const msg = $("nmsg");
    if (!("Notification" in window)) {
      msg.textContent = "Notificações não são suportadas neste navegador.";
      return;
    }
    let p = Notification.permission;
    if (p !== "granted") p = await Notification.requestPermission();
    if (p !== "granted") {
      msg.textContent = "Permissão negada para notificações.";
      return;
    }
    const ms = endAt - Date.now();
    setTimeout(() => new Notification("Hunt concluída!", { body: "Sua hunt terminou." }), Math.max(0, ms));
    $("notif").disabled = true;
    msg.textContent = "Aviso agendado. Ele só dispara se esta página continuar aberta.";
  }

  $("calc").onclick = calc;
</script>
</body>
</html> 

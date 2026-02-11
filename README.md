[index.html](https://github.com/user-attachments/files/25236936/index.html)
<!doctype html>
<html lang="pt-BR">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Pesquisa diária — Satisfação & Humor</title>
  <style>
    :root { --bg:#0b0f14; --card:#121826; --muted:#9aa4b2; --txt:#e6edf3; --line:#243044; }
    *{ box-sizing:border-box; }
    body{ margin:0; font-family:system-ui,-apple-system,Segoe UI,Roboto,Arial; background:#0a0d12; color:var(--txt); }
    a{ color:#7dd3fc; text-decoration:none; }
    .wrap{ max-width:980px; margin:24px auto; padding:0 16px; }
    .top{ display:flex; gap:12px; align-items:flex-end; justify-content:space-between; flex-wrap:wrap; }
    h1{ font-size:20px; margin:0; }
    .sub{ color:var(--muted); font-size:13px; margin-top:6px; }
    .card{ background:var(--card); border:1px solid var(--line); border-radius:14px; padding:16px; margin-top:14px; }
    .row{ display:flex; gap:12px; flex-wrap:wrap; align-items:center; }
    .col{ display:flex; flex-direction:column; gap:6px; }
    label{ color:var(--muted); font-size:12px; }
    select, input[type="text"]{
      background:#0e1420; color:var(--txt); border:1px solid var(--line);
      padding:10px 12px; border-radius:10px; min-width:220px;
    }
    button{
      background:#1f2937; color:var(--txt); border:1px solid var(--line);
      padding:10px 12px; border-radius:10px; cursor:pointer;
    }
    button:hover{ border-color:#3b4a66; }
    button[disabled]{ opacity:.5; cursor:not-allowed; }
    .btns{ display:flex; gap:10px; flex-wrap:wrap; }
    .btn-active{ outline:2px solid #60a5fa; border-color:#60a5fa; }
    .hr{ height:1px; background:var(--line); margin:14px 0; }
    .qtext{ font-size:18px; margin:10px 0 0; }
    .pill{ display:inline-flex; align-items:center; gap:8px; padding:6px 10px; border-radius:999px; border:1px solid var(--line); background:#0e1420; color:var(--muted); font-size:12px; }
    .small{ font-size:12px; color:var(--muted); }
    textarea{
      width:100%; background:#0e1420; color:var(--txt); border:1px solid var(--line);
      padding:10px 12px; border-radius:10px; resize:vertical; min-height:90px;
    }
    .footer{ margin-top:14px; color:var(--muted); font-size:12px; }
    .k{ font-family:ui-monospace,SFMono-Regular,Menlo,Consolas,monospace; font-size:12px; color:#cbd5e1; }
    .ok{ color:#86efac; }
    .err{ color:#fecaca; }
  </style>
</head>
<body>
  <div class="wrap">
    <div class="top">
      <div>
        <h1>Pesquisa diária — Satisfação & Humor</h1>
        <div class="sub">1 pergunta por dia + humor. Anônima (salva apenas neste navegador). <a href="#privacidade">Privacidade</a> · <a href="#exportar">Exportar CSV</a></div>
      </div>
      <div class="pill" id="todayPill">Data: --/--/----</div>
    </div>

    <div class="card" id="cardSurvey">
      <div class="row">
        <div class="col">
          <label>Unidade</label>
          <select id="unitSelect">
            <option value="mmb">MMB</option>
            <option value="tecnoend-rj">Tecnoend – RJ</option>
            <option value="tecnoend-es">Tecnoend – ES</option>
          </select>
        </div>
        <div class="pill" id="statusPill">Status: <span class="k" id="statusText">carregando…</span></div>
      </div>

      <div class="hr"></div>

      <div>
        <div class="pill">Pergunta do dia: <span class="k" id="qType">--</span></div>
        <p class="qtext" id="qText">Carregando…</p>

        <div style="margin-top:12px" id="answerArea"></div>

        <div class="hr"></div>

        <h3 style="margin:0 0 8px 0; font-size:16px;">Como você está se sentindo hoje?</h3>
        <div class="btns" id="moodBtns">
          <button type="button" data-mood="4">😀 Bom</button>
          <button type="button" data-mood="3">😐 Neutro</button>
          <button type="button" data-mood="2">🙁 Ruim</button>
          <button type="button" data-mood="1">💣 Bomba</button>
        </div>

        <div style="margin-top:14px">
          <label>Comentário (opcional, até 240 caracteres)</label>
          <textarea id="comment" maxlength="240" placeholder="Se quiser, descreva rapidamente o motivo."></textarea>
          <div class="small">Dica: evite citar nomes de pessoas (para manter o anonimato).</div>
        </div>

        <div class="row" style="margin-top:14px">
          <button id="sendBtn" disabled>Enviar</button>
          <span id="msg" class="small"></span>
        </div>
      </div>
    </div>

    <div class="card" id="cardPriv" style="display:none">
      <h3 style="margin-top:0">Privacidade</h3>
      <ul class="small">
        <li>Não coletamos nome, e-mail, matrícula, IP, GPS, ou qualquer identificador pessoal.</li>
        <li>As respostas ficam salvas apenas no <b>seu navegador</b> (localStorage).</li>
        <li>Para evitar duplicidade, o app bloqueia <b>1 resposta por dia por unidade</b> neste navegador.</li>
        <li>Se você limpar dados do navegador, o bloqueio e o histórico podem ser perdidos.</li>
      </ul>
      <div class="small">Se você precisa de consolidação centralizada (dashboard da empresa), dá para integrar com Lista do SharePoint/Excel/Power Automate depois.</div>
    </div>

    <div class="card" id="cardExport" style="display:none">
      <h3 style="margin-top:0">Exportar CSV (neste navegador)</h3>
      <div class="row">
        <button id="exportBtn">Baixar CSV</button>
        <button id="clearBtn">Apagar dados locais</button>
        <span class="small" id="expMsg"></span>
      </div>
      <p class="small">O CSV exporta tudo o que estiver salvo neste dispositivo/navegador.</p>
    </div>

    <div class="footer small">
      Links rápidos (unidade): <span class="k">?unit=mmb</span> · <span class="k">?unit=tecnoend-rj</span> · <span class="k">?unit=tecnoend-es</span><br/>
      Versão: <span class="k">standalone-sharepoint-v1</span>
    </div>
  </div>

<script>
(function(){
  const $ = (id)=>document.getElementById(id);
  const pad = (n)=>String(n).padStart(2,'0');
  const d = new Date();
  const ymd = `${d.getFullYear()}-${pad(d.getMonth()+1)}-${pad(d.getDate())}`;
  $('todayPill').textContent = `Data: ${pad(d.getDate())}/${pad(d.getMonth()+1)}/${d.getFullYear()}`;

  const params = new URLSearchParams(location.search);
  const unitParam = params.get('unit');
  if(unitParam){
    const opt = Array.from($('unitSelect').options).find(o=>o.value===unitParam);
    if(opt) $('unitSelect').value = unitParam;
  }

  const QUESTIONS = [
    {id:"q01", type:"LIKERT_1_5", text:"Hoje eu consegui realizar um trabalho que considero importante."},
    {id:"q02", type:"LIKERT_1_5", text:"Senti apoio da minha equipe quando precisei."},
    {id:"q03", type:"LIKERT_1_5", text:"Minha carga de trabalho hoje foi sustentável."},
    {id:"q04", type:"LIKERT_1_5", text:"Hoje tive clareza do que era prioridade."},
    {id:"q05", type:"LIKERT_1_5", text:"Senti que meu esforço foi reconhecido hoje."},
    {id:"q06", type:"LIKERT_1_5", text:"Senti que fui tratado com respeito."},
    {id:"q07", type:"LIKERT_1_5", text:"As condições de trabalho hoje foram adequadas."},
    {id:"q08", type:"LIKERT_1_5", text:"Consigo aprender e evoluir aqui."},
    {id:"q09", type:"LIKERT_1_5", text:"Vejo oportunidades reais de desenvolvimento."},
    {id:"q10", type:"LIKERT_1_5", text:"Senti que a comunicação hoje foi objetiva e suficiente."},
    {id:"q11", type:"LIKERT_1_5", text:"Hoje eu me senti seguro para executar minhas atividades."},
    {id:"q12", type:"LIKERT_1_5", text:"Senti que tive autonomia adequada para executar o trabalho."},
    {id:"q13", type:"LIKERT_1_5", text:"Senti que meu trabalho impacta positivamente o resultado."},
    {id:"q14", type:"LIKERT_1_5", text:"Hoje consegui manter equilíbrio entre trabalho e vida pessoal."},
    {id:"q15", type:"LIKERT_1_5", text:"A forma como o trabalho foi organizado hoje facilitou minha execução."},
    {id:"q16", type:"YES_NO", text:"Hoje eu recomendaria a empresa como um bom lugar para trabalhar?"},
    {id:"q17", type:"YES_NO", text:"Hoje eu recebi feedback útil?"},
    {id:"q18", type:"YES_NO", text:"Hoje eu tive recursos/ferramentas suficientes?"},
    {id:"q19", type:"YES_NO", text:"Hoje eu senti que meu tempo foi bem aproveitado?"},
    {id:"q20", type:"YES_NO", text:"Hoje eu senti que houve cooperação entre áreas/equipe?"},
    {id:"q21", type:"LIKERT_1_5", text:"Hoje eu senti que as decisões foram justas."},
    {id:"q22", type:"LIKERT_1_5", text:"Sinto que há equidade no reconhecimento do desempenho."},
    {id:"q23", type:"LIKERT_1_5", text:"Sinto que minhas sugestões são levadas em conta."},
    {id:"q24", type:"LIKERT_1_5", text:"Hoje tive interrupções que atrapalharam meu trabalho."},
    {id:"q25", type:"YES_NO", text:"Hoje houve retrabalho evitável?"},
    {id:"q26", type:"LIKERT_1_5", text:"Hoje eu senti orgulho do que entreguei."},
    {id:"q27", type:"LIKERT_1_5", text:"Hoje eu senti que a liderança deu suporte quando necessário."},
    {id:"q28", type:"LIKERT_1_5", text:"Hoje eu me senti motivado a fazer um esforço adicional."},
    {id:"q29", type:"LIKERT_1_5", text:"Hoje eu senti que a empresa se preocupa com bem-estar."},
    {id:"q30", type:"YES_NO", text:"Hoje eu senti estresse em nível alto?"}
  ];

  function hashStr(str){
    let h = 2166136261;
    for(let i=0;i<str.length;i++){
      h ^= str.charCodeAt(i);
      h = Math.imul(h, 16777619);
    }
    return (h>>>0);
  }
  function pickQuestion(dateYmd){
    const idx = hashStr(dateYmd) % QUESTIONS.length;
    return QUESTIONS[idx];
  }

  const state = { unit: $('unitSelect').value, q: pickQuestion(ymd), answer:null, mood:null };

  function storageKey(unit){ return `satisfacao_v1:${unit}`; }
  function loadAll(unit){
    try{ return JSON.parse(localStorage.getItem(storageKey(unit)) || "[]"); } catch{ return []; }
  }
  function saveAll(unit, arr){ localStorage.setItem(storageKey(unit), JSON.stringify(arr)); }
  function alreadySubmitted(unit){ return loadAll(unit).some(r=>r.date===ymd); }

  function canSend(){
    const aOk = (state.q.type==="YES_NO") ? (state.answer===true || state.answer===false) : ([1,2,3,4,5].includes(state.answer));
    const mOk = [1,2,3,4].includes(state.mood);
    return aOk && mOk;
  }

  function setStatus(){
    const done = alreadySubmitted(state.unit);
    $('statusText').textContent = done ? "respondido hoje (bloqueado)" : "aberto";
    $('statusPill').className = "pill" + (done ? " err" : " ok");
    $('sendBtn').disabled = done || !canSend();
    if(done){ $('msg').textContent = "Você já respondeu hoje nesta unidade. Volte amanhã."; $('msg').className="small err"; }
  }

  function markActive(container, activeBtn){
    Array.from(container.querySelectorAll('button')).forEach(b=>b.classList.remove('btn-active'));
    activeBtn.classList.add('btn-active');
  }

  function renderQuestion(){
    state.q = pickQuestion(ymd);
    $('qText').textContent = state.q.text;
    $('qType').textContent = state.q.type==="YES_NO" ? "SIM/NÃO" : "LIKERT 1–5";
    state.answer = null;

    const area = $('answerArea');
    area.innerHTML = "";
    const wrap = document.createElement('div');
    wrap.className = "btns";

    if(state.q.type==="YES_NO"){
      const b1=document.createElement('button'); b1.type="button"; b1.textContent="Sim";
      const b0=document.createElement('button'); b0.type="button"; b0.textContent="Não";
      b1.onclick=()=>{ state.answer=true; markActive(wrap,b1); $('sendBtn').disabled = alreadySubmitted(state.unit) || !canSend(); };
      b0.onclick=()=>{ state.answer=false; markActive(wrap,b0); $('sendBtn').disabled = alreadySubmitted(state.unit) || !canSend(); };
      wrap.appendChild(b1); wrap.appendChild(b0);
      area.appendChild(wrap);
      const tip=document.createElement('div'); tip.className="small"; tip.style.marginTop="8px"; tip.textContent="Selecione uma opção.";
      area.appendChild(tip);
    } else {
      [1,2,3,4,5].forEach(n=>{
        const b=document.createElement('button'); b.type="button"; b.textContent=String(n);
        b.onclick=()=>{ state.answer=n; markActive(wrap,b); $('sendBtn').disabled = alreadySubmitted(state.unit) || !canSend(); };
        wrap.appendChild(b);
      });
      area.appendChild(wrap);
      const tip=document.createElement('div'); tip.className="small"; tip.style.marginTop="8px"; tip.textContent="1 = discordo totalmente | 5 = concordo totalmente";
      area.appendChild(tip);
    }
  }

  $('moodBtns').addEventListener('click',(e)=>{
    const btn = e.target.closest('button[data-mood]');
    if(!btn) return;
    state.mood = Number(btn.getAttribute('data-mood'));
    Array.from($('moodBtns').querySelectorAll('button')).forEach(b=>b.classList.remove('btn-active'));
    btn.classList.add('btn-active');
    $('sendBtn').disabled = alreadySubmitted(state.unit) || !canSend();
  });

  $('unitSelect').addEventListener('change', ()=>{
    state.unit = $('unitSelect').value;
    state.answer=null; state.mood=null;
    $('comment').value="";
    Array.from(document.querySelectorAll('.btn-active')).forEach(b=>b.classList.remove('btn-active'));
    renderQuestion(); setStatus();
    const p = new URLSearchParams(location.search);
    p.set('unit', state.unit);
    history.replaceState(null,"", location.pathname + "?" + p.toString() + location.hash);
  });

  $('sendBtn').addEventListener('click', ()=>{
    if(alreadySubmitted(state.unit)) return setStatus();
    if(!canSend()) return;

    const comment = ($('comment').value||"").trim().slice(0,240) || null;
    const record = {
      date: ymd,
      unit: state.unit,
      question_id: state.q.id,
      question_type: state.q.type,
      answer_yes_no: state.q.type==="YES_NO" ? state.answer : null,
      answer_likert_1_5: state.q.type==="LIKERT_1_5" ? state.answer : null,
      mood_1_4: state.mood,
      comment: comment,
      created_at: new Date().toISOString()
    };
    const arr = loadAll(state.unit);
    arr.push(record);
    saveAll(state.unit, arr);
    $('msg').textContent = "Obrigado. Sua resposta foi registrada (neste navegador).";
    $('msg').className="small ok";
    setStatus();
  });

  function allUnitsData(){
    const units=["mmb","tecnoend-rj","tecnoend-es"];
    let out=[];
    units.forEach(u=> out = out.concat(loadAll(u)));
    out.sort((a,b)=> (a.date===b.date ? (a.unit>b.unit?1:-1) : (a.date>b.date?1:-1)));
    return out;
  }
  function toCsv(rows){
    const headers=["date","unit","question_id","question_type","answer_yes_no","answer_likert_1_5","mood_1_4","comment","created_at"];
    const esc=(v)=>{ if(v===null||v===undefined) return ""; const s=String(v).replaceAll('"','""'); return `"${s}"`; };
    const lines=[headers.join(",")];
    rows.forEach(r=> lines.push(headers.map(h=>esc(r[h])).join(",")));
    return lines.join("\n");
  }

  $('exportBtn').addEventListener('click', ()=>{
    const rows = allUnitsData();
    const csv = toCsv(rows);
    const blob = new Blob([csv], {type:"text/csv;charset=utf-8"});
    const url = URL.createObjectURL(blob);
    const a=document.createElement('a'); a.href=url; a.download=`pesquisa_satisfacao_${ymd}.csv`;
    document.body.appendChild(a); a.click(); a.remove(); URL.revokeObjectURL(url);
    $('expMsg').textContent = rows.length ? `Exportado ${rows.length} registro(s).` : "Não há dados locais para exportar.";
  });

  $('clearBtn').addEventListener('click', ()=>{
    if(!confirm("Apagar todos os dados deste navegador? Isso não pode ser desfeito.")) return;
    ["mmb","tecnoend-rj","tecnoend-es"].forEach(u=>localStorage.removeItem(storageKey(u)));
    $('expMsg').textContent="Dados locais apagados.";
    $('msg').textContent="";
    setStatus();
  });

  function nav(){
    const h = location.hash || "";
    $('cardPriv').style.display = (h==="#privacidade") ? "block" : "none";
    $('cardExport').style.display = (h==="#exportar") ? "block" : "none";
  }
  window.addEventListener('hashchange', nav);

  renderQuestion(); setStatus(); nav();

  const p = new URLSearchParams(location.search);
  if(!p.get('unit')){ p.set('unit', state.unit); history.replaceState(null,"", location.pathname + "?" + p.toString() + location.hash); }
})();
</script>
</body>
</html>

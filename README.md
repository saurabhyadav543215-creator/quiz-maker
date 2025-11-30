# quiz-maker
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Online Quiz Maker</title>
  <style>
    :root{--bg:#f4f7fb;--card:#fff;--accent:#0d6efd;--muted:#6b7280}
    *{box-sizing:border-box}
    body{font-family:Inter,Segoe UI,Roboto,Arial;background:var(--bg);margin:0;padding:20px;color:#111}
    .wrap{max-width:1000px;margin:20px auto}
    header{display:flex;justify-content:space-between;align-items:center;margin-bottom:18px}
    header h1{margin:0;font-size:20px}
    .grid{display:grid;grid-template-columns:360px 1fr;gap:18px}
    .card{background:var(--card);padding:16px;border-radius:10px;box-shadow:0 6px 20px rgba(15,23,42,0.06)}
    label{display:block;margin-top:8px;font-size:13px;color:var(--muted)}
    input[type=text], textarea, select{width:100%;padding:10px;border-radius:8px;border:1px solid #e6eef7;margin-top:6px}
    button{background:var(--accent);color:white;border:0;padding:10px 12px;border-radius:8px;cursor:pointer}
    .muted{color:var(--muted);font-size:13px}
    .question{border:1px dashed #e6eef7;padding:10px;border-radius:8px;margin-top:10px}
    .actions{display:flex;gap:8px;margin-top:12px}
    .quiz-list{max-height:520px;overflow:auto}
    .take-area{padding:18px}
    .option{display:flex;align-items:center;gap:8px;margin-top:8px}
    .result{background:#ecfdf5;border:1px solid #a7f3d0;color:#065f46;padding:10px;border-radius:8px;margin-top:8px}
    .danger{background:#fff1f2;border:1px solid #fecaca;color:#7f1d1d;padding:10px;border-radius:8px;margin-top:8px}
    .small{font-size:13px;color:var(--muted)}
  </style>
</head>
<body>
  <div class="wrap">
    <header>
      <h1>Online Quiz Maker</h1>
      <div class="small">Create, export, import and take quizzes — locally in your browser</div>
    </header>

    <div class="grid">
      <div class="card">
        <h3>Create / Edit Quiz</h3>
        <label>Quiz Title</label>
        <input id="quizTitle" type="text" placeholder="e.g. JavaScript Basics" />

        <label>Question Text</label>
        <textarea id="qText" rows="2" placeholder="Type the question..."></textarea>

        <div id="optionsWrap">
          <label>Options</label>
          <div id="options"></div>
        </div>

        <div style="display:flex;gap:8px;margin-top:8px">
          <button id="addOption">Add Option</button>
          <button id="addQuestion">Add Question</button>
          <button id="clearForm" style="background:#6b7280">Clear</button>
        </div>

        <hr style="margin:12px 0" />
        <div class="actions">
          <button id="saveQuiz">Save Quiz</button>
          <button id="exportQuiz" style="background:#10b981">Export (JSON)</button>
          <label style="display:inline-flex;align-items:center;gap:8px;margin-left:8px"><input id="importFile" type="file" accept="application/json" style="display:none"/><button id="importBtn" style="background:#f59e0b">Import</button></label>
        </div>

        <div class="small" style="margin-top:10px">Saved quizzes are stored in your browser (localStorage). Export to share or backup.</div>
      </div>

      <div class="card">
        <h3>Quizzes</h3>
        <div class="quiz-list" id="quizList"></div>
      </div>

      <div class="card" style="grid-column:1/3">
        <h3>Take Quiz</h3>
        <div class="take-area card" id="takeArea">
          <div class="small">Select a quiz from the left to begin.</div>
        </div>
      </div>
    </div>
  </div>

<script>
  // Simple client-side quiz maker
  const state = { currentOptions: [], quizzes: loadQuizzes() };

  const el = id => document.getElementById(id);

  function loadQuizzes(){
    try{ const raw = localStorage.getItem('quizzes_v1'); return raw? JSON.parse(raw) : []; }catch(e){ return []; }
  }
  function saveQuizzes(){ localStorage.setItem('quizzes_v1', JSON.stringify(state.quizzes)); renderQuizList(); }

  // initialize option inputs
  function renderOptions(){
    const wrap = el('options'); wrap.innerHTML = '';
    state.currentOptions.forEach((o,i)=>{
      const div = document.createElement('div'); div.className='option';
      div.innerHTML = `<input type='text' data-i='${i}' value='${o.text}' placeholder='Option ${i+1}' style='flex:1;padding:8px;border-radius:6px;border:1px solid #e6eef7'/>` +
                      `<label style='display:inline-flex;align-items:center;gap:6px'><input type='checkbox' data-cb='${i}' ${o.correct? 'checked':''}/> Correct</label>` +
                      `<button data-del='${i}' style='background:#ef4444;color:white;border:0;padding:6px 8px;border-radius:6px;margin-left:6px'>Del</button>`;
      wrap.appendChild(div);
    });
  }

  function addOption(){ state.currentOptions.push({text:'', correct:false}); renderOptions(); }
  function clearForm(){ el('quizTitle').value=''; el('qText').value=''; state.currentOptions = []; addOption(); addOption(); }

  // add question to a temporary list on quiz object
  function addQuestionToQuiz(){
    const title = el('quizTitle').value.trim();
    const qtxt = el('qText').value.trim();
    if(!qtxt){ alert('Please enter question text'); return }
    const opts = Array.from(document.querySelectorAll('#options .option')).map(div=>{
      const inp = div.querySelector('input[type=text]'); const i = Number(inp.dataset.i);
      const cb = div.querySelector('input[type=checkbox]'); return { text: inp.value.trim(), correct: !!cb.checked };
    }).filter(o=>o.text);
    if(opts.length<2){ alert('Please provide at least 2 options with text'); return }
    if(!opts.some(o=>o.correct)){ alert('Mark at least one correct option'); return }

    // create quiz object if not present
    let quiz = state.tempQuiz; if(!quiz){ quiz = { title: title || 'Untitled Quiz', questions: [] }; state.tempQuiz = quiz; }
    quiz.title = title || quiz.title;
    quiz.questions.push({ text: qtxt, options: opts });
    // clear question fields
    el('qText').value=''; state.currentOptions = []; addOption(); addOption(); renderOptions(); renderTempPreview();
  }

  function renderTempPreview(){
    const list = state.tempQuiz ? state.tempQuiz.questions : [];
    const box = document.createElement('div'); box.innerHTML = '<h4>Preview ('+ (state.tempQuiz? state.tempQuiz.title:'No quiz') +')</h4>';
    list.forEach((q,qi)=>{
      const qdiv = document.createElement('div'); qdiv.className='question'; qdiv.innerHTML = '<strong>Q'+(qi+1)+'.</strong> '+q.text + '<div class="small">Options: '+q.options.map(o=>o.text).join(', ')+'</div>';
      box.appendChild(qdiv);
    });
    const takeArea = el('takeArea'); takeArea.innerHTML=''; takeArea.appendChild(box);
  }

  function saveQuiz(){
    if(!state.tempQuiz || !state.tempQuiz.questions.length){ alert('Add at least one question to save a quiz'); return }
    state.quizzes.push(state.tempQuiz); state.tempQuiz = null; saveQuizzes(); clearForm(); renderTempPreview(); alert('Quiz saved');
  }

  // render list of quizzes
  function renderQuizList(){
    const wrap = el('quizList'); wrap.innerHTML=''; if(!state.quizzes.length) wrap.innerHTML='<div class="small">No quizzes saved</div>';
    state.quizzes.forEach((q,idx)=>{
      const item = document.createElement('div'); item.className='card';
      item.innerHTML = `<div style='display:flex;justify-content:space-between;align-items:center'><div><strong>${q.title}</strong><div class='small'>${q.questions.length} questions</div></div>` +
                       `<div style='display:flex;gap:8px'><button data-run='${idx}'>Take</button><button data-edit='${idx}' style='background:#6b7280'>Edit</button><button data-del='${idx}' style='background:#ef4444'>Delete</button></div></div>`;
      wrap.appendChild(item);
    });
  }

  // take quiz UI
  function takeQuiz(idx){
    const quiz = state.quizzes[idx];
    if(!quiz) return;
    const area = el('takeArea'); area.innerHTML='';
    const title = document.createElement('h3'); title.textContent = quiz.title; area.appendChild(title);
    const form = document.createElement('form'); form.id='quizForm';
    quiz.questions.forEach((q,qi)=>{
      const qbox = document.createElement('div'); qbox.className='question';
      qbox.innerHTML = `<div><strong>Q${qi+1}.</strong> ${q.text}</div>`;
      q.options.forEach((opt,oi)=>{
        const id = 'q'+qi+'o'+oi;
        const label = document.createElement('label'); label.style.display='block';
        label.innerHTML = `<input type='checkbox' name='q${qi}' value='${oi}' id='${id}' /> <span style='margin-left:8px'>${opt.text}</span>`;
        qbox.appendChild(label);
      });
      form.appendChild(qbox);
    });
    const submit = document.createElement('button'); submit.textContent='Submit'; submit.type='submit'; submit.style.marginTop='12px';
    form.appendChild(submit);
    area.appendChild(form);

    form.addEventListener('submit', (ev)=>{
      ev.preventDefault(); const formData = new FormData(form);
      let correctCount = 0; let total = quiz.questions.length;
      quiz.questions.forEach((q,qi)=>{
        const selected = formData.getAll('q'+qi).map(x=>Number(x));
        const correctSet = q.options.map((o,i)=>o.correct? i : -1).filter(i=>i!==-1);
        // allow multiple correct options
        const isCorrect = selected.length === correctSet.length && selected.every(s=>correctSet.includes(s));
        if(isCorrect) correctCount++;
      });
      area.innerHTML = `<div class='result'>You scored ${correctCount} out of ${total} (${Math.round(correctCount/total*100)}%)</div>`;
    });
  }

  // delete quiz
  function deleteQuiz(idx){ if(!confirm('Delete this quiz?')) return; state.quizzes.splice(idx,1); saveQuizzes(); }

  // edit quiz: load into tempQuiz and open
  function editQuiz(idx){ state.tempQuiz = JSON.parse(JSON.stringify(state.quizzes[idx])); // deep copy
    // set title and preview
    el('quizTitle').value = state.tempQuiz.title;
    // clear take area preview and show questions
    const questions = state.tempQuiz.questions || [];
    // We'll let user add more questions; to edit existing we would need more controls — keep simple: remove original and recreate
    // Load first question into form as example
    if(questions.length){ el('qText').value = questions[0].text; state.currentOptions = questions[0].options.map(o=>({text:o.text, correct:o.correct})); renderOptions(); renderTempPreview(); }
    // remove original from saved list (they can save again)
    state.quizzes.splice(idx,1); saveQuizzes();
  }

  // Export quiz set (all) as JSON file
  function exportQuizzes(){ const data = JSON.stringify(state.quizzes, null, 2); const blob = new Blob([data], {type:'application/json'}); const url = URL.createObjectURL(blob); const a = document.createElement('a'); a.href=url; a.download='quizzes.json'; document.body.appendChild(a); a.click(); a.remove(); URL.revokeObjectURL(url); }

  // Import from file
  function importQuizzesFromFile(file){ const reader = new FileReader(); reader.onload = e=>{
      try{ const imported = JSON.parse(e.target.result); if(Array.isArray(imported)){
        state.quizzes = state.quizzes.concat(imported); saveQuizzes(); alert('Imported '+imported.length+' quizzes');
      } else alert('Invalid format'); }catch(err){ alert('Error reading file'); }
    }; reader.readAsText(file);
  }

  // event bindings
  el('addOption').addEventListener('click', addOption);
  el('clearForm').addEventListener('click', clearForm);
  el('addQuestion').addEventListener('click', addQuestionToQuiz);
  el('saveQuiz').addEventListener('click', saveQuiz);
  el('exportQuiz').addEventListener('click', exportQuizzes);
  el('importBtn').addEventListener('click', ()=> el('importFile').click());
  el('importFile').addEventListener('change', (ev)=>{ const f = ev.target.files[0]; if(f) importQuizzesFromFile(f); });

  // delegated events for dynamic quiz list and options
  document.addEventListener('click', (ev)=>{
    const run = ev.target.dataset.run; const idx = ev.target.dataset.del; const edit = ev.target.dataset.edit;
    if(run!==undefined) takeQuiz(Number(run));
    if(idx!==undefined) deleteQuiz(Number(idx));
    if(edit!==undefined) editQuiz(Number(edit));
    // options delete
    const delOpt = ev.target.dataset.delopt; if(delOpt!==undefined) { state.currentOptions.splice(Number(delOpt),1); renderOptions(); }
    // delete option button in options area
    const del = ev.target.dataset.del; if(del!==undefined && ev.target.closest('#options')){ state.currentOptions.splice(Number(del),1); renderOptions(); }
  });

  // listen for changes in option inputs
  document.addEventListener('input', (ev)=>{
    if(ev.target && ev.target.closest('#options')){
      const i = Number(ev.target.dataset.i); if(!Number.isNaN(i)){
        state.currentOptions[i].text = ev.target.value;
      }
    }
    if(ev.target && ev.target.matches('#options input[type=checkbox]')){
      const i = Number(ev.target.dataset.cb); state

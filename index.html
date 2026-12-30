<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>How Well Do You Know Me?</title>
<style>
  body { font-family: system-ui, sans-serif; background:#1d1230; color:#fff; margin:0; padding:20px 16px 60px; }
  main { max-width:520px; margin:auto; }
  h1 { font-size:1.5rem; }
  .card { background:#2e1f4a; border-radius:14px; padding:14px; margin:12px 0; }
  input, textarea, button { font:inherit; font-size:16px; width:100%; box-sizing:border-box; border-radius:10px; border:0; padding:12px; margin-top:8px; }
  button { background:#ff5c8a; color:#fff; font-weight:600; }
  button.alt { background:#4b3773; }
  button.on { background:#2fbf71; }
  .row { display:flex; gap:8px; }
  small { opacity:.75; display:block; margin-top:8px; }
</style>
</head>
<body>
<main id="app"></main>
<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
<script src="config.js"></script>
<script src="questions.js"></script>
<script>
const db = supabase.createClient(SUPABASE_URL, SUPABASE_KEY);
const app = document.getElementById('app');
const store = {
  get(k) { try { return JSON.parse(localStorage.getItem(k)); } catch { return null; } },
  set(k, v) { try { localStorage.setItem(k, JSON.stringify(v)); } catch {} }
};
let me = store.get('me'), state = null, view = null, drawn = '';

function el(tag, text, props = {}) {
  const e = document.createElement(tag);
  if (text) e.textContent = text;
  return Object.assign(e, props);
}
function button(label, onclick, cls = '') { return el('button', label, { onclick, className: cls }); }

async function rpc(fn, args) {
  const { data, error } = await db.rpc(fn, args);
  if (error) { alert(error.message); throw error; }
  return data;
}
const auth = () => ({ p_code: me.code, p_token: me.token });

async function refresh() {
  if (!me) return home();
  state = await rpc('get_state', auth());
  draw();
}

function home() {
  const name = el('input', '', { placeholder: 'Your name' });
  const code = el('input', '', { placeholder: 'Game code (to join)' });
  const go = async (fn, args) => {
    if (!name.value.trim()) return alert('Add your name first');
    me = await rpc(fn, { ...args, p_name: name.value.trim() });
    store.set('me', me);
    refresh();
  };
  app.replaceChildren(el('h1', 'How well do you know me?'), name,
    button('Start a new game', () => go('create_game', {})), code,
    button('Join with code', () => go('join_game', { p_code: code.value.trim() }), 'alt'));
}

function draw() {
  const round = view === null ? null : (state.rounds[view] || {});
  // don't redraw while someone is typing
  const sig = JSON.stringify([view, view === null ? state : (round.mine ? [round, state.players] : 'form')]);
  if (sig === drawn) return;
  drawn = sig;
  app.replaceChildren();
  if (view === null) menu();
  else if (!round.mine) form();
  else if (!round.theirs) {
    app.append(el('h1', 'Answers locked in 🔒'), el('p', 'Waiting for your friend to finish this round…'), back());
  } else reveal(round);
}

const back = () => button('Back to rounds', () => { view = null; draw(); scrollTo(0, 0); }, 'alt');
const friend = () => state.players.find(p => p

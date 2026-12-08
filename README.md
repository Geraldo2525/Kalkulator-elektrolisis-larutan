<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="description" content="Kalkulator elektrolisis berdasarkan hukum Faraday: hitung massa, waktu, atau arus listrik.">
<title>Kalkulator Elektrolisis</title>
<style>
:root{--bg:#eef4f5;--card:#fff;--ink:#0f2a33;--muted:#587480;--line:#cfdde1;--accent:#12798a;--accent-ink:#fff;--cu:#c8763a;--liquid:#c3e7ed;--out:#e4f3f5;--err:#c92a2a}
@media(prefers-color-scheme:dark){:root{--bg:#0a181d;--card:#11242b;--ink:#e3f1f4;--muted:#8aa7b1;--line:#25404a;--accent:#4cc3d3;--accent-ink:#06222a;--cu:#e0904f;--liquid:#17424c;--out:#173038;--err:#ff8787}}
*{box-sizing:border-box}
[hidden]{display:none!important}
body{margin:0;background:var(--bg);color:var(--ink);font:16px/1.5 "Trebuchet MS","Segoe UI",system-ui,sans-serif;padding:16px}
main{max-width:520px;margin:0 auto}
header{text-align:center;margin-bottom:12px}
header svg{width:100%;max-width:340px;height:auto}
h1{font-size:1.55rem;line-height:1.2;margin:4px 0}
.sub{margin:0;color:var(--muted);font-size:.92rem}
.card{background:var(--card);border:1px solid var(--line);border-radius:14px;padding:18px;margin-top:14px}
label{display:block;font-size:.85rem;color:var(--muted);margin:14px 0 4px}
input:not([type=checkbox]),select{width:100%;padding:11px;font:inherit;border:1px solid var(--line);border-radius:8px;background:var(--bg);color:var(--ink)}
input:focus-visible,select:focus-visible,button:focus-visible,summary:focus-visible{outline:2px solid var(--accent);outline-offset:2px}
.row{display:flex;gap:8px}.row>:first-child{flex:2}.row>:last-child{flex:1}
.grid2{display:grid;grid-template-columns:1fr 1fr;gap:10px}
.tabs{display:grid;grid-template-columns:repeat(3,1fr);gap:4px;background:var(--bg);padding:4px;border-radius:10px;border:1px solid var(--line)}
.tabs button{padding:9px;border:0;border-radius:7px;background:transparent;color:var(--muted);font:inherit;font-weight:600;cursor:pointer}
.tabs button[aria-pressed=true]{background:var(--accent);color:var(--accent-ink)}
.rx{margin:8px 0 0;font-size:.9rem;color:var(--cu);min-height:1.4em}
.chk{display:flex;align-items:center;gap:8px;color:var(--ink);font-size:.9rem;margin-top:14px}
.go{width:100%;margin-top:18px;padding:13px;font:inherit;font-weight:700;font-size:1.05rem;border:0;border-radius:10px;background:var(--accent);color:var(--accent-ink);cursor:pointer}
.go:active{transform:scale(.99)}
.ghost{width:100%;margin-top:14px;padding:10px;font:inherit;border:1px solid var(--line);border-radius:10px;background:transparent;color:var(--ink);cursor:pointer}
#err{margin:10px 0 0;color:var(--err);font-size:.9rem}
.big{font-size:2rem;font-weight:700;line-height:1.2;margin:0;font-variant-numeric:tabular-nums}
.lbl{margin:0 0 12px;color:var(--muted);font-size:.85rem}
dl{margin:0;background:var(--out);border-radius:10px;padding:6px 14px}
dl div{display:flex;justify-content:space-between;gap:12px;padding:8px 0;border-bottom:1px solid var(--line)}
dl div:last-child{border:0}
dt{color:var(--muted);font-size:.88rem}dd{margin:0;font-weight:600;text-align:right;font-variant-numeric:tabular-nums}
details{margin-top:14px}summary{cursor:pointer;font-weight:600}
ol{padding-left:20px;font-size:.9rem;color:var(--muted)}li{margin:6px 0;overflow-wrap:anywhere}
footer{text-align:center;color:var(--muted);font-size:.8rem;margin:16px 0}
.b{animation:rise 1.8s ease-in infinite}
@keyframes rise{from{transform:translateY(0);opacity:.9}to{transform:translateY(-50px);opacity:0}}
@media(prefers-reduced-motion:reduce){.b{animation:none}}
</style>
</head>
<body>
<main>
<header>
  <svg viewBox="0 0 300 170" role="img" aria-label="Ilustrasi sel elektrolisis dengan anode dan katode">
    <path d="M91 28V12H132M168 12H219V28" fill="none" stroke="var(--ink)" stroke-width="2"/>
    <line x1="132" y1="2" x2="132" y2="22" stroke="var(--ink)" stroke-width="3"/>
    <line x1="168" y1="7" x2="168" y2="17" stroke="var(--ink)" stroke-width="3"/>
    <text x="118" y="16" font-size="12" fill="var(--muted)" text-anchor="end">+</text>
    <text x="182" y="16" font-size="12" fill="var(--muted)">−</text>
    <rect x="62" y="70" width="176" height="86" fill="var(--liquid)"/>
    <path d="M60 40V150Q60 158 68 158H232Q240 158 240 150V40" fill="none" stroke="var(--ink)" stroke-width="2.5"/>
    <rect id="dep" x="214" y="70" width="10" height="58" rx="2" fill="var(--cu)"/>
    <rect x="86" y="28" width="10" height="100" rx="2" fill="var(--ink)" opacity=".75"/>
    <rect x="214" y="28" width="10" height="100" rx="2" fill="var(--ink)" opacity=".75"/>
    <g id="bub" style="display:none" fill="none" stroke="var(--ink)" stroke-width="1.2" opacity=".7">
      <circle class="b" cx="212" cy="120" r="2.5" style="animation-delay:0s"/>
      <circle class="b" cx="226" cy="124" r="2" style="animation-delay:.4s"/>
      <circle class="b" cx="219" cy="118" r="3" style="animation-delay:.9s"/>
      <circle class="b" cx="209" cy="126" r="2" style="animation-delay:1.3s"/>
      <circle class="b" cx="228" cy="116" r="2.5" style="animation-delay:.7s"/>
    </g>
    <text x="91" y="148" font-size="10" fill="var(--muted)" text-anchor="middle">Anode</text>
    <text x="219" y="148" font-size="10" fill="var(--muted)" text-anchor="middle">Katode</text>
  </svg>
  <h1>Kalkulator Elektrolisis</h1>
  <p class="sub">Berdasarkan hukum Faraday. Hitung massa, waktu, atau arus.</p>
</header>

<section class="card">
  <div class="tabs" role="group" aria-label="Yang ingin dihitung">
    <button type="button" data-mode="massa" aria-pressed="true">Massa</button>
    <button type="button" data-mode="waktu" aria-pressed="false">Waktu</button>
    <button type="button" data-mode="arus" aria-pressed="false">Arus</button>
  </div>

  <label for="zat">Zat</label>
  <select id="zat"><option value="">Isi manual</option></select>
  <p class="rx" id="rx"></p>

  <div class="grid2">
    <div><label for="mr">Ar / Mr</label><input id="mr" type="number" step="any" min="0" inputmode="decimal"></div>
    <div><label for="n">Jumlah elektron (n)</label><input id="n" type="number" step="1" min="1" inputmode="numeric"></div>
  </div>

  <div id="gI">
    <label for="i">Arus listrik</label>
    <div class="row"><input id="i" type="number" step="any" min="0" inputmode="decimal">
    <select id="iu" aria-label="Satuan arus"><option value="1">A</option><option value="0.001">mA</option></select></div>
  </div>

  <div id="gT">
    <label for="t">Waktu</label>
    <div class="row"><input id="t" type="number" step="any" min="0" inputmode="decimal">
    <select id="tu" aria-label="Satuan waktu"><option value="1">detik</option><option value="60" selected>menit</option><option value="3600">jam</option></select></div>
  </div>

  <div id="gM" hidden>
    <label for="m">Massa zat</label>
    <div class="row"><input id="m" type="number" step="any" min="0" inputmode="decimal">
    <select id="mu" aria-label="Satuan massa"><option value="1">gram</option><option value="0.001">mg</option><option value="1000">kg</option></select></div>
  </div>

  <label class="chk"><input type="checkbox" id="gas"> Zat berupa gas (tampilkan volume)</label>
  <button type="button" id="hitung" class="go">Hitung</button>
  <p id="err" role="alert"></p>
</section>

<section class="card" id="hasil" hidden>
  <p class="big" id="big"></p>
  <p class="lbl" id="bigl"></p>
  <dl id="rows"></dl>
  <details><summary>Lihat langkah pengerjaan</summary><ol id="steps"></ol></details>
  <button type="button" id="salin" class="ghost">Salin hasil</button>
</section>

<footer>F = 96.500 C/mol. Volume gas: STP 22,4 L/mol, RTP 24 L/mol.</footer>
</main>

<script>
const F = 96500;
const ZAT = [
  {n:'Tembaga',s:'Cu',mr:63.5,e:2,rx:'Cu²⁺ + 2e⁻ → Cu'},
  {n:'Perak',s:'Ag',mr:108,e:1,rx:'Ag⁺ + e⁻ → Ag'},
  {n:'Emas',s:'Au',mr:197,e:3,rx:'Au³⁺ + 3e⁻ → Au'},
  {n:'Aluminium',s:'Al',mr:27,e:3,rx:'Al³⁺ + 3e⁻ → Al'},
  {n:'Seng',s:'Zn',mr:65.4,e:2,rx:'Zn²⁺ + 2e⁻ → Zn'},
  {n:'Nikel',s:'Ni',mr:58.7,e:2,rx:'Ni²⁺ + 2e⁻ → Ni'},
  {n:'Kromium',s:'Cr',mr:52,e:3,rx:'Cr³⁺ + 3e⁻ → Cr'},
  {n:'Timah',s:'Sn',mr:118.7,e:2,rx:'Sn²⁺ + 2e⁻ → Sn'},
  {n:'Timbal',s:'Pb',mr:207,e:2,rx:'Pb²⁺ + 2e⁻ → Pb'},
  {n:'Natrium (lelehan)',s:'Na',mr:23,e:1,rx:'Na⁺ + e⁻ → Na'},
  {n:'Hidrogen',s:'H₂',mr:2,e:2,gas:'k',rx:'2H⁺ + 2e⁻ → H₂ (katode)'},
  {n:'Oksigen',s:'O₂',mr:32,e:4,gas:'a',rx:'2H₂O → O₂ + 4H⁺ + 4e⁻ (anode)'},
  {n:'Klorin',s:'Cl₂',mr:71,e:2,gas:'a',rx:'2Cl⁻ → Cl₂ + 2e⁻ (anode)'}
];
const $ = id => document.getElementById(id);
const fmt = x => x.toLocaleString('id-ID', {maximumSignificantDigits: 4});
let mode = 'massa', gasSide = null, ringkas = '';

ZAT.forEach((z, i) => {
  const o = document.createElement('option');
  o.value = i; o.textContent = z.n + ' (' + z.s + ')';
  $('zat').appendChild(o);
});

$('zat').addEventListener('change', e => {
  const z = ZAT[e.target.value];
  if (!z) { $('rx').textContent = ''; return; }
  $('mr').value = z.mr; $('n').value = z.e;
  gasSide = z.gas || null; $('gas').checked = !!z.gas;
  $('rx').textContent = z.rx;
});
['mr', 'n'].forEach(id => $(id).addEventListener('input', () => { $('zat').value = ''; $('rx').textContent = ''; }));
$('gas').addEventListener('change', e => { gasSide = e.target.checked ? (gasSide || 'k') : null; });

document.querySelectorAll('[data-mode]').forEach(b => b.addEventListener('click', () => {
  mode = b.dataset.mode;
  document.querySelectorAll('[data-mode]').forEach(x => x.setAttribute('aria-pressed', x === b));
  $('gI').hidden = mode === 'arus';
  $('gT').hidden = mode === 'waktu';
  $('gM').hidden = mode === 'massa';
  $('hasil').hidden = true; $('err').textContent = '';
}));

document.querySelectorAll('input').forEach(i => i.addEventListener('keydown', e => { if (e.key === 'Enter') hitung(); }));
$('hitung').addEventListener('click', hitung);

function dur(s) {
  s = Math.round(s);
  if (s < 60) return fmt(s) + ' detik';
  const h = Math.floor(s / 3600), m = Math.floor(s % 3600 / 60), d = s % 60;
  return [h && h + ' jam', m && m + ' menit', d && d + ' detik'].filter(Boolean).join(' ');
}

function gambar(massa) {
  const w = gasSide ? 0 : Math.min(14, 2 + 3.2 * Math.log10(1 + massa * 40));
  $('dep').setAttribute('x', 214 - w);
  $('dep').setAttribute('width', 10 + 2 * w);
  $('bub').style.display = gasSide ? '' : 'none';
  $('bub').setAttribute('transform', gasSide === 'a' ? 'translate(-128 0)' : '');
}

function hitung() {
  const mr = +$('mr').value, n = +$('n').value;
  const I = +$('i').value * +$('iu').value;
  const t = +$('t').value * +$('tu').value;
  const m = +$('m').value * +$('mu').value;
  const perlu = [mr, n];
  if (mode !== 'arus') perlu.push(I);
  if (mode !== 'waktu') perlu.push(t);
  if (mode !== 'massa') perlu.push(m);
  if (perlu.some(x => !(x > 0))) {
    $('hasil').hidden = true;
    $('err').textContent = 'Isi semua kolom yang tampil dengan angka lebih dari 0.';
    return;
  }
  $('err').textContent = '';

  let Q, mole, mol, massa = m, waktu = t, arus = I, langkah = [];
  if (mode === 'massa') {
    Q = I * t; mole = Q / F; mol = mole / n; massa = mol * mr;
    langkah = [
      `Q = I × t = ${fmt(I)} A × ${fmt(t)} s = ${fmt(Q)} C`,
      `mol e⁻ = Q ÷ F = ${fmt(Q)} ÷ 96.500 = ${fmt(mole)} mol`,
      `mol zat = mol e⁻ ÷ n = ${fmt(mole)} ÷ ${fmt(n)} = ${fmt(mol)} mol`,
      `m = mol × Mr = ${fmt(mol)} × ${fmt(mr)} = ${fmt(massa)} g`
    ];
  } else {
    mol = m / mr; mole = mol * n; Q = mole * F;
    langkah = [
      `mol zat = m ÷ Mr = ${fmt(m)} ÷ ${fmt(mr)} = ${fmt(mol)} mol`,
      `mol e⁻ = mol zat × n = ${fmt(mol)} × ${fmt(n)} = ${fmt(mole)} mol`,
      `Q = mol e⁻ × F = ${fmt(mole)} × 96.500 = ${fmt(Q)} C`
    ];
    if (mode === 'waktu') { waktu = Q / I; langkah.push(`t = Q ÷ I = ${fmt(Q)} ÷ ${fmt(I)} = ${fmt(waktu)} s`); }
    else { arus = Q / t; langkah.push(`I = Q ÷ t = ${fmt(Q)} ÷ ${fmt(t)} = ${fmt(arus)} A`); }
  }

  let besar, label;
  if (mode === 'massa') { besar = massa < 1 ? `${fmt(massa)} gram (${fmt(massa * 1000)} mg)` : fmt(massa) + ' gram'; label = 'Massa zat yang dihasilkan'; }
  else if (mode === 'waktu') { besar = dur(waktu); label = 'Waktu yang dibutuhkan'; }
  else { besar = fmt(arus) + ' A'; label = 'Arus yang dibutuhkan'; }

  const baris = [['Muatan listrik (Q)', fmt(Q) + ' C'], ['Mol elektron', fmt(mole) + ' mol'], ['Mol zat', fmt(mol) + ' mol']];
  if (mode !== 'massa') baris.push(['Massa zat', fmt(massa) + ' g']);
  if (mode !== 'waktu') baris.push(['Waktu', dur(waktu)]);
  if (mode !== 'arus') baris.push(['Arus', fmt(arus) + ' A']);
  if (gasSide || $('gas').checked) {
    baris.push(['Volume gas (STP)', fmt(mol * 22.4) + ' L'], ['Volume gas (RTP)', fmt(mol * 24) + ' L']);
    langkah.push(`V (STP) = mol × 22,4 = ${fmt(mol)} × 22,4 = ${fmt(mol * 22.4)} L`);
  }

  $('big').textContent = besar;
  $('bigl').textContent = label;
  $('rows').innerHTML = baris.map(r => `<div><dt>${r[0]}</dt><dd>${r[1]}</dd></div>`).join('');
  $('steps').innerHTML = langkah.map(s => `<li>${s}</li>`).join('');
  $('hasil').hidden = false;
  ringkas = `${label}: ${besar}\n` + baris.map(r => `${r[0]}: ${r[1]}`).join('\n');
  gambar(massa);
  $('hasil').scrollIntoView({behavior: 'smooth', block: 'nearest'});
}

$('salin').addEventListener('click', async () => {
  try {
    await navigator.clipboard.writeText(ringkas);
    $('salin').textContent = 'Tersalin';
    setTimeout(() => $('salin').textContent = 'Salin hasil', 1500);
  } catch (e) { $('salin').textContent = 'Gagal menyalin'; }
});
</script>
</body>
</html>

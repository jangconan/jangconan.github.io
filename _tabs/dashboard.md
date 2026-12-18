---
title: dashboard
icon: fas fa-chart-line
order: 5
---

<div class="gcd" id="gcd">
  <div class="gcd-head">
    <div>
      <p class="gcd-sub">방문 통계는 쿠키 없이 개인정보를 모으지 않는 <a href="https://www.goatcounter.com" target="_blank" rel="noopener">GoatCounter</a>로 집계해요.</p>
    </div>
    <div class="gcd-range" role="group" aria-label="기간">
      <button type="button" data-days="7">7일</button>
      <button type="button" data-days="14">14일</button>
      <button type="button" data-days="30" class="on">30일</button>
    </div>
  </div>
  <div class="gcd-cards">
    <div class="gcd-card"><span class="gcd-label">📈 전체 조회수</span><strong id="gcd-total">-</strong><small>블로그 시작부터</small></div>
    <div class="gcd-card"><span class="gcd-label">🙋 전체 방문자</span><strong id="gcd-unique">-</strong><small>중복 제외</small></div>
    <div class="gcd-card"><span class="gcd-label">🗓️ 기간 조회수</span><strong id="gcd-range-total">-</strong><small id="gcd-range-label">최근 30일</small></div>
    <div class="gcd-card"><span class="gcd-label">✍️ 글 수</span><strong>{{ site.posts | size }}</strong><small>지금까지 쓴 글</small></div>
  </div>
  <div class="gcd-grid">
    <section class="gcd-panel gcd-wide">
      <h3>📊 일별 조회수</h3>
      <div id="gcd-daily" class="gcd-chart"><p class="gcd-empty">불러오는 중…</p></div>
    </section>
    <section class="gcd-panel">
      <h3>🔥 인기 글 TOP 5</h3>
      <div id="gcd-bars"><p class="gcd-empty">불러오는 중…</p></div>
    </section>
    <section class="gcd-panel">
      <h3>📋 글별 조회수</h3>
      <div class="gcd-table-wrap">
        <table class="gcd-table">
          <thead><tr><th>순위</th><th>글</th><th>조회</th></tr></thead>
          <tbody id="gcd-rows"><tr><td colspan="3" class="gcd-empty">불러오는 중…</td></tr></tbody>
        </table>
      </div>
    </section>
  </div>
  <details class="gcd-more">
    <summary>🔍 유입 경로·브라우저·국가까지 자세히 보기</summary>
    <iframe title="GoatCounter 상세 통계" loading="lazy" data-src="https://jangconan.goatcounter.com"></iframe>
    <p class="gcd-sub"><a href="https://jangconan.goatcounter.com" target="_blank" rel="noopener">새 창으로 크게 보기 ↗</a></p>
  </details>
</div>

<style>
.gcd{--gcd-accent:#7c6cf2;--gcd-accent2:#f6a623;}
.gcd-head{display:flex;justify-content:space-between;align-items:center;gap:1rem;flex-wrap:wrap;margin-bottom:1.2rem}
.gcd-sub{margin:0;font-size:.9rem;color:var(--text-muted-color)}
.gcd-range{display:flex;gap:.4rem}
.gcd-range button{border:1px solid var(--main-border-color);background:var(--card-bg);color:var(--text-color);border-radius:.5rem;padding:.3rem .8rem;font-size:.85rem;cursor:pointer}
.gcd-range button.on{background:var(--gcd-accent);border-color:var(--gcd-accent);color:#fff}
.gcd-cards{display:grid;grid-template-columns:repeat(4,minmax(0,1fr));gap:.8rem;margin-bottom:1rem}
.gcd-card{background:var(--card-bg);border:1px solid var(--main-border-color);border-radius:.8rem;padding:1rem 1.1rem;display:flex;flex-direction:column;gap:.2rem}
.gcd-card strong{font-size:1.7rem;line-height:1.2;color:var(--heading-color)}
.gcd-label{font-size:.85rem;color:var(--text-muted-color)}
.gcd-card small{font-size:.75rem;color:var(--text-muted-color)}
.gcd-grid{display:grid;grid-template-columns:minmax(0,1fr) minmax(0,1fr);gap:1rem}
.gcd-wide{grid-column:1/-1}
.gcd-panel{min-width:0;background:var(--card-bg);border:1px solid var(--main-border-color);border-radius:.8rem;padding:1rem 1.2rem}
.gcd-panel h3{font-size:1rem;margin:0 0 .8rem}
.gcd-chart svg{width:100%;height:auto;display:block}
.gcd-chart text{fill:var(--text-muted-color);font-size:10px}
.gcd-bar{margin-bottom:.7rem}
.gcd-bar-top{display:flex;justify-content:space-between;font-size:.82rem;gap:.5rem}
.gcd-bar-top a{overflow:hidden;text-overflow:ellipsis;white-space:nowrap}
.gcd-bar-track{height:.55rem;background:var(--main-border-color);border-radius:1rem;margin-top:.25rem;overflow:hidden}
.gcd-bar-fill{height:100%;background:linear-gradient(90deg,var(--gcd-accent2),#f7c76b);border-radius:1rem;transition:width .6s}
.gcd-table-wrap{max-height:22rem;overflow:auto}
.gcd-table{width:100%;table-layout:fixed;font-size:.82rem;border-collapse:collapse}
.gcd-table td:nth-child(2){overflow:hidden;text-overflow:ellipsis;white-space:nowrap}
.gcd-table th,.gcd-table td{padding:.45rem .3rem;border-bottom:1px solid var(--main-border-color);text-align:left}
.gcd-table td:first-child,.gcd-table th:first-child{width:2.5rem;color:var(--text-muted-color)}
.gcd-table td:last-child,.gcd-table th:last-child{text-align:right;width:3.5rem}
.gcd-empty{color:var(--text-muted-color);font-size:.85rem}
.gcd-more{margin-top:1.2rem}
.gcd-more summary{cursor:pointer;font-weight:600}
.gcd-more iframe{width:100%;height:75vh;border:1px solid var(--main-border-color);border-radius:.8rem;margin:.8rem 0 .4rem;background:#fff}
@media (max-width:768px){.gcd-cards{grid-template-columns:repeat(2,minmax(0,1fr))}.gcd-grid{grid-template-columns:minmax(0,1fr)}}
</style>

<script>
(function () {
  const BASE = 'https://jangconan.goatcounter.com/counter/';
  const POSTS = [
    {% for post in site.posts %}{ title: {{ post.title | jsonify }}, url: {{ post.url | jsonify }} },
    {% endfor %}
  ];
  const nf = new Intl.NumberFormat('ko-KR');
  const num = (v) => Number(String(v || '0').replace(/[^0-9]/g, '')) || 0;
  const iso = (d) => d.toISOString().slice(0, 10);

  async function count(path, query) {
    const name = path === 'TOTAL' ? 'TOTAL' : encodeURIComponent(path);
    try {
      const res = await fetch(BASE + name + '.json' + (query ? '?' + query : ''));
      if (!res.ok) return { count: 0, unique: 0 };
      const j = await res.json();
      return { count: num(j.count), unique: num(j.count_unique) };
    } catch (e) {
      return { count: 0, unique: 0 };
    }
  }

  function drawDaily(days) {
    const w = 640, h = 200, pl = 28, pr = 18, pt = 10, pb = 24;
    const max = Math.max(4, ...days.map((d) => d.v));
    const step = (w - pl - pr) / Math.max(1, days.length - 1);
    const x = (i) => pl + i * step;
    const y = (v) => pt + (h - pt - pb) * (1 - v / max);
    const pts = days.map((d, i) => x(i) + ',' + y(d.v)).join(' ');
    let grid = '';
    for (let k = 0; k <= 4; k++) {
      const v = Math.round((max * k) / 4), yy = y(v);
      grid += `<line x1="${pl}" x2="${w - pr}" y1="${yy}" y2="${yy}" stroke="currentColor" stroke-opacity=".12"/><text x="${pl - 6}" y="${yy + 3}" text-anchor="end">${v}</text>`;
    }
    const every = Math.ceil(days.length / 7);
    const labels = days.map((d, i) => (i % every === 0 || i === days.length - 1)
      ? `<text x="${x(i)}" y="${h - 6}" text-anchor="middle">${d.label}</text>` : '').join('');
    const dots = days.map((d, i) => `<circle cx="${x(i)}" cy="${y(d.v)}" r="2.6" fill="var(--gcd-accent)"><title>${d.label} · ${d.v}회</title></circle>`).join('');
    document.getElementById('gcd-daily').innerHTML =
      `<svg viewBox="0 0 ${w} ${h}" role="img" aria-label="일별 조회수 그래프">
        <defs><linearGradient id="gcdg" x1="0" y1="0" x2="0" y2="1"><stop offset="0" stop-color="#7c6cf2" stop-opacity=".35"/><stop offset="1" stop-color="#7c6cf2" stop-opacity="0"/></linearGradient></defs>
        ${grid}
        <polygon points="${pl},${y(0)} ${pts} ${x(days.length - 1)},${y(0)}" fill="url(#gcdg)"/>
        <polyline points="${pts}" fill="none" stroke="var(--gcd-accent)" stroke-width="2" stroke-linejoin="round"/>
        ${dots}${labels}</svg>`;
  }

  async function loadDaily(n) {
    document.getElementById('gcd-range-label').textContent = '최근 ' + n + '일';
    const today = new Date();
    const list = [];
    for (let i = n - 1; i >= 0; i--) {
      const s = new Date(Date.UTC(today.getUTCFullYear(), today.getUTCMonth(), today.getUTCDate() - i));
      const e = new Date(s.getTime() + 86400000);
      list.push({ s, e });
    }
    const vals = await Promise.all(list.map((d) => count('TOTAL', 'start=' + iso(d.s) + '&end=' + iso(d.e))));
    const days = list.map((d, i) => ({ label: (d.s.getUTCMonth() + 1) + '/' + d.s.getUTCDate(), v: vals[i].count }));
    document.getElementById('gcd-range-total').textContent = nf.format(days.reduce((a, d) => a + d.v, 0));
    drawDaily(days);
  }

  async function loadPosts() {
    const rows = await Promise.all(POSTS.map(async (p) => ({ ...p, v: (await count(p.url)).count })));
    rows.sort((a, b) => b.v - a.v);
    const esc = (s) => s.replace(/[&<>"]/g, (c) => ({ '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;' }[c]));
    const top = rows.slice(0, 5), max = Math.max(1, top[0] ? top[0].v : 1);
    document.getElementById('gcd-bars').innerHTML = top.map((r) =>
      `<div class="gcd-bar"><div class="gcd-bar-top"><a href="${r.url}">${esc(r.title)}</a><span>${nf.format(r.v)}</span></div>
       <div class="gcd-bar-track"><div class="gcd-bar-fill" style="width:${(r.v / max) * 100}%"></div></div></div>`).join('');
    document.getElementById('gcd-rows').innerHTML = rows.map((r, i) =>
      `<tr><td>${i + 1}</td><td><a href="${r.url}">${esc(r.title)}</a></td><td>${nf.format(r.v)}</td></tr>`).join('');
  }

  async function init() {
    const total = await count('TOTAL');
    document.getElementById('gcd-total').textContent = nf.format(total.count);
    document.getElementById('gcd-unique').textContent = nf.format(total.unique);
    loadDaily(30);
    loadPosts();
    document.querySelectorAll('.gcd-range button').forEach((b) => b.addEventListener('click', () => {
      document.querySelectorAll('.gcd-range button').forEach((o) => o.classList.toggle('on', o === b));
      loadDaily(Number(b.dataset.days));
    }));
    const more = document.querySelector('.gcd-more');
    more.addEventListener('toggle', () => {
      const f = more.querySelector('iframe');
      if (more.open && !f.src) f.src = f.dataset.src;
    });
  }
  init();
})();
</script>

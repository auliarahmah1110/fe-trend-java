<!DOCTYPE html>
<html lang="id" data-theme="dark">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>FE Trend per Region - JAVA YTD 2026</title>
  <style>
    :root {
      --bg: #0b0d10;
      --surface: #12151b;
      --surface-2: #171b22;
      --border: #252b36;
      --text: #f3f5f8;
      --muted: #98a2b3;
      --west: #2b86ff;
      --central: #eb6a2b;
      --east: #00b074;
      --ok: #22c55e;
      --warn: #f28b50;
      --grid: rgba(255, 255, 255, 0.07);
      --target-line: #e5e7eb;
      --tooltip-bg: #1c212b;
    }

    [data-theme="light"] {
      --bg: #f4f6f9;
      --surface: #ffffff;
      --surface-2: #f8fafc;
      --border: #e2e8f0;
      --text: #0f172a;
      --muted: #64748b;
      --warn: #d95d16;
      --grid: rgba(15, 23, 42, 0.08);
      --target-line: #334155;
      --tooltip-bg: #ffffff;
    }

    * { box-sizing: border-box; }
    body {
      margin: 0;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Inter, sans-serif;
      background: var(--bg);
      color: var(--text);
      line-height: 1.45;
      padding: 24px 16px 40px;
      transition: background 0.2s ease, color 0.2s ease;
    }

    .container {
      max-width: 1100px;
      margin: 0 auto;
    }

    .eyebrow {
      font-size: 11px;
      letter-spacing: 0.08em;
      text-transform: uppercase;
      color: var(--muted);
      margin-bottom: 4px;
    }

    h1 {
      font-size: 26px;
      margin: 0 0 4px;
      font-weight: 700;
    }

    .subtitle {
      margin: 0 0 18px;
      color: var(--muted);
      font-size: 13px;
    }

    .toolbar {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 12px;
      margin-bottom: 18px;
      flex-wrap: wrap;
    }

    .tabs {
      display: inline-flex;
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 4px;
      gap: 4px;
    }

    .tab-btn {
      border: 0;
      background: transparent;
      color: var(--muted);
      padding: 7px 14px;
      border-radius: 7px;
      font-size: 13px;
      font-weight: 600;
      cursor: pointer;
      transition: background 0.15s ease, color 0.15s ease;
    }

    .tab-btn:hover { color: var(--text); }

    .tab-btn.active {
      background: var(--text);
      color: var(--bg);
    }

    .theme-btn {
      background: var(--surface);
      color: var(--text);
      border: 1px solid var(--border);
      border-radius: 9px;
      padding: 8px 14px;
      font-size: 13px;
      font-weight: 500;
      cursor: pointer;
    }

    .theme-btn:hover {
      border-color: var(--muted);
    }

    .kpi-grid {
      display: grid;
      grid-template-columns: repeat(3, minmax(0, 1fr));
      gap: 14px;
      margin-bottom: 16px;
    }

    .card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 18px 20px;
      margin-bottom: 16px;
    }

    .kpi-card {
      margin-bottom: 0;
    }

    .kpi-label {
      display: flex;
      align-items: center;
      gap: 8px;
      font-size: 12px;
      color: var(--muted);
      margin-bottom: 10px;
    }

    .dot {
      width: 9px;
      height: 9px;
      border-radius: 3px;
      display: inline-block;
      flex-shrink: 0;
    }
    .dot.west { background: var(--west); }
    .dot.central { background: var(--central); }
    .dot.east { background: var(--east); }

    .kpi-value {
      font-size: 31px;
      font-weight: 700;
      letter-spacing: -0.02em;
      margin-bottom: 6px;
    }

    .kpi-meta {
      font-size: 12px;
      color: var(--muted);
      margin-bottom: 12px;
    }

    .kpi-status {
      font-size: 12px;
      font-weight: 500;
      display: flex;
      align-items: center;
      gap: 6px;
      color: var(--text);
    }

    .status-icon {
      width: 15px;
      height: 15px;
      border-radius: 50%;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      font-size: 10px;
      font-weight: 800;
      flex-shrink: 0;
    }
    .status-icon.below { background: var(--warn); color: #0b0d10; }
    .status-icon.above { background: var(--ok); color: #0b0d10; }

    .card-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 12px;
      flex-wrap: wrap;
      margin-bottom: 12px;
    }

    .card-title {
      font-size: 15px;
      font-weight: 700;
      margin: 0;
    }

    .card-sub {
      font-size: 12px;
      color: var(--muted);
      margin: 4px 0 0;
    }

    .legend {
      display: flex;
      align-items: center;
      gap: 14px;
      font-size: 12px;
      color: var(--muted);
      flex-wrap: wrap;
    }

    .legend-item {
      display: inline-flex;
      align-items: center;
      gap: 6px;
    }

    .target-swatch {
      width: 16px;
      height: 2px;
      background: var(--target-line);
      display: inline-block;
    }

    .chart-wrap {
      width: 100%;
      overflow-x: auto;
      position: relative;
    }

    .chart-tooltip {
      position: fixed;
      pointer-events: none;
      background: var(--tooltip-bg);
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 10px 12px;
      font-size: 12px;
      box-shadow: 0 10px 25px rgba(0, 0, 0, 0.35);
      z-index: 50;
      display: none;
      min-width: 165px;
    }

    .tt-title {
      font-weight: 700;
      margin-bottom: 6px;
      border-bottom: 1px solid var(--border);
      padding-bottom: 4px;
    }

    .tt-row {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 14px;
      margin: 3px 0;
    }

    .tt-left {
      display: flex;
      align-items: center;
      gap: 6px;
      color: var(--muted);
    }

    .bar-group-hover {
      fill: transparent;
      cursor: pointer;
    }
    .bar-group-hover:hover {
      fill: var(--grid);
    }

    .table-wrap {
      overflow-x: auto;
      margin-top: 12px;
    }

    table {
      width: 100%;
      border-collapse: collapse;
      font-size: 12.5px;
      white-space: nowrap;
    }

    th, td {
      padding: 10px 8px;
      text-align: right;
      border-bottom: 1px solid var(--border);
    }

    th {
      color: var(--muted);
      font-weight: 500;
    }

    th:first-child, td:first-child {
      text-align: left;
      padding-left: 4px;
    }

    td.avg-col, th.avg-col {
      background: var(--surface-2);
      font-weight: 700;
      padding-right: 12px;
      padding-left: 12px;
    }

    td.hit {
      color: var(--ok);
      font-weight: 600;
    }

    .summary-row-active {
      background: var(--surface-2);
    }

    .footer-note {
      font-size: 11.5px;
      color: var(--muted);
      margin-top: 8px;
    }

    @media (max-width: 820px) {
      .kpi-grid { grid-template-columns: 1fr; }
    }
  </style>
</head>
<body>
  <div class="container">
    <div class="eyebrow">JAVA · YTD 2026</div>
    <h1>FE Trend per Region</h1>
    <p class="subtitle">Capaian FE bulanan West, Central, dan East dibandingkan target.</p>

    <div class="toolbar">
      <div class="tabs" role="tablist">
        <button class="tab-btn active" data-seg="All">All</button>
        <button class="tab-btn" data-seg="Internal">Internal</button>
        <button class="tab-btn" data-seg="External">External</button>
      </div>
      <button class="theme-btn" id="themeBtn">Mode terang</button>
    </div>

    <div class="kpi-grid" id="kpiGrid"></div>

    <div class="card">
      <div class="card-header">
        <h2 class="card-title" id="chartTitle">FE ALL JAVA YTD 2026</h2>
        <div class="legend" id="chartLegend"></div>
      </div>
      <div class="chart-wrap" id="chartWrap"></div>
    </div>

    <div class="card">
      <div>
        <h2 class="card-title" id="monthlyTableTitle">Data bulanan · FE ALL JAVA YTD 2026</h2>
        <p class="card-sub">Nilai yang mencapai target ditandai ✓. Rata-rata dihitung dari bulan yang sudah ada datanya.</p>
      </div>
      <div class="table-wrap" id="monthlyTableWrap"></div>
    </div>

    <div class="card">
      <div>
        <h2 class="card-title">Rata-rata YTD semua segmen</h2>
        <p class="card-sub">Perbandingan cepat antar segmen dan region.</p>
      </div>
      <div class="table-wrap" id="summaryTableWrap"></div>
    </div>

    <div class="footer-note">Sumber: FE TREN.xlsx (data 2026, Jan–Nov). Desember belum ada data.</div>
  </div>

  <div class="chart-tooltip" id="tooltip"></div>

  <script>
    const MONTHS = ["Jan", "Feb", "Mar", "Apr", "Mei", "Jun", "Jul", "Agu", "Sep", "Okt", "Nov", "Des"];

    const SEGMENTS = {
      All: {
        chartTitle: "FE ALL JAVA YTD 2026",
        target: 60.00,
        ytd: { West: 50.15, Central: 51.69, East: 59.67 },
        monthly: {
          West:    [47.01, 48.13, 45.52, 48.49, 45.58, 43.93, 47.62, 56.24, 56.90, 54.09, 58.15, null],
          Central: [46.72, 48.63, 49.85, 52.35, 50.58, 49.65, 52.03, 53.87, 54.34, 55.94, 54.62, null],
          East:    [56.68, 59.51, 56.37, 59.14, 61.23, 62.46, 58.61, 61.15, 61.14, 60.81, 59.24, null]
        }
      },
      Internal: {
        chartTitle: "FE INTERNAL ALL JAVA YTD 2026",
        target: 70.00,
        ytd: { West: 55.87, Central: 58.49, East: 62.38 },
        monthly: {
          West:    [52.22, 52.52, 58.14, 56.05, 55.06, 44.18, 51.73, 60.53, 63.26, 57.15, 63.69, null],
          Central: [50.10, 51.50, 60.39, 61.13, 57.00, 55.03, 59.38, 62.78, 58.28, 64.76, 63.02, null],
          East:    [53.86, 54.31, 62.97, 58.96, 59.88, 68.96, 65.66, 59.68, 63.93, 68.03, 69.94, null]
        }
      },
      External: {
        chartTitle: "FE EXTERNAL ALL JAVA YTD 2026",
        target: 60.00,
        ytd: { West: 49.59, Central: 50.05, East: 59.49 },
        monthly: {
          West:    [46.76, 47.58, 45.17, 47.56, 43.70, 43.90, 47.27, 55.85, 56.33, 53.81, 57.60, null],
          Central: [45.94, 47.81, 47.97, 50.16, 49.21, 48.29, 50.28, 51.94, 53.08, 53.39, 52.45, null],
          East:    [57.00, 60.10, 55.88, 59.16, 61.31, 62.16, 58.00, 61.28, 60.85, 60.19, 58.43, null]
        }
      }
    };

    let currentSeg = "All";
    const fmt = (v) => v == null ? "—" : v.toFixed(2).replace(".", ",") + "%";
    const fmtPP = (v) => (v >= 0 ? "+" : "−") + Math.abs(v).toFixed(2).replace(".", ",") + " pp";

    function renderKPIs(seg) {
      const data = SEGMENTS[seg];
      const regions = [
        { key: "West", cls: "west" },
        { key: "Central", cls: "central" },
        { key: "East", cls: "east" }
      ];

      document.getElementById("kpiGrid").innerHTML = regions.map(r => {
        const ytd = data.ytd[r.key];
        const diffTarget = ytd - data.target;
        const arr = data.monthly[r.key];
        const nov = arr[10];
        const okt = arr[9];
        const novInfo = `Nov: ${fmt(nov)} (${fmtPP(nov - okt)} vs Okt)`;
        const isHit = diffTarget >= 0;

        return `
          <div class="card kpi-card">
            <div class="kpi-label"><span class="dot ${r.cls}"></span>${r.key} - rata-rata YTD</div>
            <div class="kpi-value">${fmt(ytd)}</div>
            <div class="kpi-meta">${novInfo}</div>
            <div class="kpi-status">
              <span class="status-icon ${isHit ? "above" : "below"}">${isHit ? "✓" : "!"}</span>
              <span>${isHit ? "Di atas" : "Di bawah"} target ${fmt(data.target)} (${fmtPP(diffTarget)})</span>
            </div>
          </div>
        `;
      }).join("");
    }

    function renderChart(seg) {
      const data = SEGMENTS[seg];
      document.getElementById("chartTitle").textContent = data.chartTitle;
      document.getElementById("chartLegend").innerHTML = `
        <span class="legend-item"><span class="dot west"></span>West</span>
        <span class="legend-item"><span class="dot central"></span>Central</span>
        <span class="legend-item"><span class="dot east"></span>East</span>
        <span class="legend-item"><span class="target-swatch"></span>Target ${fmt(data.target)}</span>
      `;

      const wrap = document.getElementById("chartWrap");
      const W = 980, H = 295;
      const pad = { top: 20, right: 64, bottom: 32, left: 42 };
      const cw = W - pad.left - pad.right;
      const ch = H - pad.top - pad.bottom;
      const maxY = 75;
      const yPos = (val) => pad.top + ch - (val / maxY) * ch;

      const cats = [...MONTHS, "Rata-rata"];
      const groupW = cw / cats.length;
      const barW = 14;
      const gap = 3;

      let svg = `<svg viewBox="0 0 ${W} ${H}" width="100%" style="min-width:700px;display:block">`;

      // Grid horizontal
      [0, 15, 30, 45, 60, 75].forEach(tick => {
        const y = yPos(tick);
        svg += `<line x1="${pad.left}" y1="${y}" x2="${W - pad.right}" y2="${y}" stroke="var(--grid)" stroke-width="1"/>`;
        svg += `<text x="${pad.left - 8}" y="${y + 4}" text-anchor="end" fill="var(--muted)" font-size="11">${tick}%</text>`;
      });

      const series = [
        { key: "West", color: "var(--west)" },
        { key: "Central", color: "var(--central)" },
        { key: "East", color: "var(--east)" }
      ];

      cats.forEach((label, idx) => {
        const gx = pad.left + idx * groupW;
        const cx = gx + groupW / 2;
        const startX = cx - (3 * barW + 2 * gap) / 2;

        if (idx === 12) {
          svg += `<line x1="${gx}" y1="${pad.top}" x2="${gx}" y2="${pad.top + ch}" stroke="var(--grid)" stroke-width="1"/>`;
        }

        // Hover zone
        svg += `<rect class="bar-group-hover" data-idx="${idx}" x="${gx + 2}" y="${pad.top}" width="${groupW - 4}" height="${ch}" rx="6"/>`;

        let hasAny = false;
        series.forEach((s, sIdx) => {
          const val = idx < 12 ? data.monthly[s.key][idx] : data.ytd[s.key];
          if (val != null) {
            hasAny = true;
            const x = startX + sIdx * (barW + gap);
            const y = yPos(val);
            const h = pad.top + ch - y;
            svg += `<rect x="${x}" y="${y}" width="${barW}" height="${h}" rx="3" fill="${s.color}" pointer-events="none"/>`;
          }
        });

        if (!hasAny) {
          svg += `<text x="${cx}" y="${pad.top + ch - 8}" text-anchor="middle" fill="var(--muted)" font-size="11" pointer-events="none">-</text>`;
        }

        svg += `<text x="${cx}" y="${H - 10}" text-anchor="middle" fill="var(--muted)" font-size="11" pointer-events="none">${label}</text>`;
      });

      // Target line
      const ty = yPos(data.target);
      svg += `<line x1="${pad.left}" y1="${ty}" x2="${W - pad.right}" y2="${ty}" stroke="var(--target-line)" stroke-width="2" pointer-events="none"/>`;
      svg += `<text x="${W - pad.right + 6}" y="${ty + 3}" fill="var(--text)" font-size="11" font-weight="700">Target</text>`;
      svg += `<text x="${W - pad.right + 6}" y="${ty + 17}" fill="var(--muted)" font-size="11">${Math.round(data.target)}%</text>`;

      svg += `</svg>`;
      wrap.innerHTML = svg;

      // Tooltip events
      const tooltip = document.getElementById("tooltip");
      wrap.querySelectorAll(".bar-group-hover").forEach(el => {
        el.addEventListener("mousemove", (e) => {
          const idx = Number(el.dataset.idx);
          const label = cats[idx];
          const wVal = idx < 12 ? data.monthly.West[idx] : data.ytd.West;
          const cVal = idx < 12 ? data.monthly.Central[idx] : data.ytd.Central;
          const eVal = idx < 12 ? data.monthly.East[idx] : data.ytd.East;

          tooltip.innerHTML = `
            <div class="tt-title">${label} (${seg})</div>
            <div class="tt-row"><span class="tt-left"><span class="dot west"></span>West</span><strong>${fmt(wVal)}</strong></div>
            <div class="tt-row"><span class="tt-left"><span class="dot central"></span>Central</span><strong>${fmt(cVal)}</strong></div>
            <div class="tt-row"><span class="tt-left"><span class="dot east"></span>East</span><strong>${fmt(eVal)}</strong></div>
            <div class="tt-row" style="margin-top:5px;border-top:1px solid var(--border);padding-top:4px;">
              <span class="tt-left">Target</span><span>${fmt(data.target)}</span>
            </div>
          `;
          tooltip.style.display = "block";
          const x = Math.min(window.innerWidth - 190, e.clientX + 14);
          const y = Math.max(12, e.clientY - 24);
          tooltip.style.left = x + "px";
          tooltip.style.top = y + "px";
        });
        el.addEventListener("mouseleave", () => {
          tooltip.style.display = "none";
        });
      });
    }

    function renderMonthlyTable(seg) {
      const data = SEGMENTS[seg];
      document.getElementById("monthlyTableTitle").textContent = `Data bulanan · ${data.chartTitle}`;
      const wrap = document.getElementById("monthlyTableWrap");

      const rows = [
        { key: "West", cls: "west" },
        { key: "Central", cls: "central" },
        { key: "East", cls: "east" }
      ];

      let html = `<table><thead><tr><th>Region</th>`;
      MONTHS.forEach(m => html += `<th>${m}</th>`);
      html += `<th class="avg-col">Rata-rata</th></tr></thead><tbody>`;

      rows.forEach(r => {
        html += `<tr><td><span class="dot ${r.cls}" style="margin-right:8px"></span>${r.key}</td>`;
        data.monthly[r.key].forEach(val => {
          const hit = val != null && val >= data.target;
          html += `<td class="${hit ? "hit" : ""}">${fmt(val)}${hit ? " ✓" : ""}</td>`;
        });
        const avgHit = data.ytd[r.key] >= data.target;
        html += `<td class="avg-col ${avgHit ? "hit" : ""}">${fmt(data.ytd[r.key])}${avgHit ? " ✓" : ""}</td></tr>`;
      });

      html += `<tr><td style="color:var(--muted)">Target</td>`;
      MONTHS.forEach(() => html += `<td style="color:var(--muted)">${fmt(data.target)}</td>`);
      html += `<td class="avg-col">${fmt(data.target)}</td></tr>`;

      html += `</tbody></table>`;
      wrap.innerHTML = html;
    }

    function renderSummaryTable() {
      let html = `<table><thead><tr><th>Segmen</th><th>West</th><th>Central</th><th>East</th><th>Target</th></tr></thead><tbody>`;
      ["All", "Internal", "External"].forEach(seg => {
        const d = SEGMENTS[seg];
        html += `<tr class="${seg === currentSeg ? "summary-row-active" : ""}">
          <td><strong>${seg}</strong></td>
          <td>${fmt(d.ytd.West)}</td>
          <td>${fmt(d.ytd.Central)}</td>
          <td>${fmt(d.ytd.East)}</td>
          <td>${fmt(d.target)}</td>
        </tr>`;
      });
      html += `</tbody></table>`;
      document.getElementById("summaryTableWrap").innerHTML = html;
    }

    function renderAll() {
      renderKPIs(currentSeg);
      renderChart(currentSeg);
      renderMonthlyTable(currentSeg);
      renderSummaryTable();
    }

    document.querySelectorAll(".tab-btn").forEach(btn => {
      btn.addEventListener("click", () => {
        document.querySelectorAll(".tab-btn").forEach(b => b.classList.remove("active"));
        btn.classList.add("active");
        currentSeg = btn.dataset.seg;
        renderAll();
      });
    });

    const themeBtn = document.getElementById("themeBtn");
    themeBtn.addEventListener("click", () => {
      const root = document.documentElement;
      const isDark = root.getAttribute("data-theme") === "dark";
      root.setAttribute("data-theme", isDark ? "light" : "dark");
      themeBtn.textContent = isDark ? "Mode gelap" : "Mode terang";
    });

    renderAll();
  </script>
</body>
</html>

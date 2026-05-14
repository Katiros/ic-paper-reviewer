# HTML Report Template

Use this reference when generating the default IC paper review report. Create a complete `.html` file with inline CSS and semantic sections. Do not require external assets.

## Structure

Use these top-level sections:

1. Header: paper title, authors if known, venue/year if known, reviewed date, domain tags.
2. Executive verdict: 2-4 sentence conclusion and a reliability badge.
3. Quick read: compact grid for problem, method/circuit, implementation, key results, and baseline.
4. Innovation assessment: table of innovation point, category, strength, evidence, and notes.
5. Evidence and fairness audit: bullets or table covering simulation/measurement, PVT, layout parasitics, comparison fairness, and missing data.
6. Potential problems: table of issue, severity, why it matters, and suggested check.
7. Conclusion reliability: explain whether the conclusion is strongly supported, partially supported, weakly supported, or unsupported.
8. Engineering lessons: reusable design, verification, layout, measurement, and productization lessons.
9. Follow-up checklist: missing information and suggested next reading or experiments.

## Visual Style

- Use a clean technical-report layout with max-width around 1120px.
- Use a light background, dark text, clear table borders, and restrained accent colors.
- Use badges for severity and reliability labels.
- Keep tables readable on narrow screens with `overflow-x: auto`.
- Avoid decorative images, gradients, or scripts.

## Minimal Skeleton

```html
<!doctype html>
<html lang="zh-CN">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>IC Paper Review</title>
  <style>
    :root {
      --bg: #f6f7f9;
      --panel: #ffffff;
      --text: #1f2933;
      --muted: #5f6b7a;
      --line: #d8dee8;
      --accent: #1769aa;
      --good: #1f7a4d;
      --warn: #9a5b00;
      --bad: #a43838;
    }
    * { box-sizing: border-box; }
    body {
      margin: 0;
      background: var(--bg);
      color: var(--text);
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Arial, sans-serif;
      line-height: 1.58;
    }
    main { max-width: 1120px; margin: 0 auto; padding: 32px 20px 56px; }
    header, section {
      background: var(--panel);
      border: 1px solid var(--line);
      border-radius: 8px;
      padding: 22px;
      margin-bottom: 16px;
    }
    h1, h2, h3 { margin: 0 0 12px; line-height: 1.25; }
    h1 { font-size: 28px; }
    h2 { font-size: 20px; color: var(--accent); }
    p { margin: 0 0 10px; }
    .meta, .muted { color: var(--muted); }
    .tags { display: flex; flex-wrap: wrap; gap: 8px; margin-top: 12px; }
    .tag, .badge {
      display: inline-block;
      border: 1px solid var(--line);
      border-radius: 999px;
      padding: 3px 9px;
      font-size: 13px;
      background: #f8fafc;
    }
    .badge.good { color: var(--good); border-color: #9bd3b5; background: #eefaf3; }
    .badge.warn { color: var(--warn); border-color: #e5c37b; background: #fff7e6; }
    .badge.bad { color: var(--bad); border-color: #e3a5a5; background: #fff1f1; }
    .grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(210px, 1fr));
      gap: 12px;
    }
    .tile {
      border: 1px solid var(--line);
      border-radius: 6px;
      padding: 12px;
      background: #fbfcfe;
    }
    .tile strong { display: block; margin-bottom: 6px; }
    .table-wrap { overflow-x: auto; }
    table { width: 100%; border-collapse: collapse; min-width: 720px; }
    th, td { border: 1px solid var(--line); padding: 9px 10px; vertical-align: top; }
    th { background: #eef3f8; text-align: left; }
    ul { margin: 8px 0 0 20px; padding: 0; }
  </style>
</head>
<body>
  <main>
    <header>
      <h1><!-- Paper title --></h1>
      <p class="meta"><!-- Authors, venue, year, review date --></p>
      <div class="tags"><span class="tag">Analog</span><span class="tag">Measured silicon</span></div>
    </header>

    <section>
      <h2>核心结论</h2>
      <p><span class="badge warn">Partially supported</span></p>
      <p><!-- Executive verdict --></p>
    </section>

    <section>
      <h2>论文速读</h2>
      <div class="grid">
        <div class="tile"><strong>研究问题</strong><p><!-- ... --></p></div>
        <div class="tile"><strong>方法/电路</strong><p><!-- ... --></p></div>
        <div class="tile"><strong>工艺与实现</strong><p><!-- ... --></p></div>
        <div class="tile"><strong>关键结果</strong><p><!-- ... --></p></div>
        <div class="tile"><strong>对标对象</strong><p><!-- ... --></p></div>
      </div>
    </section>

    <section>
      <h2>创新点判断</h2>
      <div class="table-wrap">
        <table>
          <thead><tr><th>创新点</th><th>类型</th><th>强度</th><th>依据</th><th>备注</th></tr></thead>
          <tbody><!-- rows --></tbody>
        </table>
      </div>
    </section>

    <section>
      <h2>可能存在的问题</h2>
      <div class="table-wrap">
        <table>
          <thead><tr><th>问题</th><th>严重度</th><th>为什么重要</th><th>建议核查</th></tr></thead>
          <tbody><!-- rows --></tbody>
        </table>
      </div>
    </section>

    <section>
      <h2>结论可靠性</h2>
      <p><!-- Reliability analysis --></p>
    </section>

    <section>
      <h2>工程借鉴意义</h2>
      <ul><!-- lessons --></ul>
    </section>

    <section>
      <h2>需要进一步确认的信息</h2>
      <ul><!-- follow-up checks --></ul>
    </section>
  </main>
</body>
</html>
```

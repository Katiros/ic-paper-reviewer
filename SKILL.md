---
name: ic-paper-reviewer
description: Read, summarize, and critically review integrated circuit and semiconductor circuit research papers, including analog, RF/mmWave, mixed-signal, digital, memory, power management, EDA, packaging, and silicon measurement papers. Use when Codex needs to automatically read IC papers or assess technical novelty, possible flaws, experimental validity, conclusion reliability, reproducibility, engineering lessons, or generate an HTML review report from circuit research articles, theses, preprints, PDFs, or manuscript drafts.
---

# IC Paper Reviewer

Use this skill to read integrated circuit papers like a technical reviewer and engineering scout. Produce a balanced assessment that separates what the paper proves from what it merely suggests.

## Intake

1. Identify the paper type: conference/journal/preprint/thesis/patent-like manuscript, plus domain such as analog, RF/mmWave, mixed-signal, digital, memory, PMIC, sensor interface, packaging, process/device, or EDA.
2. Extract the claimed target problem, key constraints, process node, supply voltage, area, frequency/bandwidth, power, performance metrics, test conditions, and comparison baseline.
3. If the user provides a PDF or source file, inspect figures, tables, captions, equations, measurement setup, and appendices. Do not rely only on the abstract or conclusion.
4. If critical information is missing, state the gap explicitly and continue with provisional judgments.

## Review Workflow

1. **One-paragraph technical summary**: Explain the problem, proposed circuit/method, and demonstrated result in plain technical language.
2. **Contribution map**: List each claimed contribution and classify it as architecture, circuit topology, device/process use, calibration/control algorithm, measurement method, implementation integration, or application/system insight.
3. **Novelty assessment**: For each contribution, judge whether it appears incremental, meaningful, or potentially strong. Compare against the paper's own cited prior art first; if current literature is needed and the user asks for it, browse or search primary sources.
4. **Evidence audit**: Check whether simulations, silicon measurements, ablations, PVT/Monte Carlo, mismatch, layout parasitics, noise, stability, linearity, efficiency, BER/jitter/phase noise, thermal, aging, yield, or corner analyses support the claims.
5. **Fair comparison check**: Verify whether FoM, normalization, process scaling, supply, area inclusion, pads/buffers, test fixtures, operating point, and workload are comparable to cited work.
6. **Problem/risk review**: Identify likely technical weaknesses, hidden assumptions, missing experiments, overclaims, implementation risks, and reproducibility issues.
7. **Conclusion reliability**: Decide whether the conclusion is strongly supported, partially supported, weakly supported, or unsupported. Tie this judgment to concrete evidence.
8. **Engineering lessons**: Extract design patterns, trade-offs, verification tactics, measurement practices, and failure modes that a practicing IC engineer can reuse.

## Default Deliverable: HTML Report

When the user asks for a paper review and gives a paper/PDF/text, create a self-contained HTML report by default unless they explicitly ask for Markdown, plain text, JSON, or another format.

Use `references/html-report-template.md` for the recommended page structure and visual style. The report should be easy to open locally in a browser and should not require external CSS, JavaScript, fonts, or network assets.

Temporary extraction files, OCR output, intermediate `.txt` dumps, screenshots, or scratch artifacts must not be left in the user's working directory unless the user explicitly asks to keep them. Prefer system temp locations or a clearly named temporary subfolder, and delete intermediate files after the final HTML report is created and verified. Only the final report file should remain by default.

Recommended filename:

- Use `<paper-short-title>-ic-review.html` when the title is known.
- Use `ic-paper-review.html` when the title is unknown.

The HTML report must include:

- title, paper metadata, and review date;
- a concise executive conclusion;
- quick-read summary of problem, method/circuit, implementation, key results, and baselines;
- innovation table with type, strength, evidence, and notes;
- problem/risk table with severity, importance, and suggested checks;
- conclusion reliability label: `Strongly supported`, `Partially supported`, `Weakly supported`, or `Unsupported`;
- engineering lessons that can guide real IC design or verification work;
- missing information and follow-up checks.

Use Chinese by default when the user asks in Chinese. Keep standard circuit terms and metric names in English when that is clearer, such as FoM, SNDR, ENOB, PVT, Monte Carlo, phase noise, jitter, PSRR, CMRR, BER, EVM, DNL, INL, and IR drop.

## Markdown Fallback

If the user explicitly wants Markdown or the task does not require writing a file, use this structure:

```markdown
**核心结论**
<2-4 sentences on what the paper really achieved and how trustworthy it is.>

**论文速读**
- 研究问题:
- 方法/电路:
- 工艺与实现:
- 关键结果:
- 对标对象:

**创新点判断**
| 创新点 | 类型 | 强度 | 依据 | 备注 |
|---|---|---|---|---|

**可能存在的问题**
| 问题 | 严重度 | 为什么重要 | 建议核查 |
|---|---|---|---|

**结论可靠性**
<Strongly supported / Partially supported / Weakly supported / Unsupported, with concise reasons.>

**工程借鉴意义**
- <Reusable lesson>
- <Reusable lesson>

**需要进一步确认的信息**
- <Missing data or literature check>
```

## IC-Specific Checks

Read `references/ic-review-checklist.md` when doing a detailed review, reviewing a draft for publication readiness, or judging whether conclusions are reliable. Use it as a checklist, not as a rigid template.

## Judgment Rules

- Separate measured silicon results, post-layout simulation, schematic simulation, analytical derivation, and qualitative claims.
- Treat best-case single-point results as weak evidence unless supported by corners, variation, or representative workloads.
- Be skeptical of FoM wins that depend on omitted blocks, narrow operating ranges, unreported area, unrealistic loads, or inconsistent normalization.
- Do not claim a paper is novel merely because the authors say so. Anchor novelty to a specific mechanism and comparison.
- When external literature comparison is required, prefer primary sources: the cited papers, ISSCC/VLSI/CICC/JSSC/TCAS/TMTT papers, IEEE/ACM pages, arXiv preprints, or official datasheets.
- If browsing is unavailable or not requested, state that novelty is judged against the paper's cited baseline and internal evidence only.
- When generating HTML, escape paper text and user-provided strings before inserting them into the page.
- Before finishing, remove temporary extraction/cache files generated during the review unless the user explicitly requested them.

## Tone

Be precise, fair, and useful. Avoid dismissive language. Highlight what is valuable even when the paper has weaknesses.

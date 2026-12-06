# HTML Report Output

Use this when generating a full DD report. Default to a single standalone `.html` file unless Noah asks for Markdown, DOCX, PDF, or a slide deck.

## Content Requirements

The HTML report must include:

1. cover/hero with project name, target, date, deal type, report nature, and confidentiality/internal-use note;
2. executive judgment with recommendation, thesis, upside, risk, and required actions;
3. material boundary and evidence limitation;
4. basic-information section with entity facts, history, cap table/governance, transaction facts, product/team/finance basics;
5. analytical sections from `report-structure.md`;
6. evidence-aware tables: status, source, gap, deal implication;
7. red-flag register with P0/P1/P2 severity and required action;
8. prioritized data request list;
9. post-investment or closing action plan;
10. footer stating date cutoff, scope, limitations, and specialist-verification boundary.

## Layout Rules

- Use valid standalone HTML with inline CSS.
- Prefer sober internal-report styling over marketing visuals.
- Use clear section IDs and a clickable table of contents (long scroll reports only).
- Use tables for factual material, cap tables, transaction terms, red flags, and data requests.
- For mobile, allow wide diligence tables to scroll horizontally within sections instead of compressing columns into unreadability.
- Avoid decorative clutter. The report should feel like an investment committee document, not a landing page.

## House Style（版式与呈现硬标准 → 统一由 html-report-style skill 维护）

字体层级（公文体：方正小标宋/黑体/楷体/仿宋_GB2312，正文恒21px）、浅底深色配色（禁黑底白字）、双版式（版式A纵向文档版／版式B横版A4幻灯版）、每页容量纪律（拆页不缩字号）、gap 实测脚本、文件命名与版本迭代规则——**单一来源：`html-report-style` skill**（`~/.claude/skills/html-report-style/`：SKILL.md + references/style-guide.md + assets 两个版式模板骨架）。

生成 HTML 报告时：复制对应版式模板（`assets/report-doc-a4.html` 或 `assets/report-slides-a4.html`）为新文件后填充内容，不自创样式；版式B交付前必须跑 gap 测量且全部 ≥30px（脚本见该 skill `references/style-guide.md` §7）。

基线实现（样式争议时以此为准）：大晓vs苏度对比分析 20261118V1.0（版式A）／ V2.0（版式B，27页）。

## Sensitive Content Rules

Do not expose in user-facing HTML:

- raw personal IDs;
- full unified social credit codes or equivalent private identifiers unless Noah explicitly asks and it is necessary;
- bank accounts, signatures, stamps, private addresses, phone numbers, emails;
- Feishu/Lark internal document IDs, user IDs, internal API URLs, tokens, app tickets, tenant access tokens;
- raw contract pages or confidential clauses beyond necessary summary.

Use phrases such as "source material contains the identifier; redacted in report" or "available in bottom paper".

## Local Validation Checklist

After writing HTML, run at minimum:

```bash
python3 - <<'PY'
from html.parser import HTMLParser
from pathlib import Path
p = Path('REPORT.html')
class P(HTMLParser): pass
parser = P()
parser.feed(p.read_text(encoding='utf-8'))
print('HTML parser OK', p.stat().st_size)
PY
```

Then scan for sensitive content patterns relevant to the case, for example:

```bash
rg -n '身份证|tenant_access_token|app_ticket|token=|internal-api|user-id|银行账号' REPORT.html || true
```

For substantial reports, open the file in a browser and check:

- title is correct;
- sections and table of contents are present;
- desktop viewport has no page-level horizontal overflow;
- mobile viewport is readable and tables scroll inside sections;
- no obvious text overlap;
- for slide-deck layout (版式B), run the headless-Chrome gap measurement from the `html-report-style` skill (`references/style-guide.md` §7) and confirm every slide gap ≥30px;
- screenshots are saved if visual QA is important.

## File Naming

Follow the established delivery convention (Chinese filename, saved in the project's materials folder):

`<项目名><报告名><YYYYMMDD>V<版本>.html`

Examples:

`大晓机器人vs苏度科技世界模型企业对比分析20261118V1.0.html`
`大晓机器人vs苏度科技世界模型企业对比分析20261118V2.0.html`

- The filename carries the version. A revision = a new file with a bumped version; never overwrite the previous version in place.
- YYYYMMDD is the report's authoring date, not the data snapshot date (state the snapshot date inside the report).

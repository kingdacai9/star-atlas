<!-- Copyright (c) 2026 金大材的开源人生 · Designed by Nico | Code: MIT (LICENSE-CODE) | Content & Methodology: LICENSE-CONTENT -->

[中文](./README.md) | English | [한국어](./README_KR.md)

<p align="center">
  <img src="./assets/readme-banner.png" alt="星图纪 · Star Atlas 1.0" width="100%">
</p>

<div align="center">

# ✨ Star Atlas .Skill

**Star Atlas 1.0**

![License](https://img.shields.io/badge/License-Mixed-6CC644?style=flat-square)
![Claude Code](https://img.shields.io/badge/Claude%20%2F%20Gemini-Skill-8A2BE2?style=flat-square)
![Scope](https://img.shields.io/badge/Scope-Natal%20%2B%20Synastry-1E90FF?style=flat-square)
![Output](https://img.shields.io/badge/Output-Dual--Theme%20HTML-2563EB?style=flat-square)
![Language](https://img.shields.io/badge/Language-CN%20%2F%20EN-555555?style=flat-square)
[![Website](https://img.shields.io/badge/Website-kingdacai.com-0EA5E9?style=flat-square)](https://kingdacai.com)

**Read the Timing, Live Yourself**

Observe the cosmic rhythm to move with grace; examine your own heart to anchor your path.

</div>

---

**Star Atlas is an in-depth conversation that redraws personal insight and relationships through astrological language.**

Combining modern psychology, classical essential dignities, and evolutionary astrology, Star Atlas breaks down "Who am I?", "How do we walk together?", and "When to push or hold?" into a rigorous, honest, and aesthetic exploration system.

At the end of your session, you take away a **downloadable, offline-ready, dual-theme (Dark / Light) luxury HTML archival report**.

## What You Get

* **Blind Career & Natal Blueprint**: Unpacks 10-planet Yin-Yang contrast, core talents, and career archetypes without guessing from your current job;
* **4–6 Chart-Specific Life Lessons**: No generic templates—calibrated through open dialogue to render a personalized mastery radar chart;
* **Universal 6-Chapter Synastry**: Works seamlessly for romance, co-founders, executive teams, or close friends, highlighting directional asymmetry and 4-dimensional decision styles;
* **Safe Mode Without Exact Birth Time**: Automatically detects suspected 12:00 noon default charts, checks Moon sign-ingress, and omits unverified houses;
* **Current-Date-Anchored Transit Roadmap**: Maps multi-year momentum waves and key turning windows grounded in real ephemeris cycles;
* **Offline Dual-Theme HTML Report**: Switch between *Midnight Starry* and *Morning Editorial* with one click, complete with denoised chart wheels, radar gauges, and bespoke Pantone swatches.

<p align="center">
  <img src="./assets/readme-preview.png" alt="Dual-Theme HTML Report Preview" width="100%">
</p>

## Before You Start: Download 2 Files

1. `SKILL.md`
2. The matching HTML master template: `templates/natal-report-template.html` (for personal natal) or `templates/synastry-report-template.html` (for two-person synastry)

You can also download the full `star-atlas-1.0.zip` release and extract these two files.

Prepare a **screenshot of your chart parameters** from your favorite astrology app (showing planetary signs and exact degrees). If you only know the Year-Month-Day, simply note that in your prompt.

<p align="center">
  <img src="./assets/readme-workflow.png" alt="3-Step Workflow" width="100%">
</p>

## Choose Your Entry

| A. Personal Natal Exploration | B. Two-Person Synastry |
| --- | --- |
| Explore your core blueprint, life lessons, career archetype, and multi-year transits | Evaluate chemistry, friction tolerance, and timing with a partner, co-founder, or friend |
| 1 module per turn after a 30-second core verdict | Works cleanly even if one party only has Year-Month-Day |

### A. Personal Natal Chart

Start a new chat, upload `SKILL.md`, `natal-report-template.html`, and your chart screenshot, then send:

```text
Please follow the uploaded Star Atlas Skill to begin my personal natal chart consultation (exact birth time / Year-Month-Day only).
Do not generate a long report or HTML yet—start with a concise 30-second core verdict, list the modules, and let me choose where to begin.
Once we finish discussing and confirm all details, please generate a downloadable dual-theme HTML report while strictly preserving the uploaded HTML template styles and chart scripts.
```

### B. Two-Person Synastry

Start a new chat, upload `SKILL.md`, `synastry-report-template.html`, and both chart screenshots, then send:

```text
Please follow the uploaded Star Atlas Skill to conduct a two-person synastry consultation.
Our relationship context is [Romance / Business Co-Founders / Core Team / Close Friends], and birth time precision is [Both exact / One party Year-Month-Day only].
Please walk through the 6-chapter framework in text first, and once we confirm all details, generate a downloadable dual-theme HTML report strictly preserving the uploaded HTML template styles and chart scripts.
```

<details>
<summary><strong>FAQ (Click to expand: Missing Birth Time / Opening HTML / Supported AI Tools)</strong></summary>

<br>

* **Can I use it if I only know the Year-Month-Day?**  
  Yes. Note "Year-Month-Day only" and the skill automatically locks into Safe Mode, checking Moon sign-ingress and reading strictly from verified signs and aspects without fabricating houses.
* **Why upload a chart parameter screenshot?**  
  Having an astrology app calculate exact planetary degrees avoids calculation drift and ensures maximum accuracy.
* **Which AI tools work with this?**  
  Any AI platform that supports reading uploaded attachments and generating downloadable files (such as Gemini or Claude).
* **How do I open the generated HTML report?**  
  Double-click the downloaded `.html` file in any browser—no internet required, and it adapts cleanly to both desktop and mobile screens.

</details>

## Privacy & Disclaimer

* Generated HTML reports may contain personal birth details, relationship context, and reflections—**do not upload your personal report publicly**.
* Star Atlas is designed for self-reflection, relationship understanding, and cycle awareness; it is not fatalistic prediction and does not replace medical, psychological, or legal advice.

## Project Structure

```text
star-atlas/
├── README.md
├── README_EN.md
├── README_KR.md
├── SKILL.md
├── LICENSE
├── LICENSE-CODE
├── LICENSE-CONTENT
├── assets/
│   ├── readme-banner.png
│   ├── readme-preview.png
│   └── readme-workflow.png
├── templates/
│   ├── natal-report-template.html
│   └── synastry-report-template.html
└── references/
    └── synastry-and-guardrails.md
```

## License

Star Atlas is free for personal use.

* Code is licensed under the [MIT License](./LICENSE-CODE);
* Consultation methodology, module frameworks, and copy are licensed under the [Content & Methodology License](./LICENSE-CONTENT);
* Personal non-commercial use is free; unauthorized public adaptation, rebranding, or commercial lead-generation is prohibited.

See [LICENSE](./LICENSE) for full details.

## About 金大材的开源人生

I am Jin Dacai (金大材), founder of the "Open Source Life" (开源人生) community.

Most inner friction comes from not seeing our own underlying structure clearly, causing us to repeat similar loops. I started "Open Source Life" to distill self-exploration into clear, verifiable tools and frameworks.

*Life Motif* (《人生母题》) traces recurring clues from real choices and relationships; *Star Atlas* (《星图纪》) uses astrological language to map temperament, dynamics, and cycles. If new questions arise along the way—or if you want a long-term, like-minded circle to grow with—welcome to the "Open Source Life" community.

> Official Statement: 「金大材的开源人生」 is the sole official account across all platforms.  
> Website: [kingdacai.com](https://kingdacai.com) ｜ Xiaohongshu: 金大材的开源人生  
> 观天时以顺势，察己心以定局。 © 2026 金大材的开源人生 · Designed by Nico

## José Miguel Bustamante

Economist in Mexico City (M.A. and B.A., CIDE). I design experiments, write the econometrics that evaluates them and build data pipelines. I have taught economics at CIDE since 2021.

[LinkedIn](https://linkedin.com/in/jos%C3%A9-miguel-bustamante-lim%C3%B3n-486670199) · [joseshota.net](https://www.joseshota.net) · **[Versión en español](README.es.md)**

### Where to start

| If you are interested in | See |
|---|---|
| Official statistics and forecasting | [observatorio-economico](https://github.com/JoseShota/observatorio-economico): the Mexican economy as a live page, an API and an MCP server |
| Experiments and behavior | [Ignorancia-Pluralista](https://github.com/JoseShota/Ignorancia-Pluralista): the experiment behind my theses, run with 54 participants. [Experimento-IP](https://github.com/JoseShota/Experimento-IP): a two-stage design on the same question, built with collaborators |
| Data engineering for government | [Mexico City Transparency Platform](https://plataforma.transparencia.cdmx.gob.mx/inversion): the public investment data I prepared |
| Econometrics and impact evaluation | [My work at LICS](#work): 330 supermarkets, 41,573 children |
| Teaching | [pandas-at-work](https://github.com/JoseShota/pandas-at-work): class materials on joins and data files in pandas |

### Featured project

**[Observatorio económico de México](https://observatorio-economico-nine.vercel.app/)** · Personal project, built with Claude · 2026– · [code](https://github.com/JoseShota/observatorio-economico)

I decide what it measures, how each figure is explained and what gets published. Claude writes the code under my direction, and I approve every change.
- **Official data:** more than 70 series from INEGI, Banco de México and other agencies. Informality and income deciles are computed from survey microdata (ENOE, ENIGH) and tested against INEGI's published figures.
- **Forecasts:** inflation forecasts with 50% and 80% ranges, sealed before each data release and scored afterwards. The first one, for December 2026, was sealed on December 28.
- **Backtest:** over 263 months, the average of the models has a 15% smaller error than a simple rule at the start of the month. Once the first half of the month is known, it ties with Banco de México's survey of analysts. [Results](https://github.com/JoseShota/observatorio-economico/blob/main/pronosticos/README.md) and [rules](https://github.com/JoseShota/observatorio-economico/blob/main/lab/README.md).

### Work

**Inter-American Development Bank, with Mexico City's Ministry of Administration and Finance** · Junior Data Consultant · 2026

Helped build the database behind the [Mexico City Transparency Platform](https://plataforma.transparencia.cdmx.gob.mx/), launched by the Head of Government, which discloses MXN 23,003 million of public investment for the 2026 World Cup (53 projects, 2,000+ works).
- Turned a hierarchical Excel file into the platform's investment data with Python and PostgreSQL, and wrote 12 SQL views for its indicators.
- Added checks that stop a load when a project's funding doesn't match its cost. Found an error in how total investment was added up, and wrote a check to prevent it.

**Laboratorio Interdisciplinario de Ciencias Sociales (LICS)** · Co-founder and predoctoral research assistant · 2022–2026

Co-founded the lab, led by Mauricio Fernández-Duque, and coordinated up to 10 research assistants, training them in Python, Git and oTree.
- Wrote the Stata models (fixed effects, SUR, LASSO) for a field experiment in 330 supermarkets across 9 states. Customers donated 18% more at checkout when the donation went to a state they see as part of their region. The [paper](https://www.mauriciofduque.com/working-papers) is submitted to the *European Economic Review*.
- Programmed the regression discontinuity that evaluated an anemia treatment for the NGO Un Kilo de Ayuda, with data on 41,573 children.
- Co-designed field experiments with Innovations for Poverty Action, Analytikus and a music school in Oaxaca.

**[Weaving Memories](https://weavingmemories.org/), UNESCO Youth Climate Action Network** · Digital project coordinator and sole developer · 2026–

A bilingual, accessible (WCAG 2.1) digital museum on non-economic loss and damage from climate change in Indigenous communities. The project was presented at the UN in Bonn (SB64) and at COP31. Astro, MapLibre, Cloudflare R2 and self-hosted analytics.

### Research

- *Uniqueness of Completely Mixed Equilibria in Binary Signaling Games*, with Mauricio Fernández-Duque ([working papers](https://www.mauriciofduque.com/working-papers)).
- *Miscommunicating Group Preferences: Experimental Evidence*, with Mauricio Fernández-Duque (in progress). I designed and programmed the experiment.
- M.A. thesis: [*When the Common Belief Is Not Reality: An Empirical Study of the Probability of Pluralistic Ignorance*](http://hdl.handle.net/11651/6182) (2024, in Spanish).
- B.A. thesis: [*The Probability of Pluralistic Ignorance in Small Groups: An Experimental Design*](http://hdl.handle.net/11651/5615) (2023, honors, in Spanish).

### Teaching

- **CIDE:** lecturer of Introduction to Economics for Law students, a course I designed from scratch (2026). Teaching assistant and lab instructor in Econometrics I, Data Science I, Game Theory I, Microeconomics I, Advanced Microeconomics and Mathematics I (2021–2026).
- **Universidad de la Libertad:** lead instructor of Applied Algorithmic Thinking and lab instructor of Mathematics Applied to Business Strategy (2025–2026).

### How I use AI

I have worked with AI almost daily since December 2022. In 2026 my main tool is Claude, along with Cursor. I work with coding agents the way I work with research assistants: I set the question and the rules, and I check the output. In the Observatorio the rules are [written down](https://github.com/JoseShota/observatorio-economico/blob/main/CLAUDE.md): official sources first, gaps are never filled in, every calculation of its own is tested against a published figure, and a model's specification is committed before its errors are computed.

### Tools

Python (pandas, oTree, SQLModel), SQL (PostgreSQL), Stata, R, Git, Docker, LaTeX, JavaScript, Astro, MapLibre.

Most of my work for employers and partners is private or belongs to them. Spanish (native) and English (advanced).

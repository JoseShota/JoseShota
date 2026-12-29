## José Miguel Bustamante

Economista en la Ciudad de México (maestría y licenciatura, CIDE). Diseño experimentos, escribo la econometría que los evalúa y construyo pipelines de datos. He dado clases de economía en el CIDE desde 2021.

[LinkedIn](https://linkedin.com/in/jos%C3%A9-miguel-bustamante-lim%C3%B3n-486670199) · [joseshota.net](https://www.joseshota.net) · **[English version](README.md)**

### Por dónde empezar

| Si te interesa | Mira |
|---|---|
| Estadística oficial y pronósticos | [observatorio-economico](https://github.com/JoseShota/observatorio-economico): la economía de México en una página en línea, una API y un conector MCP |
| Experimentos y comportamiento | [Ignorancia-Pluralista](https://github.com/JoseShota/Ignorancia-Pluralista): el experimento detrás de mis tesis, con 54 participantes. [Experimento-IP](https://github.com/JoseShota/Experimento-IP): un diseño en dos etapas sobre la misma pregunta, hecho con colaboradores |
| Ingeniería de datos en gobierno | [Plataforma de Transparencia de la CDMX](https://plataforma.transparencia.cdmx.gob.mx/inversion): los datos de inversión pública que preparé |
| Econometría y evaluación de impacto | [Mi trabajo en el LICS](#experiencia): 330 supermercados, 41,573 niños |
| Docencia | [pandas-at-work](https://github.com/JoseShota/pandas-at-work): material de clase sobre uniones y archivos de datos en pandas |

### Proyecto destacado

**[Observatorio económico de México](https://observatorio-economico-nine.vercel.app/)** · Proyecto personal, hecho con Claude · 2026– · [código](https://github.com/JoseShota/observatorio-economico)

Yo decido qué se mide, cómo se explica cada cifra y qué se publica. Claude escribe el código con mis indicaciones y yo apruebo cada cambio.
- **Datos oficiales:** más de 70 series del INEGI, el Banco de México y otros organismos. La informalidad y los deciles de ingreso se calculan con microdatos (ENOE, ENIGH) y se comprueban contra lo que publica el INEGI.
- **Pronósticos:** inflación con rangos de 50 y 80%, que se guardan antes de que salga el dato y se califican después. El primero, el de diciembre de 2026, se guardó el 28 de diciembre.
- **Historial reconstruido:** en 263 meses, el promedio de los modelos se equivoca 15% menos que una regla simple al inicio del mes. Cuando ya se conoce la primera quincena, empata con la encuesta de especialistas del Banco de México. [Resultados](https://github.com/JoseShota/observatorio-economico/blob/main/pronosticos/README.md) y [reglas](https://github.com/JoseShota/observatorio-economico/blob/main/lab/README.md).

### Experiencia

**Banco Interamericano de Desarrollo, con la Secretaría de Administración y Finanzas de la CDMX** · Consultor junior de datos · 2026

Contribuí a construir la base de datos de la [Plataforma de Transparencia de la CDMX](https://plataforma.transparencia.cdmx.gob.mx/), presentada por la Jefa de Gobierno, que transparenta $23,003 millones de pesos de inversión pública para el Mundial 2026 (53 proyectos, más de 2,000 obras).
- Convertí un Excel jerárquico en los datos de inversión de la plataforma con Python y PostgreSQL, y escribí 12 vistas SQL para sus indicadores.
- Programé validaciones que detienen la carga si el financiamiento de un proyecto no cuadra con su costo. Identifiqué un error en la suma de la inversión total y programé una verificación para evitarlo.

**Laboratorio Interdisciplinario de Ciencias Sociales (LICS)** · Cofundador y asistente de investigación predoctoral · 2022–2026

Cofundé el laboratorio, dirigido por Mauricio Fernández-Duque, y coordiné hasta 10 asistentes de investigación, a quienes capacité en Python, Git y oTree.
- Desarrollé en Stata los modelos (efectos fijos, SUR, LASSO) de un experimento de campo en 330 supermercados de 9 estados. Los clientes donaron 18% más en la caja cuando el dinero iba a un estado que consideran parte de su región. El [artículo](https://www.mauriciofduque.com/working-papers) está sometido a la *European Economic Review*.
- Programé la regresión discontinua que evaluó un tratamiento contra la anemia de la ONG Un Kilo de Ayuda, con datos de 41,573 niños.
- Codiseñé experimentos de campo con Innovations for Poverty Action, Analytikus y una escuela de música en Oaxaca.

**[Weaving Memories](https://weavingmemories.org/), Red Juvenil de Acción Climática de la UNESCO** · Coordinador del proyecto digital y único desarrollador · 2026–

Museo digital bilingüe y accesible (WCAG 2.1) sobre las pérdidas y daños no económicos del cambio climático en comunidades indígenas. El proyecto se presentó ante la ONU en Bonn (SB64) y en la COP31. Astro, MapLibre, Cloudflare R2 y analítica propia.

### Investigación

- *Uniqueness of Completely Mixed Equilibria in Binary Signaling Games*, con Mauricio Fernández-Duque ([working papers](https://www.mauriciofduque.com/working-papers)).
- *Miscommunicating Group Preferences: Experimental Evidence*, con Mauricio Fernández-Duque (en curso). Diseñé y programé el experimento.
- Tesina de maestría: [*Cuando la idea común no es la realidad: un estudio empírico sobre la probabilidad de la ignorancia pluralista*](http://hdl.handle.net/11651/6182) (2024).
- Tesis de licenciatura: [*La probabilidad de la ignorancia pluralista en grupos pequeños: un diseño experimental*](http://hdl.handle.net/11651/5615) (2023, mención honorífica).

### Docencia

- **CIDE:** profesor de Introducción a la Economía para la Licenciatura en Derecho, un curso que diseñé desde cero (2026). Asistente docente y laboratorista de Econometría I, Ciencia de Datos I, Teoría de Juegos I, Microeconomía I, Microeconomía Avanzada y Matemáticas I (2021–2026).
- **Universidad de la Libertad:** titular de Applied Algorithmic Thinking y laboratorista de Mathematics Applied to Business Strategy (2025–2026).

### Cómo uso la IA

Trabajo con IA casi a diario desde diciembre de 2022. En 2026 mi herramienta principal es Claude, junto con Cursor. Trabajo con agentes de programación como trabajo con asistentes de investigación: yo defino la pregunta y las reglas, y reviso el resultado. En el Observatorio las reglas están [por escrito](https://github.com/JoseShota/observatorio-economico/blob/main/CLAUDE.md): primero la fuente oficial, un hueco nunca se rellena, todo cálculo propio se prueba contra una cifra publicada y la especificación de un modelo se guarda antes de calcular sus errores.

### Herramientas

Python (pandas, oTree, SQLModel), SQL (PostgreSQL), Stata, R, Git, Docker, LaTeX, JavaScript, Astro, MapLibre.

La mayor parte de mi trabajo para empleadores y socios es privada o les pertenece. Español (nativo) e inglés (avanzado).

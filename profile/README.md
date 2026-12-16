<a href="#apps"><img src="assets/hero.svg" alt="VODAN Development (AHDS &amp; HDS): Federated FAIR Infrastructure for health and humanitarian data." width="100%"></a>

<p align="center">
<a href="#apps">Apps</a> &nbsp;•&nbsp;
<a href="https://www.eepa.be//wp-content/uploads/2026/06/A-guide-to-FAIR-data-stewardship-for-health-and-humanitarian-applications_June-2026.pdf">Training manual</a> &nbsp;•&nbsp;
<a href="#fair-data-sphere">FAIR Data Sphere</a> &nbsp;•&nbsp;
<a href="#fair-data-point">FAIR Data Point</a> &nbsp;•&nbsp;
<a href="https://github.com/VODAN-Development/HDS-Common-Data-Model">Common Data Model</a> &nbsp;•&nbsp;
<a href="https://github.com/VODAN-Development/Application-Integration">Integration</a>
</p>

<img src="assets/pillars.svg" alt="Structured, sovereign, shareable, open" width="100%">

<br>

VODAN Development holds the code from the DSIP FieldLabs and related VODAN projects. The FAIR Data Application, released in January 2026, gives humanitarian and health organisations a way to record sensitive data, map it to the HDS Common Data Model, and share it without handing it to a central server.

Four apps are in active development. SafeLine and SafeVoice capture incident reports. Emergency Diary lets people keep their own records and decide who sees them. Thinx turns research spreadsheets into linked data. Datasets are catalogued in **FAIR Data Points**, so others can find and query them without the data leaving its owner.

<h2 id="apps">The apps</h2>

<a href="https://github.com/VODAN-Development/SafeLine"><img src="assets/feature-safeline.svg" alt="SafeLine: A six-step incident form that turns each report into linked data." width="100%"></a>

<details><summary><b>More about SafeLine</b></summary>

Reporters log in and complete a six-step form covering the organisation, location, incident, victims, perpetrators and publication details. Each report is converted to RDF Turtle with the SORD ontology, mapped to the Common Data Model and loaded into Apache Jena Fuseki. Reviewers see submitted reports with summary statistics and can run the bundled SPARQL queries, such as incidents by type, location or year. If Fuseki is offline, reports are kept in CSV and uploaded once it is back.

[Repository →](https://github.com/VODAN-Development/SafeLine)

</details>

<a href="https://github.com/VODAN-Development/SafeVoice"><img src="assets/feature-safevoice.svg" alt="SafeVoice: Reports from trafficking sources, anonymised and stored as RDF." width="100%"></a>

<details><summary><b>More about SafeVoice</b></summary>

Sources log in, open a topic and submit a record covering the incident, the journey, the victims and the perpetrators. Only the incident description is required. No names or street addresses are collected, coordinates are kept to three decimals, and submitted records cannot be edited. The pipeline casts each field to the Common Data Model schema, maps it to N-Triples with YARRRML and uploads it to the source's own AllegroGraph repository. Sources can review and filter their past reports.

[Repository →](https://github.com/VODAN-Development/SafeVoice)

</details>

<a href="https://github.com/VODAN-Development/Emergency-Diary"><img src="assets/feature-emergency-diary.svg" alt="Emergency Diary: People keep their records in their own Solid Pod and pick which NGOs see them." width="100%"></a>

<details><summary><b>More about Emergency Diary</b></summary>

Data owners fill in structured forms in English or Tigrinya. Records are validated with SHACL and stored as RDF in the owner's Solid Pod, never on an app server. Owners grant and revoke read access per NGO WebID, and each grant is logged privately in their Pod. NGOs query the Pods they have access to with SPARQL through Comunica and see results as lists and charts. A client-side React app with no backend. Live demo: [emergency-diary.netlify.app](https://emergency-diary.netlify.app).

[Repository →](https://github.com/VODAN-Development/Emergency-Diary)

</details>

<a href="https://github.com/VODAN-Development/Thinx"><img src="assets/feature-thinx.svg" alt="Thinx: Researcher-coded spreadsheets become encrypted, machine-actionable RDF." width="100%"></a>

<details><summary><b>More about Thinx</b></summary>

Researchers upload a spreadsheet and confirm which columns hold the incident date, location, trafficker identity and interviewee number. A local Ollama model suggests mappings for the remaining columns, and the researcher approves each one and reviews flagged values. Data is mapped to the HDS Common Data Model, sensitive values are encrypted, identifiers are derived with HMAC, and special-category data goes to a restricted named graph in AllegroGraph. Runs as a Docker Compose stack behind HTTPS. End-to-end ingestion is verified on synthetic data; production ingestion is still outstanding.

[Repository →](https://github.com/VODAN-Development/Thinx)

</details>

<h2 id="fair-data-sphere">FAIR Data Sphere</h2>

<a href="https://app.fairdatasphere.com/"><img src="assets/fair-data-sphere.svg" alt="FAIR Data Sphere: create, manage, and analyze situation reports for incidents and events" width="100%"></a>

Create, manage, and analyze situation reports for incidents and events.

[Open FAIR Data Sphere →](https://app.fairdatasphere.com/)

<h2 id="fair-data-point">FAIR Data Point</h2>

<a href="https://github.com/VODAN-Development/FAIR-Data-Point"><img src="assets/fair-data-point.svg" alt="FAIR Data Point: catalogue, discover and query datasets" width="100%"></a>

The VODAN FDP team develops, deploys and troubleshoots FAIR Data Points for the VODAN architecture. The deployment is based on the [FAIR Data Point by the FAIR Data Team](https://github.com/FAIRDataTeam/FAIRDataPoint): a REST API with a web interface for cataloguing datasets, so they can be discovered and queried automatically.

**Deploy one** on a machine with Docker:

1. Clone the [repository](https://github.com/VODAN-Development/FAIR-Data-Point).
2. Set `ClientURL` to the domain the FDP will run on.
3. Add TLS certificates, for example from Let's Encrypt, at the path given in `docker-compose.yml`.
4. Run `docker compose up -d` from the `src/` directory.

**Running instances:** [EEPA FDP](https://fairdp.eepa.be/) · [Tangaza University FDP](https://fdp.tangaza.ac.ke) · [Equator University FDP](https://fdp.equsat.ac.ug) · [Mekelle University FDP](https://fdp.mu.edu.et)

**Current work:** the team has extracted all 60 official metadata fields across the four FDP layers (FDP, catalog, dataset and distribution) into a versioned `rules.json`, with a baseline audit of live FDP metadata.

[Wiki and FAQ](https://github.com/VODAN-Development/FAIR-Data-Point/wiki) · [Usage and API docs](https://docs.fairdatapoint.org/en/latest/) · [Issue board](https://github.com/VODAN-Development/FAIR-Data-Point/issues)

## Learn the architecture

Each app covers one stage of the data lifecycle. All four write RDF against the same common data model, so their data can be queried together while it stays where it was created.

<a href="https://www.eepa.be//wp-content/uploads/2026/06/A-guide-to-FAIR-data-stewardship-for-health-and-humanitarian-applications_June-2026.pdf"><img src="assets/manual.svg" alt="Training manual, June 2026: a guide to FAIR data stewardship for health and humanitarian applications. Read the PDF." width="100%"></a>

## Archived projects

Earlier FieldLab prototypes are archived and kept for reference: [RPIS](https://github.com/VODAN-Development/RPIS), [RPDS](https://github.com/VODAN-Development/RPDS), [Federated Lighthouse](https://github.com/VODAN-Development/Federated-Lighthouse), [COMPASS](https://github.com/VODAN-Development/COMPASS). They receive no further updates.

<p align="center"><sub>DSIP 2025/2026 FieldLabs · VODAN Africa · Check each repository for its licence.</sub></p>

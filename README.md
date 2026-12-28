## Hi, I'm Rickey Patel 👋

**D.Eng. Student · Penn State University** · Expected 2028

I use public health data and AI to map where diagnostic care falls short.

I'm a D.Eng. student at Penn State, advised by Dr. Satish M. Srinivasan. My praxis, **HARVEST-AI** (Harmonizing Audit & Social Determinant Data Sets), combines public data from CDC PLACES, AHRQ and HRSA to find census tracts where high health burden meets a shortage of primary care providers, the places I call *diagnostic deserts*. My goal is to show where new clinics, screening programs and telehealth would reach the people who need them most.

🏆 **2025 NABET Best Paper Award:** *Impact of Artificial Intelligence in the Healthcare Sector* (co-authored with Dr. Satish M. Srinivasan and Samir Shah, Drexel University)

Open to research collaboration, speaking and conversations about public health data, AI and data engineering: [rickeypatel.com/contact](https://rickeypatel.com/contact.html)

[Website](https://rickeypatel.com) · [CV](https://rickeypatel.com/rickey-patel-cv.pdf) · [LinkedIn](https://www.linkedin.com/in/rickey-patel) · [ORCID](https://orcid.org/0009-0009-6120-0659)

---

### Featured work

| Project | What it is | Status |
|---|---|---|
| **HARVEST-AI** | D.Eng. praxis. The current analysis (December 2026, definition D1, CDC PLACES 2025 release) finds 2,628 diagnostic-desert census tracts in 45 states, using CDC PLACES, AHRQ and HRSA data. The WiDS poster reports 4,167 tracts in 46 states under a broader definition (D0); [the website explains the difference](https://rickeypatel.com/engineering/harvest-ai.html). [Diagnostic Deserts Explorer →](https://rickeypatel.com/diagnostic-deserts.html). No public code repository is linked here yet. | In progress |
| [**job-pipeline**](https://github.com/rpp5069-cpu/job-pipeline) | GCP-native job postings pipeline: USAJobs + Jooble → Cloud Run → Pub/Sub → Dataflow → BigQuery → Vertex AI AutoML, with O\*NET competency mapping. A Penn State ROAR HPC adaptation (DuckDB, Streamlit, SLURM) is [described on the website](https://rickeypatel.com/engineering/roar.html); its code is not public. | In production |
| [**rjld-gcp**](https://github.com/rpp5069-cpu/rjld-gcp) | Religious Job Listings Dataset (RJLD): IRS/Census/SerpAPI pipeline. The design includes a multi-label RoBERTa classifier gated by inter-annotator agreement (κ ≥ 0.6); RoBERTa fine-tuning is not yet verified. [Results and limits →](https://rickeypatel.com/engineering/rjld.html) | In production |
| [**healthriskai-labs**](https://github.com/rpp5069-cpu/healthriskai-labs) | Graduate healthcare AI capstone built around HealthRiskAI, with fairness audits and explainable AI at every milestone. | Curriculum |
| [**rickeypatel-site**](https://github.com/rpp5069-cpu/rickeypatel-site) | Source for [rickeypatel.com](https://rickeypatel.com). | Live |

### Recent activity

- **Dec 2026:** Poster, WiDS Philadelphia 2026: *Diagnostic Deserts in America* (Dec 8, Penn State Great Valley)
- **Nov 2026:** Talk, NJBDA Research Collaboration Forum 2026: *Architectural Patterns and Orchestration Frameworks in Multi-Agentic AI for Healthcare*
- **Oct 2026:** Session 16 chair and two papers presented, NABET Annual Conference 2026

### Tech stack

- **Cloud & pipelines:** GCP · Cloud Run · Pub/Sub · Dataflow · BigQuery · Vertex AI · GitHub Actions
- **Big data:** Docker · Kafka · Spark · Hadoop · MongoDB · DuckDB · SLURM
- **ML & NLP:** RoBERTa · BERTopic · scikit-learn · XAI / SHAP
- **Analysis:** Python · pandas · R · GeoPandas · Streamlit
- **Data sources:** CDC PLACES · AHRQ SDOH · HRSA · O\*NET

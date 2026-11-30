# Insider Threat Login and Access Anomaly Agent

**Group 8B** · AI/ML in Cybersecurity Capstone · Laurentian University · Fall 2026

| Role | Name |
|---|---|
| Supervisor | Farhad Abbasi Amiri |
| Author | Yash Baksheshkumar Patel |
| Author | Yash Niravkumar Patel |
| Author | Jay Barot |
| Author | Smit Panchal |
| Author | Devendra Suthar |

A small UEBA (User and Entity Behavior Analytics) investigation assistant for SOC analysts. It reads
**synthetic** login/access logs for 100 accounts, learns each account's normal behaviour, scores unusual
user-days with transparent rules (plus an Isolation Forest comparison), and builds timelines. A local
**Ollama** LLM agent calls read-only tools to gather evidence and policy passages and writes grounded analyst
notes. A Gradio dashboard puts it all in front of a human, who makes every decision.

> **An anomaly is not proof of wrongdoing.** This prototype prioritizes and explains activity for review. It
> never disables accounts, changes permissions or labels people.

📄 **Full project report:** [docs/REPORT.md](docs/REPORT.md) · Word version and slides:
[deliverables/](deliverables/) · 🔗 **Repository:** https://github.com/farhadabbasiamiri/Insider-Threat-Login-and-Access-Anomaly-Agent

![Findings dashboard](screenshots/01_findings.png)

## Highlights

| | |
|---|---|
| Data | 100 synthetic accounts, 28 days, ~12,600 events, 7 injected scenarios (incl. one benign, one deliberately hard) |
| Detection | 6 explainable rules (0–100 review priority, every point linked to event IDs) + Isolation Forest comparison |
| Security mapping | Every rule mapped to candidate MITRE ATT&CK techniques (T1078, T1110, T1021, T1133) and NIST 800-53 controls ([docs/mitre_mapping.md](docs/mitre_mapping.md)) |
| RAG | TF-IDF retrieval over a synthetic access-review policy, with section citations |
| Agent | Ollama `qwen2.5-coder:7b`, 4 read-only allowlisted tools, structured JSON, evidence/safety validator |
| UI | Gradio: department/user/risk filters, evidence, timeline, agent notes, tool trace, human review |
| Results | Rules: precision 0.82 / recall 0.88 on a held-out seed · Agent: 10/10 prepared cases passed · explanation quality 6.9/8 |

## Step-by-step setup (local, Windows PowerShell)

**Prerequisites:** Python 3.11+ (tested on 3.14), Git, [Ollama](https://ollama.com) (for the AI agent), about
6 GB free disk for the model. macOS/Linux: use `source .venv/bin/activate` and `python` instead of the
`.venv\Scripts\` paths.

1. **Clone the repository**
   ```powershell
   git clone https://github.com/farhadabbasiamiri/Insider-Threat-Login-and-Access-Anomaly-Agent.git
   cd Insider-Threat-Login-and-Access-Anomaly-Agent
   ```
2. **Create a virtual environment and install dependencies**
   ```powershell
   python -m venv .venv
   .\.venv\Scripts\python -m pip install -r requirements.txt
   ```
3. **Install and start the local LLM**
   ```powershell
   ollama pull qwen2.5-coder:7b     # ~4.7 GB, one time
   ollama list                      # confirm the model is listed; Ollama serves on http://127.0.0.1:11434
   ```
   To use another tool-capable model: `$env:OLLAMA_MODEL = "qwen2.5-coder:14b"`.
4. **(Optional) Regenerate the synthetic data.** It is already committed in `data/synthetic/`.
   ```powershell
   .\.venv\Scripts\python -m src.generate_data      # 100 users, seed 8 -> ~12,600 events
   ```
5. **Run the tests.** 29 tests; no LLM is needed because the agent tests use a fake model.
   ```powershell
   .\.venv\Scripts\python -m pytest -q
   ```
6. **Start the dashboard** and open http://127.0.0.1:7860
   ```powershell
   .\.venv\Scripts\python app.py
   ```
   The header shows 🟢 when Ollama and the model are reachable. Without Ollama the dashboard still works, the
   agent button reports that the LLM is unavailable, and **Offline summary (no LLM)** gives a clearly labelled
   deterministic template.
7. **(Optional) Reproduce the evaluation**
   ```powershell
   .\.venv\Scripts\python -m src.evaluate --holdout-seed 99   # detector metrics -> docs/evaluation_results.md
   .\.venv\Scripts\python -m src.run_agent_cases              # 10 real-LLM cases -> docs/agent_evaluation.md
   ```
8. **(Optional) Run with Docker.** Ollama stays on the host.
   ```powershell
   docker build -t group8b-ueba-agent .
   docker run -p 7860:7860 group8b-ueba-agent
   ```

## How to use the dashboard

1. **Filter** by department, user and risk. The default is *Flagged (medium + high)*.
2. **Click a row** to open the evidence panel. It shows each fired rule with its points, the candidate
   MITRE ATT&CK technique, the NIST control and the supporting event IDs, plus the account's baseline and a
   timeline with the supporting events flagged.
3. Click **Investigate with AI agent (Ollama)**. The agent calls four read-only tools and writes a validated
   report: finding, evidence IDs, policy citations, change records, ATT&CK candidates, unknowns, analyst
   questions and next steps. Expand **Agent tool calls and raw JSON** to see each tool call.
4. In the **Human review checkpoint**, record a decision (pending, reviewed, needs more context, escalate)
   with notes. This only writes to `outputs/reviews.jsonl`; no account is changed.

### Demo walkthrough

| Step | Screenshot |
|---|---|
| Flagged user-days | [01_findings.png](screenshots/01_findings.png) |
| U010 (SCN-03) evidence with ATT&CK/NIST mapping | [02_u010_evidence.png](screenshots/02_u010_evidence.png) |
| Timeline: 02:05 failures → 02:08 success → ADMIN-SERVER-9 → privileged action | [02b_u010_timeline.png](screenshots/02b_u010_timeline.png) |
| Validated AI investigation notes | [03_agent_notes.png](screenshots/03_agent_notes.png) |
| Real tool calls and structured JSON | [04_tool_trace.png](screenshots/04_tool_trace.png) |
| SCN-06 benign case: agent cites approved change record CHG-0002 | [05_scn06_change_record.png](screenshots/05_scn06_change_record.png) |
| Human review decision recorded | [06_human_review.png](screenshots/06_human_review.png) |

Screenshots are reproducible: start the app, then run `python scripts/capture_screenshots.py` (needs
`pip install playwright` and `python -m playwright install chromium`).

## Architecture

```mermaid
flowchart LR
    Gen[Synthetic log generator] --> Ingest[Validate + clean]
    Ingest --> Feat[Baselines + user-day features]
    Feat --> Det[Rules + Isolation Forest]
    Det --> Tools[Read-only agent tools]
    Policy[Synthetic policy] --> RAG[TF-IDF retrieval] --> Tools
    Tools <--> LLM[Ollama LLM agent]
    LLM --> Val[Evidence + safety validator]
    Val --> UI[Gradio dashboard]
    UI --> Human[Analyst decision]
```

Details: [docs/architecture.md](docs/architecture.md).

## Evaluation

```powershell
.\.venv\Scripts\python -m src.evaluate --holdout-seed 99   # docs/evaluation_results.md
.\.venv\Scripts\python -m src.run_agent_cases              # docs/agent_evaluation.md (needs Ollama)
```

See [docs/evaluation.md](docs/evaluation.md) for method, results and error analysis.

## Repository map

```text
app.py                      Gradio dashboard
src/config.py               All thresholds/weights and Ollama settings
src/generate_data.py        Synthetic accounts, routine activity, injected scenarios
src/ingest.py               Schema validation and cleaning
src/features.py             Baselines (pre-split) and user-day features with evidence IDs
src/scoring.py              Explainable rule score
src/detector.py             Pipeline + Isolation Forest comparison
src/timeline.py             Account timelines
src/policy_retrieval.py     RAG over policies/SYNTHETIC_POLICY.md
src/agent.py                Ollama tool-calling agent, validator, offline fallback
src/evaluate.py             Detector metrics (dev + held-out seed)
src/run_agent_cases.py      Real-LLM end-to-end cases
tests/                      pytest suite + scenarios.md
scripts/                    screenshot capture, Word report and slide builders
docs/                       report, MITRE mapping, architecture, data card, evaluation, ethics, presentation notes
deliverables/               Word report (.docx) and presentation (.pptx)
screenshots/                dashboard screenshots used in the report and slides
Dockerfile                  container for the dashboard (Ollama on the host)
CLAUDE.md                   Instructions given to the Claude Code coding agent
```

## Team roles and module ownership

Each member owns one module and can explain it end to end.

| Member | Role | Module(s) owned |
|---|---|---|
| Devendra Suthar | Data Lead | `src/generate_data.py`, `src/ingest.py`, `docs/data_card.md` |
| Yash Baksheshkumar Patel | AI/RAG Lead | `src/features.py`, `src/scoring.py` (incl. MITRE/NIST mapping), `src/detector.py`, `src/policy_retrieval.py`, `src/evaluate.py` |
| Smit Panchal | Agent Lead | `src/agent.py` (tools, prompts, structured output, validator), `policies/SYNTHETIC_POLICY.md` |
| Yash Niravkumar Patel | App/Deployment Lead | `app.py` (Gradio dashboard), `Dockerfile`, screenshots, setup guide |
| Jay Barot | Evaluation/Security Lead | `tests/`, `src/run_agent_cases.py`, `docs/evaluation.md`, `docs/ethics_and_limitations.md`, report and presentation |

## AI coding assistant

This MVP was built with **Claude Code**. The standing instructions given to the coding agent are in
[CLAUDE.md](CLAUDE.md), as the course requires. All generated code was run, tested and reviewed by the team.

## Assumptions

Synthetic data rather than LANL, because LANL has no department or location fields. Local Ollama rather than
a cloud LLM. A fictional policy, because the brief does not supply one. Rule weights are illustrative teaching
values. All of these are documented in `docs/`.

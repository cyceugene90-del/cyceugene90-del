# Hi, I'm Eugene Chiang 👋

**Cyber Defence · AI for Cybersecurity · Security Automation · Technology Leadership**

I'm a cybersecurity practitioner with a background in security operations, strategic planning, cyber defence and technology experimentation. I've led teams in cyber defence and technology adoption, and I now focus on using **AI and automation** to solve hard security problems and take repetitive work off analysts' plates.

> Technology should be driven by operational needs, not novelty.

---

### 🔬 Latest research

**[Can small open-weight LLMs write working detection rules?](https://github.com/cyceugene90-del/ai-sigma-generator/blob/main/REPORT.md)** (December 2026)

I benchmarked four local models (Llama 3.2, Qwen 2.5, Gemma 3 and Qwen2.5-Coder) on writing Sigma rules for 12 attack techniques, scored automatically against hidden attack and benign events.

- **0 of 144** rules from the 3–4B models worked. The best 7B model managed 3 of 24, and none was production-ready.
- The most dangerous bug was **silent**: duplicate YAML keys that quietly delete part of a rule while everything still validates.
- Small models **copy examples from the prompt**, so the best model tagged every rule with the ATT&CK technique shown as an example.

**Takeaway:** treat local models as assistants, not authors, and validate every AI-written rule automatically.

---

### 🚀 Projects

| Project | What it does | Built with |
|---|---|---|
| **[ai-sigma-generator](https://github.com/cyceugene90-del/ai-sigma-generator)** | Benchmarks LLMs at writing Sigma rules: validity, detection against hidden events, false positives and ATT&CK mapping. Runs free open-weight models on GitHub Actions, and is hardened against hostile model output (ReDoS, YAML bombs). | Python, pySigma, Ollama, GitHub Actions |
| **[detection-as-code](https://github.com/cyceugene90-del/detection-as-code)** | 10 Sigma rules mapped to MITRE ATT&CK, tested against attack events, **26 evasion variants** and benign look-alikes, and converted to Splunk SPL in CI | Sigma, Python, pySigma, GitHub Actions |

Both repos run security scanning on every change (Bandit, pip-audit, Semgrep, actionlint), with SHA-pinned actions and Dependabot.

**Next up:** a reusable secure CI/CD pipeline template (code, secret and container scanning, SBOMs), and testing whether larger models cross the "usable detection" threshold.

---

### 🎯 What I work on

| Area | Focus |
|---|---|
| 🛡️ **Cyber Defence** | Detection engineering, threat hunting, incident response, DFIR, MITRE ATT&CK |
| 🤖 **AI for Security** | Agentic AI, LLMs, RAG, model benchmarking, on-premises open-weight models |
| ⚙️ **DevSecOps** | CI/CD, infrastructure as code, containerisation, secure development |
| 🧪 **Cyber Experimentation** | Cyber ranges, threat emulation, capability validation, rapid prototyping |
| 🔁 **Automation** | Python, workflow orchestration, security automation |

---

### 💡 How I work

- Automate the repetitive so people can focus on judgement.
- Build for scale, security and sustainability from day one.
- Experiment continuously, validate rigorously, operationalise deliberately.

---

### 📫 Connect

💼 [LinkedIn](https://www.linkedin.com/in/eugene-chiang-539290188/)

<sub>*Driven by purpose. Enabled by technology. Focused on outcomes.*</sub>

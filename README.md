# Hello, I am Eugene Chiang

I am a cybersecurity practitioner. Most of my career has been on the defensive side, across security operations, strategic planning and cyber defence. More recently I have worked on testing new technology before it goes into operational use, and on leading the teams that do that work.

These days I am mostly interested in one question. Where does AI genuinely help defenders, and where does it only look like it helps? This GitHub is where I test that, through small experiments that anyone can run and repeat.

## Recent work

**[Can small open-weight LLMs write working detection rules?](https://github.com/cyceugene90-del/ai-sigma-generator/blob/main/REPORT.md)** (December 2026)

I asked four models that run on modest local hardware (Llama 3.2, Qwen 2.5, Gemma 3 and Qwen2.5-Coder) to write Sigma rules for twelve common attack techniques. I then tested every rule against attack and benign events that the models never saw.

The short answer is no, not yet. None of the 144 rules from the 3 to 4 billion parameter models worked. The best 7B model got 3 out of 24 to pass, and on closer inspection none of those would survive a production review. The failure that worried me most was a quiet one. Duplicate YAML keys silently removed part of a rule, while every validator still reported the rule as fine.

My takeaway is to use these models as assistants rather than authors, and to test anything they write before trusting it.

## Projects

**[ai-sigma-generator](https://github.com/cyceugene90-del/ai-sigma-generator)** is the benchmark behind the write-up above. It scores AI-written Sigma rules on validity, detection, false positives and ATT&CK mapping, and it runs free open-weight models on GitHub Actions.

**[detection-as-code](https://github.com/cyceugene90-del/detection-as-code)** is a set of ten Sigma rules mapped to MITRE ATT&CK and managed like software. Every rule is tested against attack events, known evasion tricks and harmless look-alikes, and then converted to Splunk queries in CI.

Next on my list is a reusable secure CI/CD pipeline template, and a run of the benchmark against larger models.

## Areas of interest

- Cyber defence, including detection engineering, threat hunting, incident response and DFIR
- AI for security, including LLM evaluation, agentic AI and running open-weight models on-premises
- DevSecOps, including CI/CD, infrastructure as code, containers and secure development
- Cyber experimentation, including cyber ranges, threat emulation and capability validation

## How I like to work

I believe technology should be driven by operational need rather than novelty. I would rather automate the repetitive parts of a job so that people have time for the parts that need judgement. I also prefer to test something properly before I recommend it.

You can reach me on [LinkedIn](https://www.linkedin.com/in/eugene-chiang-539290188/).

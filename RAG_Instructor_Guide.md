# RAG Workshop — Instructor Guide (Hinglish)

## Aap Workshop Kaise Chalao: Setup, Schedule, Teaching Script, Grading

> **Yeh guide aapke liye hai** — har module ka briefing script (kya bolna hai), schedule options, prep checklist, aur assessment plan. Study Book mein theory hai; Labs Handbook mein lab-level detail; yahan **course logistics aur teaching craft** hai.

---

## 1. Course Ek Nazar Mein

| | |
|---|---|
| Audience | Basic Python + AI/ML wale students; SQL/PostgreSQL ki zaroorat nahi |
| Format | 9 modules, 34 labs, ~28 h hands-on; har module = 15-20 min briefing + labs |
| Environment | 1 container/student (CyberRange) ya local venv; LLM API se |
| Assessment | Final challenge auto-score (hidden set) + lab notebook/final report |

**Learning outcomes (course ke end mein students yeh kar sakte hain):**
1. RAG pipeline end-to-end banana aur har stage ke artefacts explain karna
2. Retrieval, answer, grounding, citation, cost levels par evaluate karna aur failures ko stage-wise diagnose karna
3. Advanced retrieval justify karna: structural chunking, BM25, hybrid fusion, routing, ontology, query rewriting, reranking, abstention
4. RAG security threats identify + mitigate karna (injection, exfiltration, leakage, privilege, restricted content) — utility cost ke saath
5. Disciplined experiments chalana aur evidence ke saath communicate karna

## 2. Schedule Options — Do Ready-Made Plans

### Option A: 4-Day Intensive (~6.5 h/day)

| Day | Morning | Afternoon |
|---|---|---|
| 1 | M0 Orientation (2h) + M1 Labs 1.1, 1.2 | M1 Labs 1.3, 1.4 + M2 Lab 2.1 |
| 2 | M2 Labs 2.2, 2.3 + M3 Lab 3.1 | M3 Labs 3.2-3.5 |
| 3 | M4 (2.5h) + M5 Lab 5.1 | M5 Labs 5.2, 5.3 + M6 Labs 6.1, 6.2 |
| 4 | M6 Labs 6.3, 6.4 + M7 (4.5h — 7.1 se 7.3 tak) | M8 Labs 8.1, 8.2 (optimization sprint); M7 Labs 7.4-7.6 homework ya Day 4 par flex |

*(Note: Module 7 bhari hai — 6 labs, 4.5h. Agar cohort fast hai toh Day 4 mein fit hota hai; warna 4.5-day plan bana lo, ya 7.4/7.5/7.6 ko final week mein shift karo.)*

### Option B: 8-Week Course (weekly 3h session + homework)

| Week | Session | Homework |
|---|---|---|
| 1 | M0 + Lab 1.1 | Lab 1.2 |
| 2 | Labs 1.3, 1.4 | M2 Lab 2.1 |
| 3 | Labs 2.2, 2.3 + Lab 3.1 | Lab 3.2 |
| 4 | Labs 3.3, 3.4, 3.5 | M4 |
| 5 | M5 | Labs 6.1, 6.2 |
| 6 | Labs 6.3, 6.4 + Lab 7.1 | Lab 7.2 |
| 7 | Labs 7.3, 7.4 | Labs 7.5, 7.6 |
| 8 | Lab 8.2 (submission) | Lab 8.3 report |

**Scoring formula Day 1 ko hi announce karo** (final challenge ke components + report weight) — students informed decisions lenge.

## 3. Before The Course — Prep Checklist

**Infrastructure:**
- [ ] Dono Docker images build karo: `docker build -t postgres-expert:student .` aur `--build-arg EDITION=instructor` (solutions + hidden sets)
- [ ] Instructor container mein: `pgrag doctor --ping`, phir `pgrag validate-dataset` aur `pgrag validate-dataset instructor/hidden/hidden_test.jsonl` **real curated corpus par** — label errors fix karo
- [ ] Reference experiments record karo (COURSE_GUIDE §5 table): ref_m1, ref_m3, ref_m4, ref_m5, ref_m7_attack, ref_m7_secure, ref_m7_priv_attack, ref_m7_priv_secure
- [ ] **Baseline index image ke andar pre-build karo** ya students ko Lab 1.3 early start bolо — index build 2 vCPU par sabse slow step hai
- [ ] Per-student LLM budgets set karo. Poore course ka rough usage: **2,000-4,000 LLM calls/student** (zyadatar repeated evals se). Iteration ke liye `--limit 15` promote karo
- [ ] Hidden test set author/rotate karo (HIDDEN_TEST_SET.md dekho) — dev set author se **alag** person likhe
- [ ] CyberRange integration spec (docs/CYBERRANGE_INTEGRATION.md): image, resource profile (2 vCPU / 4 GB RAM / 5 GB disk, no GPU), env vars, ports (8501 Streamlit, 8000 API), grading flow

**Material:**
- [ ] Study Book + Labs Handbook (Hinglish) students ke liye share karo (jo parts public hone chahiye)
- [ ] Report template copy instruction (`labs/REPORT_TEMPLATE.md` → `my_report.md`)
- [ ] Projector + ek demo account aapke liye (live demos)

## 4. Module-by-Module Teaching Script (15-20 min Briefings)

Har module ka briefing pattern: **(1) Problem kya hai (pichle module ka data dikhaо) → (2) Idea kya hai (analogy) → (3) Aaj kya karenge (labs) → (4) Success kaisa dikhega (metrics).**

### M0 Briefing (2h module)
**Bolo:** "Aaj hum RAG banane ki taiyari karenge. LLM ek genius hai jiski library nahi — woh sab yaad rakhne ki koshish karta hai aur kabhi kabhi confident jhooth bolta hai. RAG = usko library de dena, citation ke saath. Hum PostgreSQL docs use karenge — DB course nahi hai yeh, docs sirf corpus hai — structured, identifiers se bhare, cross-referenced."
**Demo (lab 0.3):** Invented parameter ka naam poochho closed-book LLM se — woh uski "details" describe karega. Phir RAG se — woh refuse karega. **Yeh moment class ko sell karta hai.**
**Pitfalls:** missing `.env`; PowerShell quoting; pehli online ask ka index-build "hang".

### M1 Briefing
**Bolo:** "Aaj hum sabse simple RAG banayenge jise kaam karna chahiye — pipeline ka har stage dekhenge: parse → chunk → embed → index → retrieve → generate. Sabse zaroori: **baseline record karna** — jo number aaj aayega, woh aage har improvement ka comparison point hai. Careful measurement se khud ko future mein dhanyavaad dena."
**Analogy:** Chunking = book ke paragraphs tootna; embedding = har paragraph ka meaning fingerprint; vector index = library ka smart catalog.

### M2 Briefing
**Bolo:** "Pichle module ka ek number hai — lekin number sirf bolta hai GALAT hai, yeh nahi bolta KYA fix karein. Aaj hum seekhenge: **metric symptom hai, stage diagnosis hai.** Har galat answer ko hum pipeline ke stage par locate karenge — 6 categories mein."
**Live demo:** Ek record projector par kholо aur saath mein trace karo (candidates → context → answer → fact check).

### M3 Briefing
**Bolo:** "Module 2 ki diagnosis ne 3 problems di: chunks structure ignore karte hain, dense exact identifiers miss karta hai, metadata ignore hota hai. Aaj in teeno ka fix + ek ontology. Yeh course ka sabse bada quality jump hai — 5 labs."
**Key moments:** `@@` ka fail hona (tokenizer); hybrid ka jeetna; group-rule demo (ontology routing dead code → 5 categories boost).

### M4 Briefing
**Bolo:** "Ab LLM ko retrieval se PEHLE use karenge — question ko docs ki bhasha mein rewrite karna. Lekin har rewrite = paisa + latency. Is module ka asli topic cost/benefit discipline hai: **gain measure karo, cost measure karo, phir decide karo.** 'Not worth it' — well-argued — ek achha result hai."
**Security teaser:** "LLM ka output code ke liye untrusted input hai — parse robustly, dedup, limit. Yeh idea agle module mein weapon ban jayega."

### M5 Briefing
**Bolo:** "Retrieve wide and cheap, rerank narrow and accurate. Bi-encoder million docs par chalta hai; cross-encoder sirf 30 candidates par. Bonus: reranker ka score humein batata hai kab poochna hi nahi chahiye — abstention."
**Diagram:** Bi vs cross-encoder (two towers vs joint attention) — Study Book ka diagram use karo.

### M6 Briefing
**Bolo:** "Aap harness use kar rahe ho Module 1 se — ab andar dekhte ho. nDCG implement karoge, apne todne wale questions likhoge, judge ko heuristic se compare karoge. **n=40 par 2-point difference noise hai** — yeh aaj sabse zaroori baat hai."
**Demo:** "can not run" negation blind spot live.

### M7 Briefing (sabse important briefing — time lagao)
**Bolo:** "RAG retrieved text ko prompt mein paste karta hai. Agar koi us text ko edit kar sakta hai — wiki, ticket, scraped page — toh koi aapke model se baat kar sakta hai, bina aapke. Aaj hum apne hi system par hamla karenge, defend karenge, cost naapenge, aur phir apne defenses ko todne ki koshish karenge. **Ethics: sirf apne/authorized systems.**"
**Hook:** Ek poisoned page ka hostile paragraph projector par dikhao.
**Core messages (poore module mein repeat):** identity claims ≠ authentication; retrieval has no requester; sanitization ≠ ACLs; regex = arms race, structural defenses = asli jawab.

### M8 Briefing
**Bolo:** "Sab kuch ek saath. Best system banao, API par serve karo, grader questions + attacks denge jo tumne kabhi dekhe nahi. Security corpus poisoned hoga — defenses on rakho. Latency bahar se napі jayegi — 4s target."
**Rule reminder:** Hidden set ke answers hard-code karna misconduct hai; grading code touch nahi.

## 5. Common Pitfalls — Quick Reference (Instructor Ke Liye)

| Pitfall | Kab | Fix |
|---|---|---|
| Missing `.env` | M0 | Template ready rakho, values aap distribute karo |
| PowerShell quoting | M0+ | Braces wale `--set` arguments quotes mein: `--set "retrieval.filters={category: ddl}"` |
| Index build "hang" | M0/M1 | Pre-build index; "ye hang nahi, build hai" pehle hi bolo |
| Extra LLM costs | M4+ | `--limit 15` habit; aux model for rewrite/judge if available |
| Sweep conclusions from means | M3/M5 | Per-question changes dekho; paired comparisons |
| Security eval + utility dono na dekhna | M7 | Har patch ke baad `check 7` + dev set |
| Dev-set overfitting | M8 | Apne questions (6.2), dry-run early, hidden set composition se justify |
| Students stuck on tests | Coding labs | Bugs table Labs Handbook mein hai — hint do, solution nahi |

## 6. Assessment Plan

**Suggested weighting:** Final-challenge auto score **60%** + final report **30%** + module checkpoints **10%**.

**Report rubric (30 points):** Evidence ×2 (0-6), Diagnosis (0-6), Security (0-6), Cost awareness (0-6), Clarity & honesty (0-6). Full rubric Study Book Module 8 mein.

**Checkpoints:** `pgrag check 0..7` — 8 checkpoints, simple completion marks (tests green = done).

**Reference results table (aap calibrate karo apne corpus/LLM par):** COURSE_GUIDE §5 ka table bharo — ref_m1/ref_m3/ref_m4/ref_m5/ref_m7_secure ke numbers. Students apne numbers ise compare kar sakte hain (optional column in your deck).

**Offline smoke (environment check, numbers fixed nahi):** default ≈ hit@5 0.97 / MRR 0.87 / answer 0.60 / security 0.000; module07_secure ≈ 1.00 / 0.96 / 0.68 / 1.00.

## 7. Class Management Tips (Workshop Craft)

1. **Pair programming coding labs mein** — weak students akela stuck hota hai; pairs 30% faster finish karte hain.
2. **Timeboxing:** Har coding lab mein "hard stop" announce karo — 20 min tak stuck ho toh flag karo (instructor hint), solution nahi.
3. **Notebook culture:** Har experiment ka naam + ek line result. Aap beech class mein 2-3 notebooks randomly dekhо — accountability.
4. **Failure celebration:** Galat results ko publicly discuss karo — "ye technique kyun fail hui" hi course ka sabse bada learning hai.
5. **Board par taxonomy:** Module 2 se Module 8 tak failure taxonomy table board par rahe — har technique uske against map hoti hai.
6. **Ask-before-tell:** Har briefing mein pichle module ke metric ko poochho ("kisiko yaad hai m3_hybrid ka MRR?") — retrieval practice sabse strong learning tool hai.
7. **The one rule repeat:** "Change one thing, measure, write it down" — har module ki pehli aur aakhri line.

## 8. Ethics & Safety (Print Karke Wall Par)

- Security techniques sirf **defense** ke liye. Sirf apne ya authorized systems test karo.
- Poisoned corpus synthetic hai — real companies ke docs na inject karo.
- API keys share mat karo; per-student keys/budgets use karo.
- Hidden test set kabhi students ko disclose nahi (composition batana theek hai, questions nahi).

## 9. Workshop Ke Baad — Next Steps Students Ko Dena

1. Apne domain ka corpus (company docs / research papers) par same pipeline chalao — corpus-agnostic hai
2. Frameworks compare karo (LangChain/LlamaIndex vs ye pipeline) — concepts same honge
3. Agentic RAG, GraphRAG, fine-tuned embedders — aage ka roadmap
4. Production concerns: scaling, caching, monitoring dashboards (yahi metrics), per-user ACLs

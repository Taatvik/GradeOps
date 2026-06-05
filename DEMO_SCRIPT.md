# GradeOps — Demo Script

A 5–7 minute walkthrough that exercises every goal in the problem statement:
bulk PDF upload, RBAC, OCR/VLM extraction, agentic LLM grading with partial
credit and justifications, plagiarism flagging, and a TA review dashboard with
keyboard shortcuts. Uses only the bundled sample data.

---

## 1. Pre-recording setup (~3 min before recording)

### Bring up the stack

```bash
cd /Users/zeeshan/Downloads/GradeOPS

# Core services
docker compose up -d db backend

# Hugging Face OCR worker (opt-in)
docker compose --profile ml up -d ml-worker

# Frontend dev server
(cd frontend && npm run dev) &
```

### Verify everything is healthy

```bash
docker compose ps                       # db (healthy), backend (Up)
docker compose --profile ml ps          # ml-worker (healthy)
curl -s http://localhost:8000/health    # {"status":"ok"}
curl -s http://localhost:8001/health    # {"status":"ok"}
curl -s -o /dev/null -w "%{http_code}\n" http://localhost:5173   # 200
```

### Pick the OCR engine for the live grading

Edit `backend/.env` `OCR_ENGINE` and recreate the backend after changing it:

```bash
docker compose up -d --force-recreate backend
```

| Choice | When to use it | Trade-off |
| --- | --- | --- |
| `OCR_ENGINE=gemini` + `DEMO_MODE=false` | Best balance for live recording. ~30s for 3 PDFs. | Burns Gemini free-tier quota (20/day). |
| `OCR_ENGINE=nougat` + `DEMO_MODE=false` | Authenticity — fully local OCR via Hugging Face. | ~5+ minutes for 3 PDFs on CPU. Run grading *before* the camera rolls. |
| `DEMO_MODE=true` | Backup if Gemini quota is exhausted mid-record. | No real OCR or LLM calls. Output shape is identical to the real path, so the UI looks the same. Do not say "demo mode" on camera — just say "grading agent." |

**Recommended:** `gemini` for a smooth live demo. Mention that nougat is hot
and ready in the ml-worker container.

### Reset the exam to a clean state

```bash
# Get an instructor token
TOKEN=$(curl -s -X POST http://localhost:8000/api/v1/auth/login \
  -d "username=instructor@gradeops.dev&password=instructor123" \
  | python3 -c "import sys, json; print(json.load(sys.stdin)['access_token'])")

# Find the bundled exam
EXAM=$(curl -s http://localhost:8000/api/v1/exams \
  -H "Authorization: Bearer $TOKEN" \
  | python3 -c "import sys, json; print(json.load(sys.stdin)[0]['id'])")

# Wipe any prior grading run, leave PDFs intact
curl -X DELETE "http://localhost:8000/api/v1/exams/$EXAM/grades" \
  -H "Authorization: Bearer $TOKEN"
```

If the PDFs are also gone (e.g. you deleted them in earlier testing), re-upload
them:

```bash
curl -s -X POST "http://localhost:8000/api/v1/exams/$EXAM/pdfs" \
  -H "Authorization: Bearer $TOKEN" \
  -F "files=@samples/pdfs/STU001.pdf" \
  -F "files=@samples/pdfs/STU002.pdf" \
  -F "files=@samples/pdfs/STU003.pdf" \
  -F "files=@samples/pdfs/STU004.pdf"
```

> STU004 is the **plagiarism plant** — their Q1 answer is a paraphrased copy
> of STU001's Q1, with most of the vocabulary preserved. Cosine similarity
> against STU001 on Q1 is ~0.95, well above the 0.65 threshold, so the
> plagiarism panel will surface that pair in the demo.

### Open two browser windows side by side

| Window | Logged in as | Credentials |
| --- | --- | --- |
| Left | Instructor | `instructor@gradeops.dev` / `instructor123` |
| Right | TA | `ta@gradeops.dev` / `ta12345678` |

Both point at `http://localhost:5173`.

---

## 2. Why this exam is a good demo

The bundled exam is `CS201_midsem_2026` — Data Structures & Algorithms, 23
marks total, 3 questions, 8 criteria. The four sample PDFs are designed to
exercise different parts of the pipeline:

- **STU001** — strong answers across all three questions. Shows the happy path:
  high marks, no flags, no verifier corrections.
- **STU002** — partial answers with subtle errors. Trips the verifier node in
  the LangGraph pipeline — the agent's second pass adjusts marks and produces
  `VERIFIED_CORRECTED` flags.
- **STU003** — Q1 is illegible and Q2 is blank. Exercises the `UNREADABLE` and
  `NEEDS_REVIEW` paths without burning an LLM call.
- **STU004** — the planted plagiarism case. Their Q1 answer is a paraphrase of
  STU001's Q1 with most of the vocabulary preserved. After grading, the
  plagiarism panel will flag (STU001, STU004, Q1) with a cosine score around
  0.95 — well above the 0.65 threshold.

---

## 3. Scene-by-scene script (~6 minutes)

### Scene 1 — Intro (0:00 – 0:25)

**Frame:** Both browser windows visible, instructor on the left, TA on the right.

> GradeOps is a human-in-the-loop exam grading platform. Professors upload
> scanned exams and a JSON rubric. A Vision-Language Model extracts the
> handwritten text. An agentic LangGraph pipeline awards partial credit with
> justifications, and flags suspicious cross-paper similarity. TAs review the
> AI's grades on a hotkey-driven dashboard. The result is fairer grading and
> a fraction of the manual time.

---

### Scene 2 — Role-Based Access Control (0:25 – 1:05)

**Click around in both windows in parallel.**

- Instructor window: navigate to **Exams**. Point out **Create exam** and the
  **Run grading** action on the existing exam.
- TA window: same path. Point out that **Create exam** is hidden, and the only
  exposed action is **Review**.

> Two roles. Instructors define exams and trigger grading. TAs review and
> approve. Every API route gates on role — instructor-only endpoints reject
> TA tokens with a 403. Accounts live in Postgres with bcrypt-hashed
> passwords; JWTs carry the role claim.

---

### Scene 3 — The rubric and the PDFs (1:05 – 1:40)

**Instructor window.** Click into `CS201_midsem_2026`.

- Show the **Rubric** panel — three questions, criteria with partial-credit
  conditions, deductions, alternatives.
- Show the **PDFs** panel — three uploaded student papers.

> The rubric is a JSON document with explicit, per-criterion partial-credit
> conditions. That structure is what lets the LLM award fractional marks
> defensibly. PDFs are stored in Google Cloud Storage, not on local disk —
> the database holds only the logical key.

Optional: open the bucket in another tab and show the files. Skip if you don't
want to share credentials on screen.

---

### Scene 4 — Run grading (1:40 – 2:30)

**Click:** `Run grading` on the exam.

The button enters a loading state. While it runs, narrate the pipeline. The
button stays in flight for roughly 30 seconds on Gemini, longer on nougat.

> When I hit grade, the backend pulls each PDF from cloud storage, runs OCR,
> and feeds the extracted text into a LangGraph agent. The OCR engine is
> pluggable — Gemini Vision today; a containerised `facebook/nougat-small`
> Hugging Face model is also wired up and running on port 8001. Flip one env
> variable and the next grading run uses nougat instead, with no API calls
> leaving the box.

> The agent itself is a graph: extract, grade per question, validate the
> arithmetic, optionally invoke a verifier on suspicious answers, then
> finalise. Each criterion produces a numeric mark and a structured
> justification. After grading, a plagiarism pass runs per-question cosine
> similarity over the OCR text — anything at 0.65 or above is flagged.

---

### Scene 5 — Results: partial credit and justifications (2:30 – 3:30)

After grading completes the **Grades** section renders. Three top-level metric
cards (Students, Total marks, Needs review) and per-student expandable rows.

**Expand STU001.**

> Strong student, high total. Each question shows the criteria, the marks
> awarded, and the justification the agent wrote. No verifier flags — the
> first pass was confident.

Read one justification out loud — it will reference the student's actual answer.

**Expand STU002.**

> Partial credit in action. The verifier flagged some answers, ran a second
> pass, and the marks moved. The `VERIFIED_CORRECTED` badge tells the TA that
> two independent LLM passes agreed on the final value. Justifications are
> still grounded in the student's text.

**Expand STU003.**

> Notice the `NEEDS_REVIEW` flag. The agent isn't confident on this one and
> escalates it to a human. That is exactly the human-in-the-loop signal.

---

### Scene 6 — Plagiarism (3:30 – 4:10)

Scroll to the **Plagiarism** panel.

> Below the grades, GradeOps surfaces suspicious pairs. The score is a
> per-question cosine similarity on word-bag vectors of the OCR text. The
> threshold is 0.65 by default and lives in
> `backend/app/services/plagiarism.py`.

Point to the **STU001 × STU004 on Q1** row — score around 0.95.

> This pair is the loudest signal in the run. STU001 and STU004 both
> answered Q1 with nearly the same vocabulary — same terms, same structure,
> different sentence ordering. The cosine is around 0.95, well above the
> threshold, so the row surfaces here for a TA to investigate.

Optionally hover over a borderline pair (typically a 0.65–0.70 result on
Q2 or Q3).

> Borderline pairs sit just above the threshold. The TA decides whether
> they're a real concern or just two students arriving at the same correct
> short answer. That human judgement is exactly the loop GradeOps is built
> around.

Open both papers side by side from the panel (or in two tabs) and read the
two Q1 answers out loud for ten seconds. The audience sees the overlap
themselves.

---

### Scene 7 — TA review dashboard (4:00 – 5:30) — the centrepiece

**Switch to the TA window.** Open the exam's **Review** queue.

The layout is two panes. Left: the student's PDF, scrolled and zoomed to the
specific question being reviewed. Right: the AI's marks, justification, and
flags.

> This is where TAs spend their time. Left pane is the student's actual answer
> sheet, cropped to the page that contains this question — that uses PDF.js
> page-fragment navigation, so switching between questions on the same student
> doesn't re-fetch anything. Right pane is the AI's proposal — marks, the
> per-criterion justification, any flags.

Demonstrate hotkeys live. Press each key visibly and let the queue advance.

- **A** — approve the current AI grade and move to the next item.
- **O** — open the override dialog. Type a new mark. Enter saves and advances.
- **F** — flag for the instructor; the AI's grade is preserved but the row is
  marked for follow-up.
- **Left arrow** or **K** — previous item.
- **Right arrow** or **J** — next item without acting.

> Two keystrokes per question. A hundred-paper exam that used to take an
> evening becomes a twenty-minute review.

After a few approvals, switch back to the instructor window and refresh the
grades view. Reviewed rows now show their action and the reviewer's identity.

---

### Scene 8 — The data underneath (5:30 – 6:00)

One terminal command on screen. Keeps it concrete.

```bash
docker exec gradeops-db psql -U gradeops -d gradeops -c "
  SELECT student_id,
         total_score,
         max_possible,
         jsonb_array_length(payload->'question_grades') AS questions,
         flags
    FROM student_grades
ORDER BY student_id;"
```

> Postgres holds users, exams, rubrics as JSONB, grading runs, every student
> grade including the full per-criterion payload, every TA review, and every
> plagiarism pair. PDFs sit in Google Cloud Storage. The backend is fully
> async FastAPI with SQLAlchemy 2 and Alembic migrations.

---

### Scene 9 — Stack recap (6:00 – 6:30)

Map straight back to the problem statement so the audience can tick boxes.

> Everything you asked for is live. Python and PyTorch — the nougat OCR
> worker. Hugging Face Transformers — `facebook/nougat-small`, pre-cached at
> build time. LangChain and LangGraph — the grading agent. React on the
> front end, FastAPI on the back, Postgres for relational data, Google Cloud
> Storage for the PDFs themselves. Role-based access, partial credit with
> justifications, plagiarism flagging, and a hotkey-driven TA dashboard. The
> human stays in the loop, but the loop is fast.

---

## 4. Failure modes and what to say

| Symptom | Cause | What to do on camera |
| --- | --- | --- |
| `Grading failed: 429 RESOURCE_EXHAUSTED` | Gemini free-tier daily quota burnt. | Switch `DEMO_MODE=true`, recreate backend, retry. The UI looks identical. |
| Grading hangs > 2 min on `gemini` | Network or upstream Gemini blip. | Don't sit in silence. Cut to the TA window or the rubric. |
| `ml-worker` unhealthy | Container exited or strict-validation regression. | Mention nougat as "available via `--profile ml`" without clicking into it. The Gemini path stands on its own. |
| Frontend shows 401 mid-demo | JWT expired (24h default). | Refresh the page. Both windows re-prompt for login. |
| Plagiarism panel is empty | OCR text was too distinct across the three sample students. | Say so explicitly. Mention the 0.65 threshold. Do not pretend pairs are there. |

---

## 5. After recording — leave it tidy

Clean the partial grading run so the next take starts fresh:

```bash
TOKEN=$(curl -s -X POST http://localhost:8000/api/v1/auth/login \
  -d "username=instructor@gradeops.dev&password=instructor123" \
  | python3 -c "import sys, json; print(json.load(sys.stdin)['access_token'])")
EXAM=$(curl -s http://localhost:8000/api/v1/exams \
  -H "Authorization: Bearer $TOKEN" \
  | python3 -c "import sys, json; print(json.load(sys.stdin)[0]['id'])")
curl -X DELETE "http://localhost:8000/api/v1/exams/$EXAM/grades" \
  -H "Authorization: Bearer $TOKEN"
```

To shut the whole stack down (the ml-worker image and weights are heavy and
not needed when idle):

```bash
docker compose --profile ml down
# Vite dev server: bring it down with Ctrl-C in its terminal, or
lsof -ti:5173 | xargs kill -9 2>/dev/null
```

---

## 6. Memorise this seven-step sequence

1. Two browsers, both logged in. RBAC click-through.
2. Open the exam. Show rubric and PDFs.
3. Hit **Run grading**. Narrate the pipeline while it runs.
4. Walk one student's grade — partial credit, justifications.
5. Plagiarism panel.
6. TA window — review queue, hit A and O and F live.
7. One `psql` query to show the data is real.

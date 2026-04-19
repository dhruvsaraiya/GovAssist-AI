# PowerPoint Generation Prompt (GovAssist-AI Short Deck)

Paste the following prompt into your slide generation system. It specifies EXACT content only (no design instructions). Do not modify unless necessary.

---
BEGIN PROMPT
---

Create a slide deck with exactly 7 slides total:
Slides 1–5 are the core pitch.
Slide 6 is Appendix A (Architecture).
Slide 7 is Appendix B (Demo Script + JSON example).
Do not add or remove slides. Do not change the order. Use the provided titles verbatim. Preserve bullet ordering. Do NOT add decorative commentary, design advice, extra icons, taglines, or stock phrases beyond what is explicitly given here.

Global content constraints:
- Keep each main slide (1–5) to a maximum of 6 primary bullets (already provided).
- Do not merge, split, or rewrite bullets beyond minor grammatical smoothing.
- Maintain capitalization as given (unless fixing a genuine grammar issue).
- Keep speaker notes separated from slide bullets (use the Notes section).
- Do not introduce any new jargon not present in the source text.
- Where quotes appear, keep the punctuation exactly.
- Do NOT include slide numbers in the visible slide title text itself (only in metadata if your system adds numbers automatically).
- Do not include design instructions (colors, fonts, layouts, shapes). The template already handles that.
- Do not shorten technical terms like “WebView,” “FastAPI,” “JSON,” or “Realtime.”
- Preserve the hyphenation in “real-time” vs “Realtime” exactly as shown in each occurrence below.
- Do not add agenda, summary, or closing slides; only these seven.

Tone guidelines:
- Concise, factual, product/tech-forward.
- Avoid hype adjectives beyond what is already present (e.g., don’t add “revolutionary,” “groundbreaking,” etc.).
- Neutral, confident, solution-focused.

If any content seems redundant, KEEP it anyway; fidelity to source matters more than compression.

====================================================================
SLIDE 1
Title: 1. Problem & Timing
Bullets (verbatim):
- Government forms are confusing, multi-lingual & error-prone
- Users abandon or pay middlemen to navigate paperwork
- Digital infra (India Stack) ready, but UX is not assistive
- LLMs now reliable at structured guidance (perfect timing)
- Opportunity: Conversational, inclusive access to services

Speaker Notes:
Open with a one-line real or illustrative Hindi user quote expressing confusion (e.g. “Mujhe samajh nahi aa raha yeh form kaunsa hai”). Immediately translate to English to highlight pain. Emphasize scale: many citizens face process friction—language, formatting, sequencing. Underscore that timing is driven by maturity of large language models plus the existing India Stack rails (Aadhaar, eKYC, DigiLocker) but front-line user experience is still non-adaptive.

====================================================================
SLIDE 2
Title: 2. Solution (GovAssist-AI)
Bullets:
- Chat-based guide: “Tell me what you need” → suggests exact form
- Summarizes purpose & asks ONE field at a time
- User can ask: “What does this field mean?” anytime (inline Q&A)
- AI spell + validity check before field is locked (reduces rejections)
- Auto‑prefills live form (WebView) as user responds
- Strict JSON contract ensures accuracy & auditability
- Extensible tool calls (open_form, set_field_value, get_next_field)

Speaker Notes:
Stress cognitive load reduction: users see only one actionable step. Highlight inline Q&A for field semantics—eliminates guesswork. The spell/format validation intercepts common rejection causes (name spelling variants, date format). The real-time form prefilling builds trust (visible progress). The strict JSON contract ensures deterministic integration—no free-form hallucinated state. Mention extensibility: additional tools (e.g., list_forms) can be integrated without changing the flow paradigm.

====================================================================
SLIDE 3
Title: 3. Flow & Key Innovation
Bullets:
- Intent → Form suggestion + summary + first question
- Loop: answer → JSON -> field update → next question
- Inline field help: user asks about any field → natural language explanation
- Validation layer: AI normalizes spelling, formats (e.g. dates, names), flags anomalies
- Deterministic schema: prevents hallucinated progress
- Real-time DOM injection = instant feedback
- Designed for multilingual + speech/OCR expansion

Speaker Notes:
Walk through the “loop” explicitly: user intent triggers suggestion; each answer is transformed into a structured JSON payload; validated field updates are written into the live form; next prompt is generated. Emphasize the deterministic contract: backend is the source of truth; the AI is constrained. Real-time DOM injection maintains psychological momentum. Call out future-ready design: multilingual extension and potential OCR ingestion for documents, plus future speech input pipeline.

====================================================================
SLIDE 4
Title: 4. Progress & Roadmap
Bullets:
- Built RN chat UI + form shutter (live embedding)
- FastAPI backend + WS + tool-ready realtime layer (WIP model events)
- Form trigger detection & schemas scaffolded
- Field Q&A + basic spell/format validation prototype integrated (new)
- Next: strengthen validation (regex + AI consensus), session state, full field loop, submission
- Future: voice, OCR, multilingual, analytics, rejection reason feedback loop

Speaker Notes:
Clarify current build: vertical slice spanning UI → backend → (initial) AI integration scaffolding. The tool-ready realtime layer is in progress—foundation for streaming and function calls. Field schemas currently define ordering and required fields. Validation is early but demonstrates normalization approach. “Next” items are short-term deliverables; “Future” indicates expansion vectors. Emphasize disciplined phasing: reliability and correctness before breadth.

====================================================================
SLIDE 5
Title: 5. Impact & Ask
Bullets:
- Reduces abandonment & dependency on agents
- Fewer form rejections (spell / format pre-checks)
- Scales to any gov / banking / onboarding form
- Inclusive: local language + voice path lowers barrier
- Ask: Feedback + access to additional form schemas + pilot intros
- Vision: “Paperwork becomes a conversation.”

Speaker Notes:
Link impact to measurable outcomes: decreased turnaround time, fewer resubmissions. Stress that schema-driven approach generalizes beyond government to financial onboarding. The “Ask” is intentionally specific: need real form schema diversity to harden validation, and introductions for pilot environments. Reiterate mission/vision line verbatim at close for emotional resonance.

====================================================================
SLIDE 6 (Appendix A)
Title: A. Architecture (Appendix)
Bullets:
- Frontend (React Native) ↔ Backend (FastAPI WS)
- Azure OpenAI Realtime (reasoning, field Q&A, validation suggestions)
- Validation Module: rule + AI hybrid (spelling, date, range checks)
- Form Schemas (JSON) drive order & validation
- Session Manager (planned) → state & progress
- (Future) OCR / Speech modules plug into same loop

Additional Text Block (place on slide after bullets; do not remove code fences):
```
[User Chat] --WS--> [FastAPI Orchestrator] --prompt--> [LLM]
      ^                  |                        /- Validation (rules+AI)
      |                  +--(schemas/state)------/ 
      |--DOM injection<-- Form WebView <---------+
      |                (Q&A requests)------------>
```

Speaker Notes:
Explain that the orchestrator mediates model prompts, ensuring only validated structured outputs progress. The validation module combines deterministic rules (regex for date, allowed character sets) plus AI suggestions for normalization. Session manager (planned) will allow resumable workflows and analytics. OCR and speech are parallel ingestion channels that map into the same structured field capture pipeline. Emphasize that the architecture isolates the model from directly mutating authoritative form state—backend enforces consistency.

====================================================================
SLIDE 7 (Appendix B)
Title: B. Demo Script (Appendix)
Content Format:
First section: Numbered demo steps (1–8) exactly as below.
Second section: Timing suggestion lines.
Third section: JSON contract example code block.

Numbered Steps:
1. Type: “I want to update my Aadhaar details.”
2. Assistant returns form link → shutter opens form
3. Assistant asks: “What is your full name?”
4. User: “Kishn Paatel” → AI suggests corrected: “Kishan Patel” (accept)
5. User asks: “What does ‘DOB’ mean?” → Assistant: “Date of Birth (format DD/MM/YYYY)”
6. Enter date; validation confirms format & range
7. Show JSON contract snippet + highlight validated field
8. Summarize: "Guided + clarified + validated in real time."

Timing Suggestion (bulleted list, keep order):
- 0:00–0:30 Problem
- 0:30–1:05 Solution
- 1:05–1:40 Flow & Innovation
- 1:40–2:15 Progress & Roadmap
- 2:15–2:45 Impact & Ask
- 2:45–3:45 Demo with Q&A + validation

JSON Contract Example (exact code block; do not alter formatting):
```json
{
  "field": {"id": "applicant_name", "value": "Kishan Patel", "confidence": 0.94, "normalized": true},
  "next": {"id": "dob", "question": "What is your date of birth?", "hint": "DD/MM/YYYY" }
}
```

Speaker Notes:
Advise presenter to simulate AI latency briefly to show streaming viability if full realtime not active. Highlight correction (“Kishn Paatel” → “Kishan Patel”) as tangible value. Reinforce that normalization and clarification reduce rejection rates. Encourage ending with the vision line to transition into Q&A.

====================================================================
Validation & Consistency Rules (apply automatically—do NOT display on slides):
1. Preserve all punctuation in quotes.
2. Do not expand abbreviations (DOB stays DOB).
3. Do not insert trademarks or logos.
4. Do not append “Thank You” or extra closing slide.
5. Do not add agenda or summary slide.
6. Maintain the hyphenation in “tool-ready realtime layer” exactly where it appears.
7. Preserve arrow symbols (→) and ASCII diagram spacing.
8. Do not paraphrase “Paperwork becomes a conversation.” — keep it exact.
9. Ensure no slide exceeds its provided bullet list; no extras.

If any system constraint conflicts with these rules, prioritize content fidelity over stylistic normalization.

END OF SPECIFICATION. Generate the seven slides accordingly without deviation.

---
END PROMPT
---

## Short Prompt (<=2000 chars)

Use this minimal version when a concise specification is required. Keep both versions; do not modify original above.

---
BEGIN SHORT PROMPT
---
Generate exactly 7 slides (no more, no fewer). Use these titles and bullets verbatim. No design/layout/style instructions. No extra slides, agenda, or closing. Keep punctuation and quotes. Do not add, merge, or reorder bullets. Place anything after “JSON:” inside a code block. Speaker notes not required.

Slide 1: 1. Problem & Timing
- Government forms are confusing, multi-lingual & error-prone
- Users abandon or pay middlemen to navigate paperwork
- Digital infra (India Stack) ready, but UX is not assistive
- LLMs now reliable at structured guidance (perfect timing)
- Opportunity: Conversational, inclusive access to services

Slide 2: 2. Solution (GovAssist-AI)
- Chat-based guide: “Tell me what you need” → suggests exact form
- Summarizes purpose & asks ONE field at a time
- User can ask: “What does this field mean?” anytime (inline Q&A)
- AI spell + validity check before field is locked (reduces rejections)
- Auto‑prefills live form (WebView) as user responds
- Strict JSON contract ensures accuracy & auditability
- Extensible tool calls (open_form, set_field_value, get_next_field)

Slide 3: 3. Flow & Key Innovation
- Intent → Form suggestion + summary + first question
- Loop: answer → JSON -> field update → next question
- Inline field help: user asks about any field → natural language explanation
- Validation layer: AI normalizes spelling, formats, flags anomalies
- Deterministic schema prevents hallucinated progress
- Real-time DOM injection = instant feedback
- Multilingual + speech/OCR expansion ready

Slide 4: 4. Progress & Roadmap
- RN chat UI + form shutter built
- FastAPI backend + WS + tool-ready realtime layer (WIP)
- Form trigger detection & schemas scaffolded
- Field Q&A + basic spell/format validation prototype (new)
- Next: stronger validation, session state, full loop, submission
- Future: voice, OCR, multilingual, analytics, rejection feedback

Slide 5: 5. Impact & Ask
- Reduces abandonment & dependency on agents
- Fewer form rejections (spell / format pre-checks)
- Scales to any gov / banking / onboarding form
- Inclusive: local language + voice lowers barrier
- Ask: Feedback + more form schemas + pilot intros
- Vision: “Paperwork becomes a conversation.”

Slide 6: A. Architecture (Appendix)
- Frontend (React Native) ↔ Backend (FastAPI WS)
- Azure OpenAI Realtime (reasoning, Q&A, validation)
- Validation Module (rules + AI)
- Form Schemas (JSON) drive order & validation
- Session Manager (planned)
- Future OCR / Speech modules
Diagram:
[User Chat]→[FastAPI Orchestrator]→[LLM]
   ↑            |         └─ Validation
   |            └─ Schemas/State
   └─DOM inject←Form WebView (Q&A loops)

Slide 7: B. Demo Script (Appendix)
1 “I want to update my Aadhaar details.”
2 Assistant returns form link; form opens
3 Asks: “What is your full name?”
4 User: “Kishn Paatel” → corrected to “Kishan Patel”
5 User: “What does ‘DOB’ mean?” → “Date of Birth (format DD/MM/YYYY)”
6 Enter date; validation passes
7 Show JSON snippet + highlight validated field
8 Summary: “Guided + clarified + validated in real time.”
JSON:
```json
{ "field":{"id":"applicant_name","value":"Kishan Patel","confidence":0.94,"normalized":true},
  "next":{"id":"dob","question":"What is your date of birth?","hint":"DD/MM/YYYY"} }
```
---
END SHORT PROMPT
---

# GovAssist-AI Pitch (<=2000 chars)

## 1 Problem
Forms confusing; multi‑lingual errors. Users abandon or pay agents. India Stack ready; UX not. LLMs stable for structured guidance. Opportunity: conversational inclusive access.

## 2 Solution
Intent chat → right form. Summaries + one field at a time. Inline field help Q&A. AI spell/format check before lock. Live WebView prefills. Strict JSON contract. Tools: open_form, set_field_value, get_next_field.

## 3 Flow & Innovation
Intent → suggest+summary+Q1. Loop: answer → JSON → update → next. Inline explain any field. Validation normalizes names/dates; flags anomalies. Deterministic schema stops hallucination. Real‑time DOM injection feedback. Multilingual / speech / OCR ready.

## 4 Progress & Roadmap
Built RN chat + form shutter; FastAPI WS layer; trigger detection + schemas. Added field Q&A + basic validation. Next: stronger validation (regex+AI), session state, full loop, submission. Future: voice, OCR, multilingual, analytics, rejection feedback.

## 5 Impact & Ask
Lower abandonment + agent reliance. Fewer rejections (pre‑checks). Scales to gov / banking onboarding. Inclusive: local language + voice. Ask: feedback, more schemas, pilot intros. Vision: “Paperwork becomes a conversation.”

## A Architecture
RN Frontend ↔ FastAPI WS ↔ Azure Realtime. Validation (rules+AI). JSON Schemas drive order. Planned session manager. Future OCR / Speech.
Diagram:
[User]→WS→[Backend]→[LLM]
 ↑      | \__Validation
 |      \__Schemas/State
 └─DOM inject←WebView (Q&A)

## B Demo
1 “Update my Aadhaar details.”
2 Form link opens.
3 “Full name?” → typo “Kishn Paatel” → corrected.
4 “What is DOB?” → “Date of Birth (DD/MM/YYYY)”.
5 Enter date → passes.
6 Show JSON snippet.
7 Summary: guided, clarified, validated.
JSON:
{"field":{"id":"applicant_name","value":"Kishan Patel","normalized":true},"next":{"id":"dob","question":"What is your date of birth?","hint":"DD/MM/YYYY"}}

---
github: alex-bugnar
name: Alex Bugnar
---

Developed full AI agents, Agentic Systems & LLM Integration (AWS Bedrock, Python); Large-Scale Data Engineering & Platform Architecture (Snowflake, Kafka, Debezium), Cloud & Distributed Systems (AWS, Kubernetes, Python, Node, React). 

13+ years Engineering Leadership (teams up to 20 people, EM @ Sage Intacct), 2x Founder (OX Origin — https://oxorigin.com/products/tdc, Planoramic — https://www.planoramic.io/), MBA Imperial College London


Am un agent AI full, cu interfata UI, fully functional, din care se pot refolosi componente:

Arko e un copilot în română pentru achiziții publice pe proiecte de arhitectură. Primăriile, arhitecții și ofertanții pun întrebări, iar aplicația răspunde din legi și, când e cazul, din documentația de atribuire sau din fișierele atașate la chat.

RAG: Textele sunt tăiate în bucăți, transformate în vectori (Cohere Embed pe Bedrock) și stocate în Postgres + pgvector. La o întrebare, modelul apelează unelte (search_laws, search_project_docs, search_user_uploads) și primește doar fragmentele relevante, cu citare. Legile au și istoric: se poate căuta forma consolidată de la o anumită dată.

Extracția legilor vine de pe legislatie.just.ro. SOAP-ul dă doar metadata (tip, număr, titlu, dată). Textul real se ia din HTML-ul paginii actului: se aruncă meniul, scripturile și notele de modificare, se păstrează corpul consolidat, se taie pe articole. Se salvează toate formele din istoric, plus graful de amendamente. Un act citat care nu e în catalog se poate citi live, doar pentru chat-ul curent, fără să intre în index.

Se poate porta motorul comun: chunking, embed, căutare cosine în pgvector, extractori PDF/DOCX, ingest, adaptorul pt portalul legislatie.just.ro, tăierea pe articole, consolidările și citările românești.
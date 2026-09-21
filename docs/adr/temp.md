ADR optional, bukan dokumen wajib

-> ADR berguna kalau kita menghadapi keputusan architecture yang:
    1. sulit diubah
    2. punya beberapa alternatif masuk akal
    3. kemungkinan akan ditanyakan lagi nanti

misal -> Should analysis run synchronously or as background jobs?
alternatif ->   A. synchronous API
                B. Celery
                C. RQ
                D. serverless job


contoh: 

ADR-001
Statistical engine, not LLM, is authoritative for calculations.

ADR-002
Synchronous vs asynchronous analysis processing.

ADR-003
Local/open-source LLM vs external AI provider.

ADR-004
Dataset persistence strategy.

contoh: 

    ADR-002 — Use Background Jobs for Dataset Analysis

    Status
    Accepted

    Context
    Dataset analysis may require several seconds or minutes.

    Options
        1. synchronous API request
        2. background worker

    Decision
    Use background processing.

    Reason
    Avoid request timeout and allow progress tracking.

    Consequences
    Requires job state management and additional infrastructure.

-> Jangan membuat ADR dari semua keputusan

Kalau semuanya dibuat ADR:

    ADR-001 Python
    ADR-002 FastAPI
    ADR-003 React
    ADR-004 Tailwind
    ADR-005 pytest
    ADR-006 Docker
    ADR-007 VS Code

-> itu berubah menjadi administrasi yang tidak berguna.
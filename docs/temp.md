PRD
Apa dan kenapa produk dibuat? (WHY / WHAT)
        ↓
SRS
Apa tepatnya yang wajib dilakukan sistem? (WHAT EXACTLY)
        ↓
Analysis Design
Bagaimana logika analisis mengambil keputusan? (ANALYTICALLY HOW)
        ↓
Technical Design
Bagaimana software menjalankan requirement dan logika tadi? (TECHNICALLY HOW)
        ↓
Implementation Plan
Dalam urutan apa kita membangunnya? (WHEN / IN WHAT ORDER)




PRD

Feature:
Automated relationship analysis.

        ↓

SRS

FR-REL-001
The system shall analyze relationships between
eligible variables.

        ↓

Analysis Design

Numerical × Numerical
→ Pearson / Spearman based on defined rules.

        ↓

Technical Design

RelationshipAnalyzer component implements
relationship analysis.

        ↓

Implementation Plan

Milestone 3:
Implement RelationshipAnalyzer.
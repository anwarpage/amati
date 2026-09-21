docs/
└── diagrams/
    ├── c4-context.svg
    ├── c4-container.svg
    ├── c4-component-analysis-engine.svg
    ├── system-architecture.svg       ← diagram Anda ini
    ├── data-flow-diagram.svg         ← DFD sebenarnya
    └── database-erd.svg

| Diagram      | Menjawab                                           |
| ------------ | -------------------------------------------------- |
| C4 Context   | Siapa berinteraksi dengan sistem?                  |
| C4 Container | Sistem besar terdiri dari aplikasi/service apa?    |
| C4 Component | Bagaimana bagian penting dipecah menjadi komponen? |
| Data Flow    | Bagaimana data bergerak dan diproses?              |
| ERD*         | Bagaimana data persistent disimpan?                |

ERD

Baru dibuat kalau sistem memang memiliki database/persistence yang cukup berarti.

Kalau MVP ternyata tidak membutuhkan akun, histori analysis, metadata dataset, atau report persistence, ERD bisa sangat sederhana atau bahkan belum diperlukan.
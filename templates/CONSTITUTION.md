# Project constitution
1. Modular monolith first; extraction needs measured evidence.
2. Dependencies point inward; domain imports nothing technical.
3. PostgreSQL default; every extra store justified in an ADR.
4. Placement by ownership; cross-module access via contracts only.
5. Spec + ripple + council before irreversible decisions; verify before done.

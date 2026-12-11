# Cryptolab — Intelligent Cryptography & Cryptanalysis System

A redesigned, modular educational project based on the supplied architecture brief. It is a **refactor-ready implementation scaffold**, not a claim that every proposed capability is complete. The uploaded conversation describes the earlier Stage 1 codebase but does not include its source files, so this package cannot literally merge or preserve code that was not supplied. Copy the existing implementation to a backup before migrating any of it into this structure.

## Included now

- Three-mode React dashboard: **Encrypt & Protect**, **Analyze & Attack**, **Compare & Evaluate**.
- FastAPI backend with `/api/encrypt`, `/api/decrypt`, `/api/analyze`, `/api/security`, `/api/compare`, `/api/ciphers`, and `/api/health`.
- Shared cipher interface and registry.
- Implemented educational classical ciphers: Caesar, Affine, Vigenère, Rail Fence, Monoalphabetic substitution, and Columnar Transposition.
- Text statistics: entropy, index of coincidence, letter frequencies, repeated trigrams.
- Attack knowledge-base entries, applicability status, and transparent heuristic suitability ordering.
- Educational security indicator with explicit limitations.
- Initial cipher unit tests.
- JSON export of the current result.

## Not yet implemented (do not present as completed)

- Automated cipher detection / trained ML classifier.
- Execution of Kasiski, Friedman, substitution-search, Playfair, Hill, and comprehensive transposition attacks.
- Playfair and Hill cipher implementations.
- Attack-result consensus/key recovery across multiple executed attacks.
- PDF report generation, authentication, persistent experiment history, production deployment hardening.

The analysis API can list attack candidates for a selected suspected cipher, but it does **not** execute every listed attack. Suitability percentages and security scores are demonstrative heuristics, not calibrated probabilities or validated cryptographic measurements. Do not claim that the system has cracked a message unless an implemented attack actually recovers it and validation succeeds.

## Requirements

- Python 3.10+
- Node.js 18+

## Run backend

From the `backend` directory:

```bash
python -m venv .venv
# Windows PowerShell: .venv\Scripts\Activate.ps1
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```

API docs: http://127.0.0.1:8000/docs
Health check: http://127.0.0.1:8000/api/health

## Run frontend

In a second terminal, from `frontend`:

```bash
npm install
npm run dev
```

Open the local URL printed by Vite (usually http://localhost:5173). Set `VITE_API_URL` if your backend is hosted elsewhere, for example in `frontend/.env.local`:

```env
VITE_API_URL=http://127.0.0.1:8000
```

## Run tests

From `backend`:

```bash
pytest -q
```

## Refactor / implementation roadmap

1. Back up the current Stage 1 repository and run its existing tests.
2. Move the existing Caesar, Affine, and Vigenère functions behind `app/ciphers/base.py`'s common interface; compare outputs against the old version.
3. Port and expand existing feature calculations into `app/analysis/`.
4. Port the existing Caesar attack and build an attack registry with explicit `implemented`, `applicable`, `limited`, and `not_implemented` states.
5. Add automated tests for every cipher, key validation, Unicode/punctuation handling, and round-trip behavior.
6. Implement actual attack algorithms before enabling “Run selected” or “Run all applicable” UI controls.
7. Add evidence-based cipher detection and calibrated ranking only after assembling a labelled evaluation corpus.
8. Add report generation, experiment history, deployment, and security hardening.

## Security warning

This project is for education and research. Classical ciphers are not suitable for protecting modern sensitive data. Use modern, vetted cryptographic libraries and protocols for real systems. Never expose this development API to the public internet without appropriate security controls.

# NUCA-XOR4 — Compact reproducibility repository

**NUCA-XOR4: A Keyed 2D Non-Uniform Cellular Automaton Keystream Generator with Separable Spatial XOR Extraction**

Hiriyanna G. S., Jalesh Kumar, Devaraj F. V.  
Department of Computer Science and Engineering, Jawaharlal Nehru New College of Engineering, Shivamogga, India.

Research code, experimental configurations, test vectors and recorded evidence accompanying the revised manuscript. Release candidate, December 2026. The generator is a research design, not a production cryptographic library.

## Generator
A 256-bit key is mapped by SHA-256 to a 16 × 16 toroidal CA state (MSB-first row-major). The synchronous non-uniform CA uses six public Boolean rules, a fixed spatial arrangement and a 256-update burn-in. Each subsequent state yields one bit by XOR of cells (4,4), (4,12), (12,4), (12,12), using zero-based coordinates. The first bit is obtained after update 257. No nonce mechanism is evaluated. Statistical results do not establish cryptographic security.

## Start here
- [Reproduction guide](REPRODUCE.md) — quick checks, restoration and experiment steps.
- [Python reference generator](historical/core/src/generate_final_keystream.py) — frozen implementation, with the rule pool and arrangement in the same source directory.
- [Packed C implementation](experiments/E8A/v2_packed/) — optimized generator and fixed configuration.
- [Canonical test vectors](experiments/E8A/validation/task7_keystream/canonical_test_vectors.md).
- [Evidence index](docs/EVIDENCE_INDEX.md) — original paths, available after restoration when not directly visible.
- [Final comparison results](experiments/E7E_smallcrush/e7e_updates/E7E_final_results.json).
- [Formal throughput results](experiments/E8B/E8B_results.json).
- [Long-output results](experiments/E8C/E8C_results.json).
- [Analytical consolidation](experiments/E8D/E8_master_results.json).

## Organization

| Directory | Contents |
| --- | --- |
| historical/core/ | Original generator, rules, arrangement, tests and key experiments |
| experiments/ | E1–E8D scripts, configs, reports and main results; final SmallCrush completion |
| evidence/ | Compressed remaining archived records and input data, organized by phase |
| tools/ | Integrity and recorded-result checks; archive restoration |
| docs/ | Evidence index, provenance, release limitations and file manifests |

The full source and evidence paths are preserved, except for large deterministic streams from E3, E4 and E8C and the duplicated E8C concatenated STS input. Their regeneration procedures and original SHA-256 digests are listed in [OMITTED_REGENERABLE_FILES.csv](docs/OMITTED_REGENERABLE_FILES.csv). The original *nondeterministic* fair-reference population is retained in two evidence archives. No experimental results or generator programs were changed.

## Quick verification

From the extracted repository root (Linux, Python 3, GCC):

```bash
python3 tools/verify_integrity.py
python3 tools/verify_recorded_results.py
python3 -m venv .venv
. .venv/bin/activate
python -m pip install -r historical/core/requirements.txt
PYTHONDONTWRITEBYTECODE=1 python tools/verify_vectors.py
```

Full batteries require external tools and substantially more computation. Follow the reproduction guide.

## Results precedence and release conditions

Final E7E SmallCrush completion supersedes interim totals; E8B gives corrected formal throughput; E8C gives long-output results; E8D gives analytical consolidation. The 2026 combined-CA comparison is Bhuvaneswari A and Kamalika Bhattacharjee (arXiv:2603.19656v1), distinct from the Arumugam and Bhattacharjee paper. See the original [README](docs/ORIGINAL_README.md) for details.

Before public upload, confirm author approval, third-party redistribution rights and the confidentiality review described in the [release checklist](docs/RELEASE_CHECKLIST.md). All included keys are experimental test material.

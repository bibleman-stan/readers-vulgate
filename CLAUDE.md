# Latin Vulgate Reader — Claude Code Instructions

**Work here. Do not hand off.** (Until 2026-11-30 this file told sessions to hand
off to a user-home orchestrator at `C:\Users\bibleman\`; that orchestrator was
retired in the 2026-06-28 repo-autonomy reorganization and no longer exists.)

**STATUS: substrate-assembly phase. NO ATU/sense-line work until the Latin textual fabric
reaches parity** (see `README.md` + `~/repos/atu-method/3-implementation/substrate.md` — the Textual Fabric Doctrine). Fabric first.

> **What is actually deployed (verified 2026-11-30 — the status line above is kept verbatim, but it predates the deploy):** vulgate-reader.com is **live with v1.5 ATU lines for the New Testament** on gold syntax (UD_Latin-PROIEL) — site built `ef48066` (2026-05-28), first calibration overrides `9b8d9b6` (2026-06-03, Matthew, 7 survivors). The OT is not built (no gold substrate — parked). Whether the status line or the deploy is the intended state is Stan's call; see `atu-method/2-evidence/deployment-status.md`.

**Substrate ACQUIRED 2026-05-27:** `UD_Latin-PROIEL` = **gold dependency treebank for the entire Vulgate NT** (all 27 books, Jerome's Vulgate, 11,784 sentences) — local at `readers-vulgate/private/substrate/` (this repo's gitignored folder — relocated 2026-05-27 from the shared `biblical-corpora/` container, "each project gets its intuitive data"). Plus Perseus-AGDT Revelation (2nd gold layer), LASLA/ITTB/LLCT (parser diversity). Vulgate-OT: no gold treebank exists (NT-first confirmed). Full inventory: `3-project/SUBSTRATE-INVENTORY.md`.

- What this is: a colometric ATU reading edition of the Latin Vulgate (NT first; OT deferred —
  no gold OT substrate). Sibling to readers-tanakh/gnt/bofm.
- Substrate plan + resource inventory + the hybrid pipeline: `README.md`.
- The method is a **Container, not an Originator** — it organizes what the fabric supports;
  fabric quality bounds the claims.
- GIGO guardrail (BoFM-2026-05-27 lesson): a source-language-anchored projection is a candidate,
  NOT target gold; validate each projected break on the Latin bidirectional ATU test.

## Where to look

| For | Go to |
|---|---|
| **decisions waiting on Stan** | `atu-method/Pending-Decisions.md` — this repo has no queue of its own; tag the entry *vulgate* |
| what is live, per reader | `atu-method/2-evidence/deployment-status.md` |
| cross-corpus method | `atu-method/00-start-here.md`, `atu-method/1-method/framework.md`, `atu-method/3-implementation/substrate.md` |
| generate / build | `5-machinery/scripts/vulgate_generate.py`, `5-machinery/scripts/build_books.py`; live layer `data/text-files/v1.5/` + `v1.5-adjudicated/` (Douay-Rheims English) |
| deploy | GitHub Actions publishes only the paths in `.github/site-files.txt` (since 2026-11-30) |

**No commit gate exists in this repo** — no pre-commit hook. The one validator, `validate_tf.py` (a Text-Fabric build check), runs only by hand.

## History

A hand-off stub from 2026-05-27 until 2026-11-30, rewritten under atu-method
decision m17. Substrate and guardrail text above is unchanged.

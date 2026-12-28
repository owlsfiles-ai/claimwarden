# ClaimWarden — برهان

<!-- downloads:start -->
## ⬇️ التحميل | Download

- [claimwarden-0.3.1-py3-none-any.whl](https://github.com/owlsfiles-ai/claimwarden/releases/download/v0.3.1/claimwarden-0.3.1-py3-none-any.whl)
- [claimwarden-0.3.1.pyz](https://github.com/owlsfiles-ai/claimwarden/releases/download/v0.3.1/claimwarden-0.3.1.pyz)
- [claimwarden-0.3.1.tgz](https://github.com/owlsfiles-ai/claimwarden/releases/download/v0.3.1/claimwarden-0.3.1.tgz)
- [صفحة الإصدارات | All releases](https://github.com/owlsfiles-ai/claimwarden/releases)
<!-- downloads:end -->


**English** · [العربية](README.ar.md) · [Español](README.es.md) · [Français](README.fr.md) — the summaries are abridged; this file is the full document.

**A silent-failure guard for long-running agents: no claim passes
silently.  Multilingual fact-contradiction detection, quarantined
unproven lessons, and proof-gated skill evolution with automatic
rollback — Arabic and RTL first-class.**

> Renamed from "Burhan" (2026-12-25): that name and the generic
> proof-of-done niche are already occupied by alive projects
> (burhan-kit, Emadkoso/BURHAN, agent-evidence and others).  Per the
> wheel principle this tool completes where they stopped instead of
> reinventing them; see `docs/PRIOR-ART-AND-BENCHMARK.md` for the
> prior-art table and what is/is not benchmarked.  Disclosure: this
> contribution was prepared by an AI agent (Muse) on behalf of
> Hamza, and was human-reviewed before submission.

> "Done" may not be said without fresh, independent evidence. —
> لا يُقال «تمّ» إلا بدليل مستقلّ حديث.

ClaimWarden is specialized, not a global proof layer: it guards
long-running agents/workers that report outcomes — CI/CD ("deploy
done"), robotics ("task complete"), finance operations ("batch
settled"), research ("result reproduced"), support ("ticket
resolved"), data pipelines, queue workers — in any language. Arabic
is one supported locale among several, with first-class RTL handling
because it was the first real deployment, not because it is the
scope. (Healthcare/finance *operations* could use the audit trail,
but this prototype is not a certification or compliance product and
must not be presented as one.)

Original prototype (Python ≥3.10, zero dependencies), GPL-3.0-or-later.
It merges *ideas* — no code — from three lineages, credited below.

## The impossible-seeming capability, made mechanical

Most agents can *say* "task done", "I learned", "I improved myself".
ClaimWarden makes each of those a claim that must survive audit:

| Agent wants to say | Gate it must pass |
|---|---|
| "Done / running" | Fresh **independent** evidence of every required kind **and of the claimed predicate itself** — empty `requires` or irrelevant evidence can never prove a claim vacuously. Self-attestation is rejected after source canonicalization (" Agent ", "AGENT", zero-width tricks are all the claimant), with an optional trusted-source allowlist. Future-dated/non-finite evidence is invalid; conflicting independent values are `REFUTED` as contested (newest does not win and hide a dead process); types are strict (`process_alive` must be a bool, heartbeat a finite number, NaN never compares to PROVEN). A dead process or stale heartbeat ⇒ `SILENT_FAILURE`, named as such. Missing evidence ⇒ `UNPROVEN` (distinct from false). Old evidence ⇒ `STALE`. "Done/running" is recognized in many languages (done, تم, terminé, fertig, listo, concluído, 完成, 完了, 완료, готово, …), punctuation-insensitively, negations excluded. |
| "I remember X" | Facts carry provenance + validity windows. Two live facts about the same subject/predicate with clashing values or opposite polarity (numeric included: `outputs=191` vs `outputs≠191`) ⇒ a named **contradiction**, resolved only by explicit, validated supersession — history is never silently overwritten and ghost supersessions are refused. Values compare after general multilingual normalization (case, Latin/Arabic/Hebrew diacritics, Arabic letter forms, numeral scripts from Arabic-Indic to Devanagari), so مُكْتَمِلَة vs مكتملة and Résumé vs resume are not false alarms. Contradiction scan is indexed by (subject, predicate) bucket. |
| "I learned a lesson" | Only auditor-settled outcomes (`PROVEN` / `REFUTED` / `SILENT_FAILURE`) enter memory. Unproven hunches are **quarantined** — the agent cannot train itself on its own unverified claims. |
| "I improved my skill" | A mutation is adopted only if: every **protected** regression case still passes (type-strict equality — `1` is not `True`, an always-yes `__eq__` does not pass), the suite strictly improves with no failing cases left, ≥10 strictly-boolean independent evidence samples at ≥90% success, ≥3 distinct expert lenses each finite in [0,10] with **every** lens ≥7/10 and mean ≥8/10 (one specialist veto stops it; NaN/inf/1000 are rejected, not averaged), no red lines, and no hook veto (falsy return **or exception** vetoes, including `pre_claim`). After adoption a **canary** watches the sliding window of the last 20 outcomes; breaching the failure threshold **auto-rolls back**. Version numbers are monotonic and never reused, even after rollback. |

Cross-language memory (`claimwarden/facts.py`, opt-in via
`MemoryStore.contradictions(canonical=True)` / `duplicates()`):
structured facts canonicalize through predicate/value lexicons in
14+ languages (en ar es fr de pt ru zh ja hi ur fa tr id, plus
partial it nl uk pl he ko vi th bn ta), so `status=running` vs
`الحالة=يعمل` is a **duplicate** and vs `متوقف` / `arrêté` a
**contradiction**; numbers (`١٩١`, `1,5`, `1.234,56`), units
(`1,5 kg` = `1500 g`, `60 km/h` = `٦٠ كم/ساعة`), and dates (month
names, Arabic-Indic digits, Hijri/Jalali kept in their own
calendars) normalize likewise.  The ceiling is explicit and
mechanical: this is lexicon-based structured comparison, **not
free-text entailment** — unknown synonyms, ambiguous forms (`on` =
on-state/ten, `开` = open/switch-on, `1,234`, `03/04/2026`, `$`,
`KB`, a month) and untranslated subjects yield `UNKNOWN`, never a
guess.  Default memory comparison is unchanged.

Every audited claim is appended to a **hash-chained ledger** with
strict-JSON payloads (no tuples/int-keys/NaN type collisions);
`verify()` never raises and rejects extra/missing keys, and
`checkpoint()` + `verify(checkpoint=...)` detects truncation or
rewriting relative to an externally kept checkpoint. Reports render
in English, Arabic, Spanish or French (`agent.report(lang=...)`,
`report_ar()` kept), with bidi isolates and `dir="rtl"` only for
ar/fa/ur/he.

## Install and run it

Python ≥3.10, zero runtime dependencies. From a local checkout:

```bash
pip install -e .                           # editable install + `claimwarden` script
claimwarden                                     # the four-scene demo
claimwarden --version                           # claimwarden 0.2.0
python3 -m claimwarden demo                     # same demo, module form
python3 -m unittest discover -s tests -v   # 327 tests, stdlib only
python3 examples/01_claim_audit.py         # runnable examples in examples/
```

The CLI also fronts the independent evidence collector (real probes,
signed bundles, no network; the collector key must live outside the
audited agent's control — see `claimwarden/collector.py`):

```bash
claimwarden collect --config probes.json --key collector.key --out bundle.json
claimwarden verify  --bundle bundle.json --verifier-key collector.pub
```

For real separation the collector runs as a **daemon under its own
user**, outside the agent's control (`claimwarden/daemon.py`,
`deploy/claimwarden-collector.service`, walkthrough in `deploy/README.md`).
The agent may only *request* collection of allowlisted probe sets
over a Unix socket — it never supplies probes, paths or commands,
holds only the Ed25519 public key, and cannot forge a bundle or edit
the signed probe config. Collection is a single-use nonce challenge
bound to the peer uid (SO_PEERCRED) and the exact claim, rate-limited
per uid and globally, and every issuance is written to a hash-chained
audit log before the bundle is handed out (fail closed). The daemon
refuses to run as root or as an allowed agent uid. Honest limit: this
is same-host separation — root, the kernel, the daemon user or the
config authority can still forge anything.

```bash
python3 -m claimwarden.daemon serve --config daemon-config.signed.json \
    --config-verifier-key config-authority.pub --key collector.key \
    --socket /run/claimwarden/collector.sock --socket-group claimwarden-agents \
    --audit-log /var/lib/claimwarden-collector/audit.jsonl \
    --config-must-not-be-daemon-writable   # normally via systemd
python3 -m claimwarden.daemon request --socket /run/claimwarden/collector.sock \
    --probe-set worker-outputs --claim-id c1 --subject worker \
    --predicate output_count --asserted-json 191 --claimant agent \
    --verifier-key collector.pub --out bundle.json
```

Demo, abridged (deterministic, injected clock):

```
[1] claim verdict: silent_failure (may_report_done=False)
    - rejected 1 self-attestation(s): claimant cannot vouch for itself
    - process is dead while claim says done/running
[2] memory contradictions detected: 1
    - 'يعمل' vs 'متوقف': different values: 'يعمل' vs 'متوقف'
    after explicit supersession: 0 contradiction(s)
[3a] reckless mutation adopted=False (suite 0.40->0.80)
    - protected regression(s): ta-marbuta-kept
[3b] sound mutation adopted=True -> v2 (suite 0.40->1.00)
[4] unproven lesson learned=False (quarantined=1, lessons=1)
```

Scene 3a is the point: the reckless mutation *improves* the overall
suite (0.40 → 0.80) with glowing expert scores, and is still refused
because it regresses one protected behaviour (folding ة → ه). The
demo closes with the audit report in Arabic and Spanish.

## Experimental / optional parts

Cross-language fact equivalence (`facts.py`) and the skill sandbox
(`sandbox.py`, same-UID Python-level containment, **not** a container)
are experimental/optional.  The core is the silent-failure guard,
collector daemon, and enforcement gate.  Note: plain `claim()` with
agent-supplied evidence is advisory — production use must go through
the signed collector bundle (`claim_bundle()` / `audit_with_bundle`)
and the enforcement gate, or an invented source string could prove a
claim.  POSIX only (Unix sockets, SO_PEERCRED, rlimits); Windows is
not claimed.

## Enforcement point (the harness calls it, not the agent)

```bash
claimwarden gate --claim claim.json --evidence evidence.json   # exit 0 only if PROVEN
claimwarden run --claim claim.json --evidence evidence.json -- make deploy
```

`gate` is the stop-hook/CI check: exit 2 unless the filed claim is
PROVEN on fresh independent evidence.  `run` wraps a command and
fails the step unless the command succeeded *and* the claim proved,
so "done" cannot be reported by simply never filing a claim.
Malformed claim/evidence files fail closed (UNPROVEN).

## Layout

```
claimwarden/evidence.py  Claim, Evidence, Auditor, hash-chained Ledger
claimwarden/memory.py    Fact store, contradiction detection, gated learning, JSON persistence
claimwarden/facts.py     Cross-language fact equivalence: canonical (subject, predicate,
                    value, polarity, numbers, units, dates), multilingual lexicons,
                    duplicate/contradiction/compatible/unknown relations
claimwarden/skills.py    HookBus, regression suites, proof gate, canary auto-rollback
claimwarden/sandbox.py   Subprocess sandbox for untrusted skill code (rlimits, JSON-only,
                    no inherited env, temp cwd, network/fs/process blocks)
claimwarden/collector.py Independent evidence collector: real probes (/proc process
                    liveness, heartbeat age, output count, file SHA-256,
                    allowlisted command exit; no network probe), signed
                    bundles, audit_with_bundle
claimwarden/signing.py   HMAC-SHA256 / Ed25519 signed records, freshness + replay
                    checks, signed ledger and anchor checkpoints
claimwarden/daemon.py    Evidence-collector daemon outside agent control: Unix
                    socket, SO_PEERCRED uid allowlist, named allowlisted
                    probe sets from a signed operator config, single-use
                    nonce challenge bound to the claim, rate limits,
                    hash-chained audit log, privilege drop; agent can
                    request collection but cannot forge/sign
deploy/             Hardened systemd unit (dedicated user, socket group,
                    ProtectSystem=strict, AF_UNIX only), example daemon
                    config, deployment walkthrough + trust layout
claimwarden/agent.py     ClaimWardenAgent tying it together + multilingual report
claimwarden/cli.py       `claimwarden` console script (demo / collect / verify)
claimwarden/i18n.py      normalize_text, verdict/report messages (en/ar/es/fr), direction
claimwarden/rtl.py       Backwards-compatible RTL wrappers over i18n
claimwarden/demo.py      The four-scene scenario
tests/test_claimwarden.py       24 behaviour tests
tests/test_adversarial.py  49 adversarial + multilingual regression tests
tests/test_sandbox.py      28 sandbox adversarial tests (loop/memory/escape/
                           env/network/huge-output/crash, gate integration)
tests/test_facts.py        38 cross-language fact tests (false positives/negatives,
                           ambiguity, decimal commas, units, dates, memory)
tests/test_collector_signing.py  70 collector/signing tests (probes, forgery,
                           replay, anchors, key handling)
tests/test_fuzz_properties.py    30 property/fuzz regression tests
tests/test_daemon.py             55 daemon tests (forgery/replay/privilege
                                 attempts, rate limits, audit chain, socket
                                 transport, real uid-separation end-to-end)
examples/                  runnable examples (claim audit, memory, skill gate,
                           cross-language facts)
```

## Lineage (ideas only, no code copied)

- **ECC** (Everything Claude Code, MIT): the *concepts* of composable
  skills, lifecycle hooks, and continuous learning. Credited for the
  ideas; this implementation is original and contains no ECC code.
- **Hermes-style agents**: the *concept* of persistent memory and
  self-improvement — here made conditional on proof instead of trust.
- **Hamza's operating rules**: silent-failure hunting (prove liveness
  from process + heartbeat + output count before reporting status),
  specialist expert gates applied *before and during* production with
  veto power, and correctness in the user's language — Arabic first,
  then every language the agent serves.

Not affiliated with or endorsed by any of the above.

## Skeptical expert review (internal, deliberately harsh)

An adversarial audit of the first version found it could be talked
into PROVEN: vacuous claims with empty `requires` or irrelevant
evidence, source-identity string tricks, future/NaN evidence,
newest-wins hiding a dead process, type/wording bypasses
(`Process_Alive`, `0`/`"false"`, `"finished"`/`"تم"`), ledger
truncation verifying clean, expert scores of NaN/inf/1000 or a single
lens, `[2]*10` evidence samples, canary dilution, numeric-negation
blindness, ghost supersession, and ignored hook vetoes. Those
classes are now fixed and pinned by adversarial tests. Scores below
are internal estimates, not an external audit — and fixing bypasses
in the checker does not fix the missing harness around it.

| Lens | Before | After | What still caps it |
|---|---|---|---|
| Agent reliability | 6.5/10 | 7.0/10 | The auditor is only as honest as its probes. A collector daemon now collects signed evidence outside the agent's uid, but an agent that never files a claim still bypasses everything: claim filing must be forced by the harness, and probe targets the agent itself writes can be padded/touched. |
| Verification robustness (adversarial) | 4/10 | 7/10 | The audited bypass classes are closed and regression-tested; that is not a proof that no other bypass exists; collector evidence is now authenticated, but same-host root/daemon/config-authority compromise forges anything. |
| Memory / multilingual NLP | 5.5/10 | 6.5/10 | Indexed buckets and general normalization help; real agent memory is free text; cross-language equivalence is now lexicon-based for structured facts ("running" vs "يعمل" duplicate, vs "متوقف" contradiction) but free-text entailment, unknown synonyms and subject translation remain unsolved, by design returning UNKNOWN. |
| Security | 5.0/10 | 6.0/10 | Strict ledger + checkpoints + trusted sources help, and untrusted skill *code* now runs only in a subprocess sandbox (`propose_code`: per-case child, rlimits, wall timeout, JSON-only protocol, stripped env, temp cwd, import/audit blocks on network/fs/process escape) — but a bare in-process callable is still arbitrary code execution, the sandbox is same-UID Python-level isolation, **not a VM/container** (no seccomp/namespaces), and the ledger is tamper-*evident*, not tamper-proof — entries/anchors can be signed, but the external anchor still has to be kept somewhere the writer cannot rewrite, by the operator. |
| Self-improvement validity | 6.0/10 | 6.5/10 | Scores/samples are now shape-validated, canary is a sliding window, versions never reused — but who scores, sample farming, and self-reported canary outcomes remain unprovenanced. |
| Developer experience / novelty | 7.0/10 | 7.5/10 | Zero-dependency, deterministic, 327 tests, readable in one sitting, now global/multilingual, with packaging, CLI, examples and CI. Each piece alone is not new; the combination is uncommon. |

**Overall: 58/100 → ~64/100; publish readiness 55/100 → ~62/100.**
Still a sound skeleton, not a product, and still below the 85+ bar
for anything claiming to *guarantee* agent honesty. Not published.

What would raise the score, in order: (1) forcing a claim before any
"done" reaches a user (the collector daemon exists; harness
integration and a false-done-rate benchmark vs a baseline agent do
not); (2) externally anchored ledger/audit checkpoints in operation,
not just in code; (3) container/VM isolation
around the skill sandbox for genuinely hostile code; (4) free-text claim/fact extraction with an
entailment check and a labelled multilingual contradiction corpus.

## License

GPL-3.0-or-later. See `LICENSE`, `CHANGELOG.md`, `CONTRIBUTING.md`,
`CODE_OF_CONDUCT.md` and `SECURITY.md`. Every source file carries the
SPDX identifier. Idea credits above do not imply any code reuse; if a future
version incorporates third-party code, its license and notices will be
recorded here before release.

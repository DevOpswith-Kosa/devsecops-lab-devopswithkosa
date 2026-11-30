# 01 — A key in a commit

**Story.** A teammate hard-codes an AWS key "just to test", commits, and moves
on. It's now in history forever, even if the next commit removes it.

**Break.**
```bash
# a fake, random, AWS-shaped key (the famous AWS docs example key is
# allowlisted in .gitleaks.toml, so it would NOT be flagged)
fake="AKIA$(LC_ALL=C tr -dc 'A-Z2-7' </dev/urandom | head -c 16)"
printf 'AWS_ACCESS_KEY_ID = "%s"\n' "$fake" >> app/config_local.py
git add app/config_local.py && git commit -m "temp test config"
```

**Observe / catch it.**
```bash
make scan-secrets          # gitleaks scans the whole history, not just the diff
```
Gitleaks reports the file, line, and rule. In CI, `20-ci.yml` fails the push.

**Fix.** Remove it from history, not just the tip:
```bash
git rm app/config_local.py && git commit -m "remove secret"
make scan-secrets          # STILL fails: the key is in history
git reset --hard HEAD~2    # lab only (not pushed): drop both commits
# already pushed? rotate the key immediately and scrub history (git filter-repo).
```
Real secrets belong in a secret manager or, for the pipeline, in **OIDC
federation** (Lab 12) — a credential that never exists as a storable string.

**Why.** Secret scanning is the cheapest, highest-value gate. A leaked
long-lived key is exactly what Part 2's A1 attack stole — don't create ones to
steal.

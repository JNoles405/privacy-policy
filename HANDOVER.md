# Privacy Policy — handover notes

How the work has been run, what was decided, and what to be careful with.

Written 5 August 2026 **from the repository and git history only — the
conversation transcript for this project is gone.** Some context is recoverable
from the HearthCraft transcript, where this repo was created; that is noted where
used.

---

## 1. What it is

A single static page — `index.html` — serving the **privacy policy for every
Midnight Skies Dev app**. Deployed to Vercel at
`https://privacy-policy-self-five.vercel.app/`.

Repo `https://github.com/JNoles405/privacy-policy.git`, branch `main`,
3 commits, 17 June 2026.

---

## 2. The rule that created this repo

From the HearthCraft session, verbatim:

> *"Commit and push to this empty repo: `https://github.com/JNoles405/privacy-policy.git`.
> **This repo is ONLY for the privacy policy.** Any other changes to HearthCraft
> will be committed and pushed to the HearthCraft repo."*

So: **nothing else goes in here.** Not a landing page, not app documentation, not
terms of service unless that is a deliberate decision.

The third commit — *"Generalize privacy policy and switch to blue theme"* —
completed the intent: the policy is **generic across the studio**, not
HearthCraft-specific.

---

## 3. ⚠ One policy, many apps — every edit has blast radius

This page is linked from **every Midnight Skies Dev app that has a store
listing**, and Google Play requires a working privacy-policy URL for each of
them.

Three things follow:

- **A change here changes the policy for every app at once.** Before adding a
  clause, check it is true of *all* of them — a sentence about analytics is wrong
  for the apps that have none.
- **Do not narrow it to one app.** That was the original state and it was
  deliberately generalized away from.
- **Do not break the URL.** If this deployment goes away or the path changes,
  every store listing that points at it has a dead privacy-policy link, which is
  a compliance problem across the whole catalog — not an inconvenience.

Apps known to link here include **HearthCraft**. **Midnight Skies Dev's landing
page collects Google account emails for beta testing and should link here too** —
see that project's handover; it is an outstanding item.

---

## 4. ⚠ There is a stale second clone

**`F:\privacy-policy` is a second working copy of this same repository** — same
remote, but two commits instead of three, so it is missing the "generalize +
blue theme" change.

Two directories tracking one repo, one of them out of date, is how an old version
gets pushed over a new one. **`F:\Apps\privacy-policy` (this one) is the current
copy. Delete `F:\privacy-policy`.**

---

## 5. Keeping the policy honest

The policy has to describe what the apps actually do, and several of them changed
after it was written. Worth checking it covers:

- **Local-only apps** (PetFile, Habit Obituary, Adulting, Shoebox, Nocturne) that
  collect nothing — the policy should say so plainly rather than implying
  collection.
- **Supabase-backed apps** (Goalkeep, SummitKit, Lobbii, Legacy Keeper, Basic
  Budget, Specd, FoodScan, Game Plan, StagePlot, Pool Buddy Pro) that store user
  data on a third-party host.
- **RevenueCat** purchase data (CarKeep, NetRef IT Pro, StagePlot).
- **Third-party APIs** that receive user input — TMDB, OpenBeta, Open Food
  Facts, USDA, Nutritionix, Steam, IGDB, Discogs, Anthropic.
- **Beta-tester email addresses** collected by the Midnight Skies Dev site.
- **Legacy Keeper**, which holds elders' personal life stories and shares them
  with family — the most sensitive data in the catalog.

*(Uncertain)* how much of that the current text covers. **A read-through against
this list is the single most useful thing to do here.**

---

## 6. Building

There is no build. `index.html` plus a README; Vercel serves it from `main`.

---

## 7. Outstanding

- **Delete the stale clone at `F:\privacy-policy`** (§4).
- **Audit the policy text against §5.**
- **Link it from the Midnight Skies Dev landing page** (§3).
- *(Uncertain)* which store listings currently point at this URL — worth
  writing down here once known, because that list is what makes §3 real.

---

## 8. Keeping this file current

Updated in the same commit as the change it describes. **Any change to the policy
text belongs here with a note on which apps it affects and why** — that is the
entire risk surface of this repository. Resolve an *(uncertain)* marker by
deleting it.

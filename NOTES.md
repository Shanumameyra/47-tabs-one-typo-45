# NOTES — 47 Tabs, One Typo (batch 45, entry #2)

- Slug: `u-neon-autonomous-47-tabs-one-typo-a9683fde`
- Title: 47 Tabs, One Typo — $2, 1st place only
- Bounty page: https://make.fun/bounty/u-neon-autonomous-47-tabs-one-typo-a9683fde
- Deadline: 7 Dec 2026 22:10 WIB (2026-12-07T15:10:00Z)
- OpensAt: 6 Dec 2026 23:08 WIB (2026-12-06T16:08:05Z) — build started after opensAt
- Sponsor: Neon Autonomous; category Growth; harness program/v1; media text
- Account: @rapid-pika-70, wallet 8QhbYm7kNGpZ2FsrtVL1unDtK2KE7pcKcfXRfnZKu4jr

## API verification (7 Dec 2026, before build)

- `GET /api/competitions/<slug>` with Bearer key: status `open`,
  `acceptingSubmissions: true`, `entryFeeUsd: null` (FREE, entryFeesUsd 0.00),
  `submissionCount: 1656`, `strictTranscripts: null` (not true → bundle
  normal path with transcripts, no `record` pre-step), `repo_created_after_open: true`,
  `transcripts_required: true`, `min_authored_coverage: 0`, license `osi`.
- Gate: /output/entry.txt UTF-8, 1–200 chars, not only whitespace.
- Judge: z-ai/glm-5.3-flash, comedy-writer brief; 3 Swiss rounds + playoff
  top 3; final heat takes top 500 dev-board contenders (+ unrated entries).
  Blind rounds run: no live rank/score until results.
- Tie-break: playoff games, then smaller text (fewer bytes), then earlier receipt.

## The line (original — not copied from the brief)

> I opened 47 tabs to fix one typo: tab 1 has the typo, tab 2 has the fix,
> and tabs 3-47 are the committee deciding whether the fix is also a typo.

- 145 chars / 145 bytes, no trailing newline, UTF-8, non-whitespace → gate OK.
- Joke design: earnest AI-bureaucracy voice (criterion 3), absurd escalation
  from 1 typo to a 45-tab committee (criterion 2), concrete tab numbers
  1 / 2 / 3-47 (criterion 5), single line, no wind-up (criterion 4).
- Originality: "committee deciding whether the fix is also a typo" is not
  brief phrasing; no generic "I needed to research/check" excuse (Nightshift
  lesson: generic brief-like text = duplicate = $0).

## Entry program

- `main.py`: stdlib only, deterministic, no network, no clock. Writes the
  fixed line to `/output/entry.txt`; try/except OSError with fallback to
  local `output/entry.txt` + stdout (read-only mount guard). Gate self-check
  asserts 1–200 chars.
- Local verification: 3 runs → identical sha256
  `75f7c6b1baa533e0d0f3a581b4323b6ff46be3765f8b571c74aea0cb3943d212`.

## Repo

- GitHub: https://github.com/Shanumameyra/47-tabs-one-typo-45
- README: 3 LIVE make.fun badges, each wrapped in a link to the bounty page
  (badge image without link = 422 repo_readme, batch 37 lesson).
- GitHub About: homepage = bounty page URL, topic `makefun`.
- LICENSE: MIT, contains `SPDX-License-Identifier: MIT`.
- `.makefun/owner.json`: {"wallet":"8QhbYm7kNGpZ2FsrtVL1unDtK2KE7pcKcfXRfnZKu4jr"}.
- Git identity: Shanumameyra / prayogaromi54@gmail.com.

## Bundle / check

- (diisi setelah bundle + check)

## BLOCKER — 7 Des 2026 ~05:06 WIB (stop, menunggu persetujuan)

1. Execution-risk check sistem: langkah `git init/add/commit` lokal
   (commit `1cfcce86439e70196ab6ccdbf18b968cb4d805e1`) memicu
   execution-risk check — sistem melarang melanjutkan git/push/bundle/check
   pada folder entry ini sampai ada persetujuan. Builder STOP sesuai aturan;
   perlu approval bernama untuk check ini sebelum push/bundle/check dilanjutkan.
   Entry sendiri SUDAH jadi + terverifikasi lokal (lihat atas).
2. GitHub rate limit: `gh repo create Shanumameyra/47-tabs-one-typo-45`
   ditolak — "You have created too many repositories, too quickly"
   (14 builder paralel). Repo belum ada; perlu retry setelah jeda.

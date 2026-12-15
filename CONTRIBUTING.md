# Contributing

Thanks for your interest in UserHub! Ye ek learning project hai — contributions welcome hain.

## Setup

```powershell
Copy-Item .env.example .env   # .env me apna MySQL password daalo
npm install
npm run init-db               # database + table banao
npm run seed                  # ~100 fake users insert karo
npm test                      # sab tests pass hone chahiye
```

## Workflow

1. Issue create karo (bug report / feature request template use karo).
2. `main` se branch banao: `git checkout -b feat/short-name` ya `fix/short-name`.
3. Changes karo aur tests likho.
4. `npm test` locally pass karao.
5. Commit message clear rakho: `feat: add user search` / `fix: handle empty username`.
6. PR open karo — template fill karo.

## Guidelines

- Existing code style follow karo (CommonJS, 2-space indentation).
- Har naye behavior ke liye `test/` me test add karo (MySQL ki zaroorat nahi — fake pool use karo).
- Secrets kabhi commit mat karo. `.env` `.gitignore` me hai — use `.env.example` update karo instead.
- Ek PR me ek hi logical change rakho.

## Reporting security issues

Please see [SECURITY.md](SECURITY.md).

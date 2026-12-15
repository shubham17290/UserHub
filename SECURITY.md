# Security Policy

## Supported versions

Ye ek learning project hai — sirf latest `main` branch supported hai.

## Reporting a vulnerability

Please **public issue na kholo**. Report privately:

- GitHub pe: **Security** tab → **Report a vulnerability**, ya
- Email: smourya1046@gmail.com

Aap 48 hours ke andar response expect kar sakte hain. Valid report ke liye credit diya jayega.

## Best practices for this repo

- `.env` kabhi commit na karo (already gitignored).
- DB password sirf `.env` me rakho, code me hardcode na karo.
- Production me `root` user ki jagah limited-permission DB user use karo.

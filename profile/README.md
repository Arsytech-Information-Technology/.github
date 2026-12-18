# PT Arsytech Information Technology

**Indonesian software company building secure, production-ready web platforms and backend foundations.**

Perusahaan pengembang perangkat lunak dari Indonesia. Kami membangun aplikasi web, panel
administrasi, dan sistem informasi untuk bisnis dan instansi, di atas fondasi backend
yang kami kembangkan dan rawat sendiri.

🌐 [arsytech.co.id](https://arsytech.co.id)

## What we build

- **Web platforms**: company profiles, CMS-driven websites, and admin consoles.
- **Information systems**: workflow, service, and administration systems for businesses
  and public institutions.
- **Backend APIs**: REST APIs with authentication, role-based access, two-factor login,
  audit history, and media management built in.

## How we build

- **One API contract, two engines.** Our in-house foundations in **Go** and **Python (Flask)**
  share the same API contract, so the same frontends run on either backend.
- **Nothing gets lost.** Data is append-only and versioned in PostgreSQL: every change is
  a new version with who and when, enforced by the database itself.
- **Secure by default.** Argon2id passwords, short-lived JWTs with rotating refresh tokens,
  TOTP two-factor authentication, login lockout, and least-privilege database roles.
- **Measured, not guessed.** Changes ship through pull requests with green CI against real
  PostgreSQL, and performance decisions are backed by benchmarks.

## Stack

Go · Python (Flask) · TypeScript (Next.js) · PHP (Laravel) · PostgreSQL

## Contact

Interested in working with us? Visit [arsytech.co.id](https://arsytech.co.id).

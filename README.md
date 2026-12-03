# agro-system

AgroSystem joins two fields of work: farming and tourism. The tourism part runs the campsite now. The farming part is planned.

Information system for a campsite: bookings, reception, guest check-in, cash ledger, guest mail and the public website, plus a grant finder that rates funding calls with a local AI model.

[Polska wersja](README.pl.md)

## What the system does

- **Bookings.** The website takes direct bookings through a separate Booking API. The reception backend pulls new bookings every 60 seconds; each response is signed with HMAC-SHA256 and saved in one transaction. The backend pushes site occupancy back, so the booking form shows real availability.
- **Reception panel.** Arrivals, stays in progress, a stay calendar, booking edits and place assignment. Accounts have the roles `owner`, `finance` and `staff`; the backend checks every request.
- **Check-in.** A guest registration card that staff fill in and print; the card form also works offline.
- **Cash ledger.** Payments and settlements per stay, with a weekly summary report.
- **Guest mail.** A sync job imports enquiries from the mailbox and bookings from a camping portal into the panel. The panel drafts replies in Polish, English and German; a person reviews every draft before it is sent.
- **Notifications.** Morning push notifications report arrival counts without guest data.
- **Grant finder.** A daily job reads announcement lists of public funding programmes, asks a local Qwen model to rate each new call against the campsite profile and stores the results in a full-text index that the panel can search.

## Architecture

```mermaid
%%{init: {"flowchart": {"curve": "step"}}}%%
flowchart TB
    guest["Guest"] --> site["Public website: Next.js"]
    site --> bapi["Booking API: Node.js"]
    bapi --> wdb[("MySQL")]
    staff["Reception staff"] --> panel["Reception panel: Astro"]
    panel --> gw["Gateway: sessions and access"]
    gw --> api["Backend: Express, Prisma"]
    api --> db[("SQLite")]
    api --> bapi
    mail["Mailbox: IMAP and SMTP"] --> sync["Mail sync job"]
    sync --> db
    api --> mail
    jobs["Scheduled jobs: notifications, reports, backups"] --> db
    jobs --> push["Push notifications: ntfy"]
    grants["Grant finder: Python"] --> llm["Local LLM: Qwen via llama-server"]
    grants --> gdb[("SQLite FTS5")]
    api --> gdb
```

## Technologies

| Area | Technologies |
|---|---|
| Frontend | Astro, TypeScript, Tailwind CSS 4, service worker for offline use, Next.js and React for the public website |
| Backend | Node.js, Express, Prisma ORM, Zod validation, REST API, HMAC-signed integration between services |
| Data | SQLite, SQLite FTS5 full-text search, MySQL, IMAP and SMTP mail import |
| AI | Local LLM (Qwen) on llama.cpp `llama-server`, OpenAI-compatible API, optional hosted provider, Python data collector |
| Infrastructure | Linux, runit services, Docker, Tailscale, Gatus monitoring, ntfy push notifications, DirectAdmin shared hosting with Passenger |
| Tests and CI | GitLab CI with a self-hosted runner, Node.js test runner, `astro check`, Python `unittest`, contract checks for UI and CSS, Mermaid diagram checks |

## Documentation

Architecture is documented with C4 and UML views, arc42 chapters and architecture decision records (ADR). Diagrams are written in Mermaid.

Full component map: [docs/system-map.md](docs/system-map.md).

### Scale of the system

The diagram in the "Architecture" section is a sample. The whole system is larger: the [full map](docs/system-map.md) has 37 components, and the code has 163,608 lines.

![Scale map: 163,608 lines of code. Tests 62,633, reception backend 27,771, reception panel 23,886, scripts and services 21,189, website 19,574, Booking API 7,924.](docs/scale.svg)

### How the system grew

![Animation: a solid with 6 equal axes grows from the first commit (2026-07-10) to 2026-12-03, returns to the start and grows again. Commits and weights: website 560 (25.7%), documentation 539 (24.7%), reception backend 361 (16.5%), scripts and services 274 (12.6%), reception panel 267 (12.2%), Booking API 181 (8.3%).](docs/growth.gif)

Each part of the system is one dimension. The axes have equal length and equal angles between them. Below the solid is a timeline with the commits of each day, and a dashed line links the last commit to the first. Data: 1836 commits from the git history. One commit can change several parts.

The weight of a part is its share of all changes. Line width shows the weight:

$$w_i = \frac{n_i}{\sum_{j=1}^{6} n_j}, \qquad P = \sum_{i=1}^{6} w_i \cdot s_i$$

where $n_i$ is the number of commits that changed part $i$, $s_i$ is the progress along axis $i$ (0 to 1), and $P$ is the weighted progress.

### Data and business information

[docs/data.md](docs/data.md): working with the client step by step, the data it leaves, and example business conclusions.

## License

[MIT](LICENSE). Author: Maciej Szulia. [`author.bit`](author.bit) is 1 byte, 0x01. Its lowest bit answers one question: did Maciej Szulia invent AgroSystem? 1 means yes.

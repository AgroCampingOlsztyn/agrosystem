# AgroCamping system map

An arrow shows the direction of a call or a write.

```mermaid
%%{init: {"flowchart": {"curve": "step"}}}%%
flowchart TB
    subgraph EXT["External services"]
        GMAIL["Gmail: IMAP and SMTP"]
        CAMP["Campcation"]
        WA["WhatsApp Business"]
        NTFY["ntfy"]
        NBP["NBP: EUR rate"]
        GRSRC["Grant announcement sources"]
        LLMR["Hosted LLM provider: optional"]
    end

    subgraph HOST["Web hosting"]
        WWW["agrocamping.eu website: Next.js, static export"]
        BAPI["Booking API: Node.js, Passenger"]
        MYSQL[("MySQL: website database")]
    end

    subgraph RECEPTION["Reception host"]
        UI["Reception panel: Astro"]
        GW["Panel gateway: Node.js"]
        API["Reception backend: Express, Prisma"]
        DB[("SQLite: reception database")]
        STATE["State: import markers, sessions"]
        MAIL["Mail sync"]
        ARR["Arrival notifications"]
        WEEK["Weekly digest"]
        MAINT["Maintenance and backups"]
        CERT["Panel certificate"]
        WATCH["Alerts"]
        GATUS["Gatus: monitoring, Docker"]
        POG["Weather and traffic"]
        WASYNC["WhatsApp sync: Python, CDP"]
        AGRO["agro CLI and panel supervisor"]
        RUNSV["runit: backend, gateway, probe"]
        BKP[("Database backups: local and offsite")]
        GF["Grant finder: Python"]
        GDB[("SQLite FTS5: grants database")]
        LLM["llama-server: Qwen 3.5 4B"]
        RUNNER["GitLab Runner"]
    end

    subgraph DEV["Repositories and knowledge"]
        GH["GitHub: main repository"]
        GL["GitLab: mirror, CI, wiki"]
        GITEA["Gitea: local mirror"]
        SB["Knowledge base: SilverBullet"]
        OPS["Operations repository"]
        ASSETS["Asset library"]
    end

    GUEST["Guest"] --> WWW
    GUEST --> CAMP
    GUEST --> GMAIL
    GUEST --> WA
    OPER["Reception and owner"] --> UI
    WWW --> BAPI
    BAPI --> MYSQL
    UI --> GW
    GW --> API
    GW --> STATE
    API --> DB
    API --> BAPI
    CAMP --> GMAIL
    MAIL --> GMAIL
    MAIL --> DB
    WASYNC --> WA
    WASYNC --> DB
    API --> GMAIL
    ARR --> DB
    ARR --> NTFY
    WEEK --> DB
    WEEK --> NTFY
    WATCH --> NTFY
    WATCH --> GW
    GATUS --> GW
    POG --> DB
    MAINT --> BKP
    CERT --> GW
    AGRO --> RUNSV
    RUNSV --> API
    RUNSV --> GW
    API --> NBP
    GF --> GRSRC
    GF --> LLM
    GF --> LLMR
    GF --> GDB
    API --> GDB
    GL --> RUNNER
    RUNNER --> API
    GL --> WWW
    GL --> BAPI
    GH --> GL
    GL --> GITEA
    GL --> SB
    OPS --> GL
    ASSETS --> WWW
```

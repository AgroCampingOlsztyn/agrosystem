# Mapa systemu AgroCamping

Strzałka pokazuje kierunek wywołania albo kierunek zapisu.

```mermaid
%%{init: {"flowchart": {"curve": "step"}}}%%
flowchart TB
    subgraph EXT["Usługi zewnętrzne"]
        GMAIL["Gmail: IMAP i SMTP"]
        CAMP["Campcation"]
        WA["WhatsApp Business"]
        NTFY["ntfy"]
        NBP["NBP: kurs EUR"]
        GRSRC["Źródła ogłoszeń o dotacjach"]
        LLMR["Dostawca LLM w stylu OpenRouter: opcjonalny"]
    end

    subgraph HOST["Hosting WWW"]
        WWW["Strona agrocamping.eu: Next.js, eksport statyczny"]
        BAPI["Booking API: Node.js, Passenger"]
        MYSQL[("MySQL: baza WWW")]
    end

    subgraph RECEPTION["Host recepcji"]
        UI["Panel recepcji: Astro"]
        GW["Gateway panelu: Node.js"]
        API["Backend recepcji: Express, Prisma"]
        DB[("SQLite: baza recepcji")]
        STATE["Stan: markery importu, sesje"]
        MAIL["Synchronizacja poczty"]
        ARR["Powiadomienia o przyjazdach"]
        WEEK["Raport tygodniowy"]
        MAINT["Utrzymanie i kopie"]
        CERT["Certyfikat panelu"]
        WATCH["Alarmy"]
        GATUS["Gatus: monitoring, Docker"]
        POG["Pogoda a ruch"]
        WASYNC["WhatsApp sync: Python, CDP"]
        AGRO["agro CLI i nadzór panelu"]
        RUNSV["runit: backend, gateway, sonda"]
        BKP[("Kopie bazy: lokalne i offsite")]
        GF["Wyszukiwarka dotacji: Python"]
        GDB[("SQLite FTS5: baza dotacji")]
        LLM["llama-server: Qwen 3.5 4B"]
        RUNNER["GitLab Runner"]
    end

    subgraph DEV["Repozytoria i wiedza"]
        GH["GitHub: repo główne"]
        GL["GitLab: lustro, CI, wiki"]
        GITEA["Gitea: lustro lokalne"]
        SB["Baza wiedzy: SilverBullet"]
        OPS["Repo operacyjne"]
        ASSETS["Biblioteka materiałów"]
    end

    GUEST["Gość"] --> WWW
    GUEST --> CAMP
    GUEST --> GMAIL
    GUEST --> WA
    OPER["Recepcja i owner"] --> UI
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

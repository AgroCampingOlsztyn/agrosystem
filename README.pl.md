# agro-system

System informacyjny kempingu obsługuje rezerwacje, recepcję, meldunek gości, kasę, pocztę od gości i stronę WWW. Wyszukiwarka dotacji ocenia ogłoszenia o dofinansowaniu lokalnym modelem AI.

[English version](README.md)

## Co robi system

- **Rezerwacje.** Strona WWW przyjmuje rezerwacje bezpośrednie przez osobne Booking API. Backend recepcji pobiera nowe rezerwacje co 60 s. Backend sprawdza podpis HMAC-SHA256 każdej odpowiedzi i zapisuje rezerwacje w 1 transakcji. Backend wysyła zajętość miejsc na stronę, więc formularz rezerwacji pokazuje faktyczną dostępność.
- **Panel recepcji.** Panel pokazuje przyjazdy, trwające pobyty i kalendarz pobytów. Recepcja edytuje rezerwacje i przydziela miejsca. Panel rozróżnia 3 role kont: `owner`, `finance` i `staff`. Backend sprawdza uprawnienia przy każdym żądaniu.
- **Meldunek.** Recepcja wypełnia i drukuje kartę meldunkową gościa. Formularz karty działa także bez sieci.
- **Kasa.** Panel zapisuje płatności i rozliczenia każdego pobytu. Raport tygodniowy podsumowuje tydzień.
- **Poczta od gości.** Zadanie synchronizacji importuje zapytania ze skrzynki pocztowej i rezerwacje z portalu kempingowego. Panel przygotowuje szkic odpowiedzi po polsku, po angielsku albo po niemiecku. Człowiek sprawdza każdy szkic przed wysyłką.
- **Powiadomienia.** Poranne powiadomienie push podaje liczbę przyjazdów bez danych gości.
- **Wyszukiwarka dotacji.** Zadanie dzienne czyta listy ogłoszeń programów dofinansowania. Lokalny model Qwen ocenia każde nowe ogłoszenie względem profilu kempingu. Wyszukiwarka zapisuje wynik w indeksie pełnotekstowym, który panel przeszukuje.

## Architektura

```mermaid
%%{init: {"flowchart": {"curve": "step"}}}%%
flowchart TB
    guest["Gość"] --> site["Strona WWW: Next.js"]
    site --> bapi["Booking API: Node.js"]
    bapi --> wdb[("MySQL")]
    staff["Recepcja"] --> panel["Panel recepcji: Astro"]
    panel --> gw["Gateway: sesje i dostęp"]
    gw --> api["Backend: Express, Prisma"]
    api --> db[("SQLite")]
    api --> bapi
    mail["Skrzynka: IMAP i SMTP"] --> sync["Synchronizacja poczty"]
    sync --> db
    api --> mail
    jobs["Zadania okresowe: powiadomienia, raporty, kopie"] --> db
    jobs --> push["Powiadomienia push: ntfy"]
    grants["Wyszukiwarka dotacji: Python"] --> llm["Lokalny LLM: Qwen, llama-server"]
    grants --> gdb[("SQLite FTS5")]
    api --> gdb
```

## Technologie

| Obszar | Technologie |
|---|---|
| Frontend | Astro, TypeScript, Tailwind CSS 4, service worker do pracy bez sieci, Next.js i React na stronie WWW |
| Backend | Node.js, Express, Prisma ORM, walidacja Zod, REST API, integracja usług z podpisem HMAC |
| Dane | SQLite, wyszukiwanie pełnotekstowe SQLite FTS5, MySQL, import poczty przez IMAP i SMTP |
| AI | lokalny LLM (Qwen) na `llama-server` z llama.cpp, API zgodne z OpenAI, opcjonalny dostawca zdalny, zbieracz danych w Pythonie |
| Infrastruktura | Linux, usługi runit, Docker, Tailscale, monitoring Gatus, powiadomienia push ntfy, hosting DirectAdmin z Passengerem |
| Testy i CI | GitLab CI z własnym runnerem, test runner Node.js, `astro check`, Python `unittest`, testy kontraktowe UI i CSS, kontrola diagramów Mermaid |

## Dokumentacja

Dokumentacja architektury zawiera widoki C4 i UML, rozdziały arc42 i rekordy decyzji architektonicznych (ADR). Autor zapisuje diagramy w Mermaid.

Pełna mapa komponentów: [docs/system-map.pl.md](docs/system-map.pl.md).

### Rozwój systemu

![Animacja: bryła o 6 równych osiach rośnie od 0 do 100 % między lipcem a wrześniem 2026. Osie: strona WWW 545 commitów (waga 25,4 %), dokumentacja 536 (25,0 %), backend recepcji 356 (16,6 %), skrypty i usługi 267 (12,4 %), panel recepcji 265 (12,3 %), Booking API 178 (8,3 %).](docs/growth.pl.gif)

Każda część systemu to 1 wymiar. Osie mają równą długość i równe kąty między sobą. Dane: 1811 commitów z historii git, od 2026-07-06 do 2026-09-27. 1 commit może zmieniać kilka części.

Waga części to jej udział w sumie zmian. Grubość osi pokazuje wagę:

$$w_i = \frac{n_i}{\sum_{j=1}^{6} n_j}, \qquad P = \sum_{i=1}^{6} w_i\, s_i$$

gdzie $n_i$ to liczba commitów, które zmieniły część $i$, $s_i$ to postęp osi $i$ (od 0 do 1), a $P$ to postęp ważony.

## Licencja

[MIT](LICENSE). Autor: Maciej Szulia.

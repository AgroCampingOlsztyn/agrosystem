# Mapa systemu AgroCamping

Strzałka pokazuje kierunek wywołania albo kierunek zapisu.

Mapa ma 37 komponentów na 5 diagramach. Komponent, który działa w więcej niż 1 obszarze, jest na więcej niż 1 diagramie.

## Goście, rezerwacje i panel recepcji

![Gość kontaktuje się z kempingiem przez stronę WWW, Campcation, e-mail lub WhatsApp. Strona wywołuje Booking API z bazą MySQL. Recepcja używa panelu; gateway panelu wywołuje backend. Backend zapisuje dane w SQLite i wywołuje Booking API, Gmail oraz kurs NBP.](diagrams/map-bookings.pl.svg)

## Poczta, wiadomości i zadania dzienne

![Synchronizacja poczty, synchronizacja WhatsApp, powiadomienia o przyjazdach, raport tygodniowy i zadanie pogody używają bazy recepcji. Synchronizacje łączą się z Gmail i WhatsApp Business. Powiadomienia i raport wychodzą przez ntfy.](diagrams/map-messages.pl.svg)

## Utrzymanie i monitoring

![Strzałki prowadzą z agro CLI do runit, z runit do backendu i do gatewaya, z Gatus, z certyfikatu panelu i z alarmów do gatewaya, z alarmów do ntfy oraz z utrzymania do kopii bazy.](diagrams/map-operations.pl.svg)

## Wyszukiwarka dotacji

![Wyszukiwarka czyta źródła ogłoszeń, pyta lokalny llama-server albo opcjonalnego dostawcę LLM i zapisuje wynik w bazie SQLite FTS5. Backend recepcji czyta tę samą bazę.](diagrams/map-grants.pl.svg)

## Repozytoria, CI i wdrożenie

![Strzałki prowadzą z GitHuba i z repo operacyjnego do GitLaba, z GitLaba do lustra Gitea, bazy wiedzy, strony WWW, Booking API i GitLab Runnera, z runnera do backendu recepcji oraz z biblioteki materiałów do strony WWW.](diagrams/map-repositories.pl.svg)

Źródła diagramów: katalog [diagrams](diagrams), format [D2](https://d2lang.com).

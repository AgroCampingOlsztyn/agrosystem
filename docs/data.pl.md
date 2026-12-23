# Dane systemu i informacja biznesowa

[English version](data.md)

## Współpraca z klientem

Klientem systemu jest kemping, a klientem kempingu jest gość. Tabela pokazuje, jakie dane zostawia każdy krok współpracy i na jakie pytanie biznesowe odpowiadają.

| Krok | Dane w systemie | Pytanie biznesowe |
|---|---|---|
| Gość pyta o pobyt | kanał, język, daty pobytu, czas odpowiedzi | Ile zapytań kończy się rezerwacją? Czy szybsza odpowiedź to zmienia? |
| Gość rezerwuje | źródło rezerwacji, data rezerwacji, przyjazd, wyjazd, liczba osób | Który kanał daje najwięcej nocy? Z jakim wyprzedzeniem goście rezerwują? |
| Recepcja przydziela miejsce | miejsce, rodzaj pojazdu, prąd | Które miejsca zarabiają najwięcej? Ile miejsc z prądem potrzeba? |
| Gość przyjeżdża | kraj, liczba nocy | W jakich językach kierować reklamę? |
| Gość płaci | kwota, forma płatności, dzień | Jaki jest przychód na noc? Ile gotówki ma być w kasie? |
| Kemping szuka dotacji | ogłoszenie, termin, ocena modelu AI | Na który nabór warto przygotować wniosek? |

## Przykład: który kanał sprzedaje najlepiej

Liczby w tej tabeli są wymyślone. Pokazują sposób liczenia, a nie wyniki kempingu.

| Kanał | Rezerwacje | Noce | Przychód (zł) | Prowizja | Po prowizji (zł) | Na noc (zł) | Nocy na rezerwację |
|---|---|---|---|---|---|---|---|
| Strona WWW | 40 | 120 | 14 400 | 0 % | 14 400 | 120 | 3,0 |
| Portal kempingowy | 25 | 50 | 6 500 | 10 % | 5 850 | 117 | 2,0 |
| Telefon i e-mail | 10 | 40 | 4 400 | 0 % | 4 400 | 110 | 4,0 |

Informacja biznesowa z przykładu: strona WWW daje najwięcej nocy i najwyższy przychód na noc, a goście z telefonu i e-maila zostają najdłużej. Decyzja do rozważenia: ile budżetu reklamy dać każdemu kanałowi.

## Dane o rozwoju systemu

| Część | Commity | Waga | Linie kodu bez testów |
|---|---|---|---|
| Strona WWW | 560 | 25,7 % | 19 574 |
| Dokumentacja | 539 | 24,7 % | pliki Markdown |
| Backend recepcji | 361 | 16,5 % | 27 771 |
| Skrypty i usługi | 274 | 12,6 % | 21 189 |
| Panel recepcji | 267 | 12,2 % | 23 886 |
| Booking API | 181 | 8,3 % | 7 924 |

Co z tego wynika:

- Testy to 62 633 z 163 608 linii, czyli 38 %. Zmianę sprawdza automat, zanim trafi do recepcji.
- Waga pozwala podzielić koszt. Przykład: z budżetu 10 000 zł na Booking API przypada 830 zł, a na stronę WWW 2 570 zł.
- Co czwarta zmiana dotyczy dokumentacji, więc nowa osoba ma z czego poznać system.

Historia zmian tego repozytorium, z linkiem do każdego commita: [commits/main](https://github.com/AgroCampingOlsztyn/agrosystem/commits/main).

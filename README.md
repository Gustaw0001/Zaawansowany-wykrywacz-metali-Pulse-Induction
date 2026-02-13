# Zaawansowany wykrywacz metali Pulse Induction

Projekt opisuje koncepcje zaawansowanego wykrywacza metali typu Pulse Induction (PI),
ze szczegolnym naciskiem na jakosc sygnalu i odpornosc ukladu na zaklocenia.

## Znieksztalcenia (wypaczenia) sygnalu

W systemach PI najczestsze zrodla wypaczen sygnalu to:

- przesluch miedzy cewka nadawcza i odbiorcza,
- dryft termiczny elementow analogowych,
- zaklocenia EMI z otoczenia,
- nieliniowosc wzmacniaczy i przetwornikow ADC,
- niestabilne zasilanie podczas impulsu nadawczego.

### Typowe objawy

- dryf poziomu bazowego,
- asymetria odpowiedzi impulsowej,
- wzrost szumu tla i spadek czulosci,
- falszywe detekcje przy zmianie temperatury lub gruntu.

### Strategie ograniczania znieksztalcen

1. Stabilizacja toru analogowego i zasilania.
2. Ekranowanie oraz poprawne prowadzenie masy.
3. Filtracja cyfrowa i usrednianie wielu probek.
4. Kalibracja offsetu i kompensacja dryftu temperaturowego.
5. Porownywanie okien czasowych odpowiedzi sygnalu zamiast pojedynczej probki.

## Cel projektu

Stworzenie bazy wiedzy i praktycznych wskazowek do budowy ukladu PI, ktory:

- wykrywa male obiekty metalowe,
- zachowuje stabilnosc w trudnych warunkach,
- minimalizuje wypaczenia sygnalu w torze pomiarowym.

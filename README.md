# Finance Manager

Aplikacja do zarządzania finansami osobistymi: konta, przychody, wydatki, budżet i raporty.

## Autorzy

- Bartosz Derda
- Dominik Matczak

## Wymagania funkcjonalne

## Aktorzy
- Użytkownik – jedyna osoba korzystająca z aplikacji, zarządza swoimi finansami (aplikacja jednoużytkownikowa, bez logowania)
- System – aplikacja wykonująca operacje automatyczne (walidacja, zapis, powiadomienia)

## Funkcjonalności

### Konta
- [ ] Użytkownik zakłada konto (gotówkowe, bankowe, cel oszczędnościowy) z saldem początkowym
- [ ] Użytkownik może ustawić limit debetu konta bankowego (domyślnie 0)
- [ ] Użytkownik ustala kwotę docelową celu oszczędnościowego
- [ ] System wylicza postęp celu w % na podstawie jego salda
- [ ] Użytkownik edytuje dane konta
- [ ] Użytkownik usuwa konto po potwierdzeniu, a jego transakcje zostają w historii
- [ ] System nie pozwala przekroczyć limitu debetu ani zejść poniżej 0 na pozostałych kontach

### Transakcje
- [ ] Użytkownik dodaje przychód
- [ ] Użytkownik dodaje wydatek
- [ ] Użytkownik wykonuje przelew między kontami
- [ ] Użytkownik edytuje transakcję
- [ ] Użytkownik usuwa transakcję
- [ ] System automatycznie koryguje saldo po dodaniu, edycji lub usunięciu transakcji
- [ ] Użytkownik dodaje opis / notatkę do transakcji
- [ ] Użytkownik ustawia datę transakcji (System domyślnie wstawia dzisiejszą)
- [ ] Użytkownik definiuje transakcję cykliczną (np. czynsz, subskrypcja)
- [ ] System automatycznie dodaje transakcje cykliczne w ustalonym terminie

### Kategorie
- [ ] System tworzy domyślne kategorie
- [ ] Użytkownik dodaje, edytuje i usuwa własne kategorie
- [ ] System oznacza transakcje z usuniętej kategorii jako „Bez kategorii”

### Historia i wyszukiwanie
- [ ] Użytkownik przegląda historię transakcji
- [ ] Użytkownik filtruje historię po koncie, kategorii i zakresie dat
- [ ] Użytkownik sortuje transakcje po dacie lub kwocie
- [ ] Użytkownik wyszukuje transakcje po opisie

### Raporty i statystyki
- [ ] Użytkownik sprawdza saldo każdego konta i saldo łączne
- [ ] Użytkownik generuje podsumowanie miesiąca (przychody − wydatki = bilans)
- [ ] Użytkownik wyświetla wydatki wg kategorii (kwota i % udziału)
- [ ] Użytkownik porównuje bieżący miesiąc z poprzednim
- [ ] Użytkownik przegląda największe wydatki w wybranym okresie

### Budżety i cele
- [ ] Użytkownik ustala miesięczny limit wydatków dla kategorii
- [ ] System ostrzega użytkownika po przekroczeniu budżetu
- [ ] Użytkownik tworzy cel oszczędnościowy (kwota docelowa)
- [ ] System wylicza postęp realizacji celu w %

### Dane
- [ ] System zapisuje dane do pliku
- [ ] System wczytuje dane z pliku przy uruchomieniu
- [ ] Użytkownik eksportuje historię transakcji 
- [ ] Użytkownik importuje transakcje 
- [ ] System tworzy kopię zapasową

### Walidacja i obsługa błędów
- [ ] System waliduje dane wejściowe
- [ ] System odrzuca operację przy braku środków i informuje użytkownika
- [ ] System prosi użytkownika o potwierdzenie przed usunięciem danych


#### Zakres opcjonalny
- [ ] Użytkownik definiuje, edytuje i usuwa transakcje cykliczne
- [ ] System wyświetla nadchodzące transakcje cykliczne
- [ ] System przy uruchomieniu dodaje transakcje cykliczne, których termin minął
- [ ] Użytkownik wyszukuje transakcje po opisie
- [ ] Użytkownik porównuje bieżący miesiąc z poprzednim
- [ ] Użytkownik przegląda największe wydatki w wybranym okresie
- [ ] Użytkownik eksportuje i importuje transakcje (CSV)
- [ ] System tworzy kopię zapasową danych
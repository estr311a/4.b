# Notatnik 4.b — konstytucja i pierwsza decyzja

Repozytorium zaczyna się od dokumentów, bez kodu. Pierwszy commit zawiera `konstytucja.md` i `decyzje/0001-format-pliku-notatek.md`. Opis decyzji opiera się na formacie rzeczywiście użytym w notatniku z zadania 3.2: etykiety `Data:`, `Tytuł:` i `Treść:`, najnowszy wpis na górze oraz jedna pusta linia między wpisami.

## Gdzie zapisać podane zdania

Poniżej klasyfikuję rodzaj każdego zdania i wskazuję właściwe miejsce; zdania o decyzjach nie muszą opisywać wyborów dokonanych w tym repozytorium.

### Plik reguł projektu (np. `AGENTS.md`)

1. **Metoda nie może być dłuższa niż dwadzieścia linii.** To reguła organizacji kodu.
2. **Nie zmieniaj plików, o które nie było prośby.** To reguła pracy agenta nad repozytorium.
3. **Wszystkie pliki w UTF-8.** Jako ogólna konwencja dla plików projektu należy do reguł; wymagania dotyczące konkretnego pliku z danymi należałoby wpisać do specyfikacji.

### Specyfikacja

4. **Kiedy tytuł notatki jest pusty, przycisk zapisu jest nieaktywny.** To zachowanie konkretnej funkcji.
5. **Notatki sortujemy od najnowszej.** To wymaganie dotyczące zachowania aplikacji.
6. **Program uruchamia się w mniej niż dwie sekundy.** To mierzalne kryterium działania programu.

### Konstytucja

7. **Program nie wymaga połączenia z internetem.** Dwuznaczne: jeśli to stała obietnica dla całego programu, należy do konstytucji; jeśli dotyczy tylko jednej funkcji, do jej specyfikacji. Przyjmuję tu pierwsze znaczenie.
8. **Program jest dla jednej osoby na jednym komputerze.** To niezmienna granica zakresu programu.
9. **Komunikaty o błędach są po polsku.** Dwuznaczne: dla wszystkich funkcji to zasada konstytucji; dla jednej funkcji — wymaganie jej specyfikacji. Przyjmuję znaczenie ogólne.
10. **Dane nigdy nie opuszczają komputera użytkownika.** To stała gwarancja dotycząca prywatności.

### Zapis decyzji

11. **Wybraliśmy Markdown zamiast JSON, bo plik ma być czytelny w edytorze.** To uzasadnienie konkretnego wyboru projektowego, więc należy do zapisu decyzji. W `0001` zapisujemy faktyczny format poprzedniego notatnika, a nie ten przykładowy wybór.
12. **Zrezygnowaliśmy z wyszukiwania w tej wersji, bo wydłużyłoby tydzień o drugi.** To powód ograniczenia zakresu i powinien zostać zapisany jako decyzja.

## Przykład zasady z szablonu Spec Kit

Komentarz przykładowy w szablonie proponuje testy integracyjne dla kontraktów bibliotek, komunikacji między usługami i współdzielonych schematów. Taka zasada byłaby bezprzedmiotowa dla małego, lokalnego notatnika bez usług ani współdzielonych kontraktów.

## Źródło

- GitHub Spec Kit, [szablon konstytucji](https://raw.githubusercontent.com/github/spec-kit/main/templates/constitution-template.md), sprawdzono 2026-12-01.

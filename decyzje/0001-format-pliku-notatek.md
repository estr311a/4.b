# 0001 — Format pliku z notatkami

**Kontekst:** W notatniku z zadania 3.2 notatki trafiały do `notatki.md`. Każdy wpis zawierał datę i godzinę, tytuł oraz treść oznaczone etykietami `Data:`, `Tytuł:` i `Treść:`. Nowsze wpisy były na górze, a bloki rozdzielała jedna pusta linia.

**Decyzja:** Zachowujemy jeden plik `notatki.md` w UTF-8. Każdy wpis ma etykiety `Data: RRRR-MM-DD GG:MM:SS`, `Tytuł:` i `Treść:`; treść może zajmować wiele linii. Najnowszy wpis znajduje się na górze, a wpisy rozdziela jedna pusta linia.

**Odrzucone:** JSON jest czytelniejszy dla programu niż dla osoby edytującej plik. Osobny plik dla każdej notatki niepotrzebnie rozrastałby folder. Nagłówki Markdown użyte w przykładzie z lekcji nie odpowiadają formatowi rzeczywiście zastosowanemu w naszym notatniku z zadania 3.2.

**Skutki:** Plik można czytać i poprawiać bez aplikacji, a format zachowuje zgodność z poprzednim notatnikiem. Przy każdym zapisie trzeba przepisać cały plik, by utrzymać najnowszy wpis na górze. Wielowierszowa treść wymaga też ostrożnego rozpoznawania granic wpisów.

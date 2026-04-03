# Ćwiczenie: Analiza danych uczelni z użyciem LINQ
 
Konsolowe narzędzie do analizy danych uczelnianych przy użyciu zapytań LINQ w C#. Projekt symuluje codzienną pracę koordynatora programu studiów – wyszukiwanie studentów, sprawdzanie zapisów, generowanie zestawień i raportów przekrojowych.
 
---
 
## Kontekst biznesowy
 
Aplikacja wspiera biuro organizacji studiów w szybkim odpowiadaniu na pytania dotyczące studentów, przedmiotów, prowadzących i zapisów. Kod odzwierciedla sposób myślenia znany z zapytań SQL, wykorzystując możliwości LINQ w C#.
 
---
 
## Struktura projektu
 
```
├── Program.cs                  # Punkt wejścia, menu konsolowe
├── Models/
│   ├── Student.cs
│   ├── Przedmiot.cs
│   ├── Prowadzacy.cs
│   └── Zapis.cs
├── Data/
│   └── DaneUczelni.cs          # Statyczne kolekcje z danymi przykładowymi
└── Exercises/
    └── ZadaniaLinq.cs          # ← Tutaj uzupełniasz metody
```
 
---
 
## Co otrzymujesz
 
- Gotową aplikację konsolową z menu
- Klasy modelu: `Student`, `Przedmiot`, `Prowadzacy`, `Zapis`
- Klasę `DaneUczelni` ładującą dane do statycznych kolekcji
- Klasę `ZadaniaLinq` z metodami do uzupełnienia
- Komentarze nad każdą metodą z opisem zadania i odpowiednikiem SQL
 
---
 
## Zakres implementacji
 
Uzupełnij metody w pliku `Exercises/ZadaniaLinq.cs`. Każda metoda powinna zwracać kolekcję napisów (`IEnumerable<string>`), które aplikacja wypisze po wybraniu opcji z menu.
 
| # | Operator | Opis |
|---|----------|------|
| 1 | `Where` | Filtrowanie danych |
| 2 | `Select` | Projekcja danych |
| 3 | `OrderBy`, `ThenBy` | Sortowanie |
| 4 | `FirstOrDefault` | Pobranie pojedynczego elementu |
| 5 | `Any`, `All` | Sprawdzenie warunku |
| 6 | `Count` | Zliczanie rekordów |
| 7 | `Distinct` | Usuwanie duplikatów |
| 8 | `Skip`, `Take` | Stronicowanie |
| 9 | `Join` | Łączenie danych |
| 10 | `SelectMany` | Spłaszczanie danych |
| 11 | `GroupBy` | Grupowanie rekordów |
| 12 | `Average`, `Max` | Podstawowe agregacje |
 
---
 
## Wyzwania złożone
 
Cztery dodatkowe zapytania łączące kilka operatorów LINQ – odpowiednik bardziej realistycznych raportów biznesowych:
 
1. **Studenci z więcej niż jednym aktywnym zapisem**
2. **Przedmioty startujące w kwietniu 2026 bez ocen końcowych**
3. **Prowadzący i średnia ocen ze wszystkich ich przedmiotów**
4. **Miasta studentów oraz liczba aktywnych zapisów**
 
---
 
## Przykładowe menu
 
```csharp
Console.WriteLine("0. Podsumowanie danych wejściowych");
Console.WriteLine("1. Studenci z Warszawy");
Console.WriteLine("2. Adresy e-mail studentów");
Console.WriteLine("3. Studenci posortowani alfabetycznie");
// ...
```
 
---
 
## Sugerowany sposób pracy
 
1. Uruchom aplikację i wybierz opcję `0`, aby zobaczyć podsumowanie danych wejściowych.
2. Przeczytaj komentarz nad wybraną metodą w klasie `ZadaniaLinq`.
3. Spróbuj najpierw zapisać zapytanie w stylu SQL, a dopiero potem przepisz je do składni LINQ.
4. Zadbaj o czytelny format wyniku, tak aby łatwo było ocenić poprawność działania.
5. Po każdej zmianie uruchom aplikację ponownie i sprawdź wynik z poziomu menu.
 
---
 
## Kryteria oceny
 
- ✅ Poprawne użycie operatorów LINQ
- ✅ Zgodność wyniku z opisem zadania
- ✅ Czytelność i prostota zapytania
- ✅ Umiejętność łączenia wielu operatorów w bardziej złożonych przypadkach
 
---
 
## Wymagania
 
- .NET 8 lub nowszy
- Brak zewnętrznych zależności – wszystkie dane są w pamięci

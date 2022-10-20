## Niefunkcjonalne

**wydajność**
- Z aplikacji powinno jednocześnie korzystać do dziesięciu użytkowników.
- Aplikacja powinna odpowiadać na zapytanie użytkownika w czasie do dwóch sekund po wygenerowaniu zapytania.

**bezpieczeństwo**
- Aplikacja nie gwarantuje bezpieczeństwa w przypadku udostępnienia endpointu w sieci. Należy z niej korzystać wyłącznie w sieciach prywatnych,

**kompatybilność z przeglądarkami**
- Aplikacja powinna poprawnie działać na przeglądarkach Mozilla Firefox i Chrome.

**dostępność/niezawodność**
- Aplikacja powinna być dostępna do samodzielnego uruchomienia na komputerze użytkownika poprzez dostarczony plik `docker-compose` i obrazy dockerowe.
- Aplikacja powinna być wspierana do lutego 2023 r.

**wsparcie**
- Użytkownik może zgłaszać błędy za pomocą zgłoszeń issue na Githubie.
- Aplikacja powinna archiwizować na dysku użytkownika logi, które można będzie poddać analizie w celu diagnostyki systemu.

**sposób wdrożenia**
- Do obsługi aplikacji na podstawowym poziomie powinno wystarczyć dostarczone README, a na zaawansowanym znajomość systemów rozproszonych i technologii kontenerów.
- Aplikacja powinna być przetestowana na Linuxie Ubuntu 22.04, a do jej uruchomienia powinny być wymagane programy
```
git
docker
docker-compose
```

## Funkcjonalne
1. Użytkownik powinien mieć możliwość wprowadzenia do systemu tekstu reprezentującego post internetowy i wyświetlić tekstowo-wizualną reprezentację odpowiedzi wygenerowanej przez system, czyli analizy sentymentu wykonanej na poście.
2. Użytkownik powininen móc wyświetlić listę wszystkich dotychczas wprowadzonych postów wraz z analizami wygenerowanymi przez system dla każdego z nich.
3. System wygeneruje analizę sentymentu dla postu wprowadzonego przez użytkownika.
## Architektura systemu

![image](https://user-images.githubusercontent.com/68602484/197267603-d9fdb349-5529-4857-a2ec-8714f2ebb7a5.png)

Wszystkie z powyższych komponentów stanowią niezależne kontenery. Zestaw serwisów komponowany oraz orkiestrowany będzie przy użyciu `docker-compose`.

Serwisy zostaną zaimplementowane przy użyciu języka `python`. Aplikacja webowa napisana będzie przy pomocy frameworka `react`. Komunikacja pomiędzy komponentami będzie odbywała się przy użyciu `fastapi` / `gRPC`.

Przechowywanie danych zapewni relacyjna baza danych `postgres`
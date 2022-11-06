## Architektura systemu

![Untitled Diagram drawio(2)](https://user-images.githubusercontent.com/68602484/200163751-c6139669-2f1e-4e1a-8dc3-a1ce61e0c890.png)


Wszystkie z powyższych komponentów stanowią niezależne kontenery. Zestaw serwisów komponowany oraz orkiestrowany będzie przy użyciu `docker-compose`.

Serwisy zostaną zaimplementowane przy użyciu języka `python`. Aplikacja webowa napisana będzie przy pomocy frameworka `react`. Komunikacja pomiędzy komponentami będzie odbywała się przy użyciu `rest` / `gRPC`.

Przechowywanie danych zapewni relacyjna baza danych `postgres`
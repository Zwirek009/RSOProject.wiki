# Skalowalność i replikacja mikroserwisów

Każdy mikroserwis wchodzący w skład projektu może być replikowany niezależnie. Takie podejście zapewnia skalowalność systemu w zależności od obciążenia konkretnego mikroserwisu.

Do obsługi skalowalności planujemy wykorzystać Docker Swarm. Narzędzie to pozwala na elastyczną skalowalność rozwiązania opartą na replikacji kontenerów (budowanie tzw. _swarm_ czyli roju serwisów) na jednej lub więcej maszyn hostujących. Docker Swarm pozwala na automatyczne równoważenie obciążenia pomiędzy instancjami replikowanych serwisów. Odwołanie do którejkolwiek instancji powoduje zastosowanie algorytmów równoważenia obciążenia i możliwie optymalnie przekierowuje obciążenie pomiędzy instancjami (ang. _load balancing_).

Rój instancji serwisu składa się z jednostek:
* _manager_ - jednostka sterująca wykonywaniem akcji (zadań) w roju
* _worker_ - jednostka wykonująca akcje przydzielone jej przez jednostkę master

Propozycja
Rój instancji serwisu składa się z jednostek:
* instancji mikroserwisów rozłożonych na jeden lub wiele hostów
* instancji baz danych z których korzystają mikroserwisy, na każdym hoście na którym działa jeden rodzaj mikroserwisu musi działać jedna instancja bazy danych.

Używając co najmniej kilku instancji serwisów w przypadku awarii części z nich, mikroserwisy (a tym samym rój ich instancji) nadal będą funkcjonować prawidłowo - narzędzie automatycznie rozdysponuje ruch pomiędzy działające instancje.

Dzięki zastosowaniu Docker Swarm będzie możliwe także niezależne skalowanie każdego z mikroserwisów w zależności od ich obciążenia, dzięki czemu maksymalnie wykorzystamy dostępne zasoby, aby zapewnić jak najlepszą wydajność całego systemu.

### Uwaga do aktualnego stanu realizacji systemu
Do prawidłowego funkcjonowania replikacji opartej na Docker Swarm z kontenerów mikroserwisów należy wydzielić bazy danych do oddzielnych kontenerów. 

Kontenery z bazami danych nie powinny być replikowane w taki sam sposób jak mikroserwisy. Na jeden mikroserwis powinna przypadać jedna instancja dedykowanej mu bazy danych w celu ograniczenia używanej przestrzeni dyskowej przy jednoczesnym zapewnieniu szybkiego dostępu.

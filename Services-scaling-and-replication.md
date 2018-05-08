# Skalowalność i replikacja mikroserwisów

Każdy mikroserwis wchodzący w skład projektu może być replikowany niezależnie. Takie podejście zapewnia skalowalność systemu w zależności od obciążenia konkretnego mikroserwisu.

Do obsługi skalowalności planujemy wykorzystać Docker Swarm. Narzędzie to pozwala na elastyczną skalowalność rozwiązania opartą na replikacji kontenerów (budowanie tzw. _swarm_ czyli roju serwisów). Docker Swarm pozwala na automatyczne równoważenie obciążenia pomiędzy instancjami replikowanych serwisów. Odwołanie do którejkolwiek instansji powoduje zastosowanie algorytmów równoważenia obciążenia i możliwie optymalnie przekierowywuje obciążenie pomiędzy instancjami.

## Uwaga do aktualnego stanu realizacji systemu
Do prawidłowego funkcjonowania replikacji opartej na Docker Swarm należy wydzielić używane bazy danych poza kontenery mikroserwisów. Kontenery z bazami danych nie powinny być replikowane przy użyciu Docker Swarm (więcej o replikacji bazy danych w wiki ...TODO odnośnik...)


### Propozycja: Uwaga do aktualnego stanu realizacji systemu
Do prawidłowego funkcjonowania replikacji opartej na Docker Swarm z kontenerów mikroserwisów należy wydzielić bazy danych do oddzielnych kontenerów. 
Kontenery z bazami danych nie powinny być replikowane w taki sam sposób jak mikroserwisy. Na jeden host powinna przypadać jedna instancja bazy danych w celu ograniczenia używanej przestrzeni dyskowej przy jednoczesnym zapewnieniu szybkiego dostępu. (więcej o replikacji bazy danych w wiki ...TODO odnośnik...)



TODO do dopieszczenia
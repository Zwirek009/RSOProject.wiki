# Skalowalność i replikacja mikroserwisów

Każdy mikroserwis wchodzący w skład projektu może być replikowany niezależnie. Takie podejście zapewnia skalowalność systemu w zależności od obciążenia konkretnego mikroserwisu.

Do obsługi skalowalności planujemy wykorzystać Docker Swarm. Narzędzie to pozwala na elastyczną skalowalność rozwiązania opartą na replikacji kontenerów (budowanie tzw. _swarm_ czyli roju serwisów). Docker Swarm pozwala na automatyczne równoważenie obciążenia pomiędzy instancjami replikowanych serwisów. Odwołanie do którejkolwiek instancji powoduje zastosowanie algorytmów równoważenia obciążenia i możliwie optymalnie przekierowywuje obciążenie pomiędzy instancjami.

Rój instancji serwisu składa się z jednostek:
* master - jednostka sterująca wykonywaniem akcji w roju (może także sama wykonywać 
* slave ...

Rój instancji serwisu zapewnia 

### Uwaga do aktualnego stanu realizacji systemu
Do prawidłowego funkcjonowania replikacji opartej na Docker Swarm z kontenerów mikroserwisów należy wydzielić bazy danych do oddzielnych kontenerów. 
Kontenery z bazami danych nie powinny być replikowane w taki sam sposób jak mikroserwisy. Na jeden mikroserwis powinna przypadać jedna instancja dedykowanej mu bazy danych w celu ograniczenia używanej przestrzeni dyskowej przy jednoczesnym zapewnieniu szybkiego dostępu.

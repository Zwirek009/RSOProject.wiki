Nowe rozporządzenie o danych osobowych (RODO) zaczyna obowiązywać od maja tego roku. Nakłada on wiele nowych obowiązków na podmioty przechowujące i przetwarzające dane osobowe. Dlatego nasz serwis powinien być zaprojektowany tak, by zapewniać zgodność z nowym prawem.
Projektowany system powinien posiadać następujące cechy.
* Użytkownik musi wyrazić zgodę na przechowywanie i przetwarzanie jego danych w systemie
* Użytkownik musi zostać poinformowany o sposobie i celu przetwarzania jego danych oraz o podmiotach mających do nich dostęp
* Dane użytkownika muszą być odpowiednio zabezpieczone przed kradzieżą i zaginięciem
* Użytkownik może zażądać udostępnienia mu jego wszystkich danych przechowywanych w systemie
* Użytkownik może wycofać zgodę na przetwarzanie jego danych lub zażądać ich usunięcie, w obu przypadkach skutkuje to usunięciem danych z systemu
* Usunięcie danych może nastąpić maksymalnie po 1 miesiącu od żądania

Zapewnienie takich cech systemu może być problematyczne. Szczególną uwagę należy poświęcić mechanizmom tworzenia i przywracania kopii zapasowych. W myśl rozporządzenia, w przypadku żądania usunięcia danych użytkownika należy usunąć je z systemu. Usuwanie danych z zarchiwizowanych kopii zapasowych jest technicznie bardzo trudne ponieważ mogą one się znajdować na nośnikach jednokrotnego zapisu bądź też przechowywane poza systemem. Proponowanym [[link]](http://prawo.gazetaprawna.pl/artykuly/1100969,giodo-usuniecie-danych-osobowych-kopia-zapasowa.html) rozwiązaniem (podobno zgodnym z RODO) jest stworzenie mechanizmu black-list w których zapisuje się zbiory danych, które zostały 'usunięte' z systemu i nie mogą zostać przywrócone w momencie odtwarzania systemu z kopii zapasowej. Oczywiście black-listy nie mogą zawierać danych osobowych. Mogą jednak zawierać, na przykład, sztuczny identyfikator usuniętego użytkownika. W momencie przywracania kopii zapasowej dane skojarzone z takim identyfikatorem nie zostają przywrócone, w niektórych przypadkach mogą zostać też zastąpione danymi "pustymi" albo informacją o usunięciu.

 


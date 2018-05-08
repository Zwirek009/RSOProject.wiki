As RODO was introduced in May, our service should be compatible with the new law.
RODO require functionality described below:
* User must agree for personal data storage in system
* User must be informed how it's data will be processed, when it will be deleted and who will get access to it/use it and why.
* User can request it's all personal data. (can be provided in pdf for example)
* User can cancel it's agreement or request data deletion.
* In both cases data should be deleted in maximum 1 month (except some exceptions).
* Also data in backups should be modified. Backups are usually made for data safety or for archiving reasons. In the first case proposed [[link]](http://prawo.gazetaprawna.pl/artykuly/1100969,giodo-usuniecie-danych-osobowych-kopia-zapasowa.html) method for dealing with RODO is to create auxiliary list of records which should be removed during backup restore. In second case data should be deleted immediately, so this two things must be separated.

Nowe rozporządzenie o danych osobowych (RODO) zaczyna obowiązywać od maja tego roku. Nakłada on wiele nowych obowiązków na podmioty przechowujące i przetwarzające dane osobowe. Dlatego nasz serwis powinien być zaprojektowany tak, by zapewniać zgodność z nowym prawem.
Projektowany system powinien posiadać następujące cechy.
* Użytkownik musi wyrazić zgodę na przechowywanie i przetwarzanie jego danych w systemie
* Użytkownik musi zostać poinformowany o sposobie i celu przetwarzania jego danych oraz o podmiotach mających do nich dostęp
* Dane użytkownika muszą być odpowiednio zabezpieczone przed kradzieżą i zaginięciem
* Użytkownik może zażądać udostępnienia mu jego wszystkich danych przechowywanych w systemie
* Użytkownik może wycofać zgodę na przetwarzanie jego danych lub zażądać ich usunięcie, w obu przypadkach skutkuje to usunięciem danych z systemu
* Usunięcie danych może nastąpić maksymalnie po 1 miesiącu od żądania

Zapewnienie takich cech systemu może być problematyczne. Szczególną uwagę należy poświęcić mechanizmom tworzenia i przywracania kopii zapasowych. W myśl rozporządzenia, w przypadku żądania usunięcia danych użytkownika należy usunąć je z systemu. Usuwanie danych z zarchiwizowanych kopii zapasowych jest technicznie bardzo trudne ponieważ mogą one się znajdować na nośnikach jednokrotnego zapisu bądź też przechowywane poza systemem. Proponowanym [[link]](http://prawo.gazetaprawna.pl/artykuly/1100969,giodo-usuniecie-danych-osobowych-kopia-zapasowa.html) rozwiązaniem (podobno zgodnym z RODO) jest stworzenie mechanizmu black-list w których zapisuje się zbiory danych, które zostały 'usunięte' z systemu i nie mogą zostać przywrócone w momencie odtwarzania systemu z kopii zapasowej. Oczywiście black-listy nie mogą zawierać danych osobowych. Mogą jednak zawierać, na przykład, sztuczny identyfikator usuniętego użytkownika. W momencie przywracania kopii zapasowej dane skojarzone z takim identyfikatorem nie zostają przywrócone, w niektórych przypadkach mogą zostać też zastąpione danymi "pustymi" albo informacją o usunięciu.

 


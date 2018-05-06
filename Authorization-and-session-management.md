Schemat przebiegu autoryzacji użytkownika oraz zarządzania sesją:
![authorization scheme](https://github.com/Zwirek009/RSOProject/blob/master/wiki/authorization_scheme.png)

Kontenery dockerowe odpowiedzialne za autoryzacje oraz uwierzytelnianie to:
* redis - baza no-sql, key-value, zapisywane są w niej sesje w sposób ciasteczko:sesja, narazie wszystkie sesje zapisywane są w jednej instancji redisa, można zrobić to tak, że redis będzie zapisywał sesje na dysku, wtedy wiele instancji redisa może korzystać z jednej pamięci. Jeżeli teraz redis przestanie działać to tracimy wszystkie sesje, jeżeli zapiszemy dane na dysku to redis po ponownym uruchomieniu ciągle będzie zwracał stworzone wcześniej sesje. Czas trwania sesji ustawiany jest w propertiesach auth-service.

* auth-service - serwer springowy podłączony w sposób automatyczny z redisem, korzysta z niego jako z bazy do zapiysywania i czytania sesji po ciasteczkach, robi to zamiast zapisywać sesję w pamięci run-time. Korzysta z sql-owej bazy in-memory H2, w bazie tej trzyma dane o zarejestrowanych userach. Wystawia 3 endpointy: 
  * POST sessions(logowanie): dane w body: username:'login usera',  password:'haslo', zwraca w headerze responsa 
set-cookie:'utworzone ciasteczko sesyjne'
  * DELETE sessions(wylogowanie): dane w headerze: cookie:'ciasteczko', zwraca OK jezeli się udało
  * GET users/current(zapytanie o zalogowanego usera): dane w headerze: cookie:'ciasteczko', zwraca id zalogowanego usera, lub 401(unathorized) jezeli ciasteczko nie odnosi się do akutalnej sesji.

Endpointy mogą wydawać się dziwne, są jednak jak najbardziej naturalne z punktu widzenia REST 
(warte przeczytania https://martinfowler.com/articles/richardsonMaturityModel.html !!!)

* api-gateway: jest to jedyny serwis widoczny z zewnątrz siecu dockerowej, są w nim zawarte zasady bezpieczeństwa aplikacji. Serwis pełni role proxy przekazującego kolejne zapytania do poszczególnych serwisów. Zasady bezpieczeńśtwa oraz reguły przekierowywania zapytań zawarte są w pliku rules.json. Api-gateway w momencie wykonywania requesta do chronionego zasobu, odpytuje najpierw auth-serwis pod endpoint users/current(dołączając oczywiście ciasteczko z headera), jeżeli auth-servie odpowie statusem OK, oraz id usera, to api-gateway do headera requesta dodaje userId:'id usera' i wysyła zapytanie do odpowiedniego serwisu który z headera pobiera id zalogowanego usera. Jest to jedyny sposób zabezpieczenia serwisów, serwisy same w sobie nie są zabezpieczone w żaden inny sposób, dlatego też nie mogą być widoczne z zewnątrz dockera( w pełni ufają api-gateway, który posiada reguły bezpieczeństwa).
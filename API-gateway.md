# Technologie

Serwis napisany jest w języku JavaScript.
Używa środowiska uruchomieniowego [Node.js](https://nodejs.org/en/) i frameworku [Koa](https://koajs.com/).

# Funkcjonalność

## Komunikacja z frontendem

Serwis ma za zadanie wystawiać endpointy dla frontendu -
frontend komunikuje się z resztą systemu wyłącznie za jego pośrednictwem.

## Komunikacja z auth-service

Przekazuje zapytania związane z rejestracją/logowaniem/usuwaniem użytkowników
- w tym przekazuje identyfikator sesji w cookie.

## Komunikacja z beer-service

Przekazuje zapytania dostępne zarówno dla niezalogowanych jak i dla zalogowanych użytkowników.

W przypadku zalogowanych użytkowników, weryfikuje ważność/poprawność sesji w cookie przez
odpytanie auth-service. Po weryfikacji sesji, api-gateway dodaje (tylko przy metodach POST i DELETE) do request body parametr `user_id` z którego
beer-service później kożysta przy zapytaniach do bazy danych.

# Przykład

Przykład zalogowania użytkownika i dodania nowego ogłoszenia piwa (przy założeniu że api-gateway stoi na `localhost:3000`):
```
curl -X POST -c cookies 'http://localhost:3000/api/sessions' -d'username=user&password=user'
curl -X GET -b cookies -c cookies 'http://localhost:3000/api/users/current'
curl -X POST -b cookies -c cookies 'http://localhost:3000/api/beer/add' -d 'name=name1&style=style1&abv=1&blg=2&ibu=3&date=4&left=5&price=6&desc=desc1&regionId=1'
```



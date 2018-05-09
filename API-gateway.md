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

Przykład zalogowania użytkownika, dodania 2 ogłoszeń piw (przy założeniu że api-gateway stoi na `localhost:3000`)
oraz pobrania po id użytkownika jego piw (id bieżącego użytkownika zwraca endpoint `/api/users/current`) :
```
#!/bin/env bash

printf '\n------LOGIN------------------\n'
curl -X POST -c cookies 'http://localhost:3000/api/sessions' -d'username=user@gmail.com&password=user'
printf '\n----Get current user data:\n'
curl -X GET -b cookies -c cookies 'http://localhost:3000/api/users/current'
printf '\n\n\n'


printf '\n------GET REGIONS------------------\n'
curl -b cookies -c cookies -X GET 'http://localhost:3000/api/region/get'
printf '\n'


printf '\n------ADD AND GET BEER------------------\n'
printf '\n-----Add beer\n'
curl -X POST -b cookies -c cookies 'http://localhost:3000/api/beer/add' -d 'name=name1&style=style1&abv=1&blg=2&ibu=3&date=4&left=5&price=6&desc=desc1&regionId=1'
printf '\n-----Add beer\n'
curl -X POST -b cookies -c cookies 'http://localhost:3000/api/beer/add' -d 'name=name1&style=style1&abv=1&blg=2&ibu=3&date=4&left=5&price=6&desc=desc1&regionId=1'
printf '\n-----Get list of beers for user\n'
curl -b cookies -c cookies -X GET 'http://localhost:3000/api/beer/get_by_user/1'
printf '\n'



```



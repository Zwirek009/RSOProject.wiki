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

Przykład zalogowania użytkownika, pobrania listy dostępnych regionów, dodania ogłoszenia piwa (przy założeniu że api-gateway stoi na `localhost:3000`)
oraz pobrania po id użytkownika jego piw (id bieżącego użytkownika zwraca endpoint `/api/users/current`) :
```
# host=http://rsohost1.westeurope.cloudapp.azure.com:3000
# host="http://23.97.169.189:3000"
host=http://localhost:3000
header="X-Requested-With: XMLHttpRequest"
cookies="-b cookies -c cookies"

printf '\n------LOGIN------------------\n'
curl -H "$header" -X POST -c cookies "$host/api/sessions" -d'username=user@gmail.com&password=user' 
printf '\n----Get current user data:\n' 
curl -H "$header" -X GET $cookies "$host/api/users/current'"
printf '\n\n\n' 

printf '\n------GET REGIONS------------------\n' 
curl -H "$header" $cookies -X GET "$host/api/region/get"
printf '\n' 

printf '\n------ADD BEER------------------\n' 
printf '\n-----Add beer\n' 
curl -H "$header" -X POST $cookies "$host/api/beer/add" -d 'name=name2&style=style1&abv=1&blg=2&ibu=3&date=2018-06-06&left=5&price=6&desc=desc1&regionId=1' 

printf '\n------GET BEER------------------\n' 
curl -H "$header" $cookies -X GET "$host/api/beer/get_by_user/1"
printf '\n' 
curl -H "$header" $cookies -X GET "$host/api/beer/find"
printf '\n' 
curl -H "$header" $cookies -X GET "$host/api/beer/find" -d 'name=name2'
printf '\n'



```



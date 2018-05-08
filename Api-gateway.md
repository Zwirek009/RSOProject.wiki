# Technologie

Serwis napisany jest w języku JavaScript.
Używa środowiska uruchomieniowego Node.js i frameworku Koa.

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
odpytanie auth-service. Po weryfikacji sesji, api-gateway dodaje do request body parametr `user_id` z którego
beer-service później kożysta przy zapytaniach do bazy danych.

# Technologie

Serwis napisany jest w języku Java.
Używa środowiska budującego Gradle i frameworku Spring.
Jest połączony z baza danych H2 oraz baza Redis.

# Funkcjonalność

## Rejestracja użytkowników

Serwis zapisuje do bazy danych nowych użytkowników.

## Autoryzacja użytkowników

Serwis ma za zadanie autoryzować użytkowników,
robi to sprawdzając dane użytkownika z tymi w bazie danych.
Po udanej autoryzacji zapisuje sesje w Redisie i zwraca ciasteczko.

## Uwierzytelnianie użytkowników

Serwer sprawdza czy dane ciasteczko sesyjne jest zapisane w bazie Redis, jeżeli tak,
to zwraca id użytkownika z sesji.
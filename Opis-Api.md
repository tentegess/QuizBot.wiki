## 1. Endpoint: /
Metoda: 
GET

Opis:
Strona główna aplikacji. Jeśli użytkownik jest zalogowany (posiada aktywną sesję), zostaje przekierowany na stronę /guilds.

Parametry:
Brak

Zwracane renderowaną strone HTML (index.html) zawierającą: 
* discord_url: Link do logowania przez Discord.
* count: Liczba serwerów użytkownika.
* is_not_logged: Informacja o braku logowania.
* Kod odpowiedzi: 200 OK

## 2. Endpoint: /login
Metoda:
GET

Opis:
Endpoint umożliwiający zalogowanie użytkownika przy użyciu kodu uzyskanego od Discorda.

Parametry:
* code (string) (wymagany): Kod autoryzacyjny przekazany przez Discord.

Zwracane dane:
* Przekierowanie na stronę /guilds po pomyślnym zalogowaniu.

Kod odpowiedzi:
* 200 OK: Pomyślne zalogowanie i ustawienie sesji.
* 401 Unauthorized: Brak uprawnień lub nieprawidłowy kod.



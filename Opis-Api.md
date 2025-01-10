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

Kod odpowiedzi: 
* 200 OK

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

## 3. Endpoint: /logout
Metoda:
GET

Opis:
Endpoint umożliwiający wylogowanie użytkownika i usunięcie aktywnej sesji.

Parametry:
* session_id (cookie) (wymagany): Identyfikator aktywnej sesji użytkownika.

Zwracane dane:
* Przekierowanie na stronę główną.

Kod odpowiedzi:
* 200 OK: Pomyślne wylogowanie.
* 401 Unauthorized: Brak aktywnej sesji.

## 4. Endpoint: /error
Metoda:
GET

Opis:
Wyświetla stronę błędu z odpowiednim kodem statusu i szczegółami błędu.

Parametry:
* status_code (query string) (opcjonalny): Kod statusu błędu (np. 404, 500).
* detail (query string) (opcjonalny): Szczegóły dotyczące błędu.

Zwracana renderowana strona HTML (error.html) zawierająca:
* status_code: Kod statusu błędu.
* detail: Opis błędu.

Kod odpowiedzi:
* 200 OK

## 5. Endpoint: /guilds
Metoda:
GET

Opis:
Endpoint wyświetla listę serwerów Discord, do których użytkownik ma dostęp. Serwery, do których bot ma dostęp, są wyświetlane z linkiem do konfiguracji. Serwery, do których bot nie ma dostępu, mają link do zaproszenia.

Parametry:
Brak

Zwracana renderowana strona HTML (guilds.html), zawierająca:
* user: Nazwa użytkownika.
* guilds: Lista serwerów z uprawnieniami administratora lub właściciela.

Kod odpowiedzi:
* 200 OK: Pomyślne załadowanie serwerów.

## 6. Endpoint: /server/{guild_id}
Metoda:
GET

Opis:
Endpoint wyświetla ustawienia serwera Discord dla podanego guild_id. Jeśli użytkownik nie ma uprawnień do serwera, zwraca błąd 401. W przeciwnym razie wyświetla nazwę serwera i jego aktualne ustawienia.

Parametry:
* guild_id (path parameter): ID serwera.

Zwracana renderowana strona HTML (server.html), zawierająca:
* server_name: Nazwa serwera.
* settings: Ustawienia serwera.

Kod odpowiedzi:
* 200 OK: Pomyślnie załadowane ustawienia serwera.
* 401 Unauthorized: Brak uprawnień do serwera.
* 404 Not Found: Serwer nie istnieje.

## 7. Endpoint: /server/{guild_id} (POST)
Metoda:
POST

Opis:
Endpoint umożliwia aktualizację ustawień serwera Discord o podanym guild_id. Użytkownik musi mieć uprawnienia administratora lub być właścicielem serwera. Zaktualizowane ustawienia są zapisane w bazie danych.

Parametry:
* guild_id (path parameter): ID serwera.
* join_window_display_time (form data): Czas wyświetlania okna dołączenia (w sekundach).
* answer_display_time (form data): Czas wyświetlania odpowiedzi (w sekundach).
* results_display_time (form data): Czas wyświetlania wyników (w sekundach).
* show_results_per_question (form data): Flaga określająca, czy wyniki mają być wyświetlane po każdej odpowiedzi.

Zwracane dane:
* message: Komunikat potwierdzający zapisanie ustawień.

Kod odpowiedzi:
* 200 OK: Pomyślnie zapisano ustawienia serwera.
* 401 Unauthorized: Brak uprawnień do serwera.
* 400 Bad Request: Nieprawidłowe dane wejściowe.
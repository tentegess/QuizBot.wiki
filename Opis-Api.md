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
Endpoint wyświetla listę serwerów Discord, do których użytkownik ma dostęp. Serwery, do których bot ma dostęp, są wyświetlane z linkiem do konfiguracji. Serwery, do których bot nie ma dostępu, mają link do zaproszenia. Wymaga zalogowanego użytkownika.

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

## 8. Endpoint: /new-quiz
Metoda:
GET

Opis:
Endpoint wyświetla formularz do tworzenia nowego quizu. Użytkownik, który nie jest zalogowany, zostaje przekierowany na stronę logowania.

Parametry:
Brak

Zwracane dane:
* Strona HTML (make_quiz.html).

Kod odpowiedzi:
* 200 OK: Strona do tworzenia quizu.

## 9. Endpoint: /quiz/add
Metoda:
POST

Opis:
Endpoint umożliwia zapisanie nowego quizu lub zaktualizowanie istniejącego. Wymaga zalogowanego użytkownika. Jeśli przekazany jest quiz_id, edytowane są dane istniejącego quizu.

Parametry:
* title (string): Tytuł quizu (wymagany).
* questions (string): Lista pytań w formacie JSON (wymagana).
* files (List[UploadFile]): Pliki dołączane do pytań (opcjonalne).
* quiz_id (string): ID istniejącego quizu do edycji (opcjonalne).
* is_private (bool): Określa, czy quiz jest prywatny (domyślnie False).

Zwracane dane:
Brak.

Kod odpowiedzi:
* 200 OK: Pomyślnie zapisano quiz.
* 400 Bad Request: Niepoprawne dane wejściowe.
* 401 Unauthorized: Brak uprawnień.

## 10. Endpoint: /quiz
Metoda:
GET

Opis:
Endpoint umożliwia wyświetlenie listy quizów. Może być wyświetlana lista wszystkich quizów, prywatnych lub tylko tych należących do zalogowanego użytkownika.

Parametry:
Brak

Zwracana renderowana strona HTML (show_quizzes.html), zawierająca:
* is_only_my_quiz (bool): Czy wyświetlać tylko moje quizy
* is_user_logged (bool): Czy użytkownik jest zalogowany

Kod odpowiedzi:
* 200 OK: Pomyślnie załadowano quizy.

## 11. Endpoint: /quiz/my
Metoda:
GET

Opis:
Endpoint wyświetla tylko quizy należące do zalogowanego użytkownika.

Parametry:
Brak

Zwracana renderowana strona HTML (show_quizzes.html), zawierająca:
* is_only_my_quiz (bool): Czy wyświetlać tylko moje quizy
* is_user_logged (bool): Czy użytkownik jest zalogowany

Kod odpowiedzi:
* 200 OK: Pomyślnie załadowano quizy użytkownika.

## 12. Endpoint: /quiz/all
Metoda:
GET

Opis:
Endpoint wyświetla listę wszystkich publicznych quizów. Użytkownicy niezalogowani zobaczą tylko publiczne quizy.

Parametry:
Brak

Zwracana renderowana strona HTML (show_quizzes.html), zawierająca:
* is_only_my_quiz (bool): Czy wyświetlać tylko moje quizy
* is_user_logged (bool): Czy użytkownik jest zalogowany

Kod odpowiedzi:
* 200 OK: Pomyślnie załadowano quizy.

## 13. Endpoint: /quiz/data
Metoda:
GET

Opis:
Endpoint pozwala na uzyskanie danych o quizach z filtrami, sortowaniem i paginacją.

Parametry:
* page (int): Numer strony (domyślnie 1).
* sort (string): Kryterium sortowania (np. title_asc).
* search (string): Wyszukiwanie po tytule quizu.
* is_only_my_quiz (bool): Pokazuje tylko quizy użytkownika.
* is_user_logged (bool): Określa, czy użytkownik jest zalogowany.

Zwracane dane w formacie JSON:
* quizzes: Potrzebne parametry quizów
* page: Numer strony
* total_pages: Liczba stron quizów

Kod odpowiedzi:
* 200 OK: Pomyślnie załadowane dane.

## 14. Endpoint: /quiz/delete/{quiz_id}
Metoda:
DELETE

Opis:
Endpoint umożliwia usunięcie quizu. Tylko właściciel quizu może go usunąć.

Parametry:
* quiz_id (string): ID quizu do usunięcia.

Zwracane dane:
Brak.

Kod odpowiedzi:
* 204 No Content: Quiz został usunięty.
* 401 Unauthorized: Brak uprawnień.
* 404 Not Found: Quiz nie istnieje.

## 15. Endpoint: /quiz/edit/{quiz_id}
Metoda:
GET

Opis:
Endpoint wyświetla formularz do edycji quizu.

Parametry:
* quiz_id (string): ID quizu do edycji.

Zwracane dane:
* Strona HTML (edit_quiz.html) z danymi do edycji.

Kod odpowiedzi:
* 200 OK: Pomyślnie załadowano formularz edycji.
* 401 Unauthorized: Brak uprawnień.
* 404 Not Found: Quiz nie istnieje.

## 16. Endpoint: /quiz/image/{img_id}
Metoda:
GET

Opis:
Endpoint umożliwia pobranie obrazu przypisanego do pytania w quizie.

Parametry:
* img_id (string): ID obrazu.

Zwracane dane:
* Streaming odpowiedź z obrazem.

Kod odpowiedzi:
* 200 OK: Pomyślnie załadowano obraz.
* 404 Not Found: Zdjęcie nie istnieje.

## 17. Endpoint: /quiz/view/{quiz_id}
Metoda:
GET

Opis:
Endpoint umożliwia wyświetlenie quizu. Może być wymagane zalogowanie, jeśli quiz jest prywatny.

Parametry:
* quiz_id (string): ID quizu do wyświetlenia.

Zwracana renderowana strona HTML (view_quiz.html):
* quiz: Potrzebne parametry quizu
* author (string): Nazwa autora quizu
* game_count (int): Ilość rozegranych gier danego quizu
* is_not_logged (opcjonalne) (bool): Czy użytkownik jest zalogowany

Kod odpowiedzi:
* 200 OK: Pomyślnie załadowano quiz.
* 401 Unauthorized: Brak uprawnień.
* 404 Not Found: Quiz nie istnieje.
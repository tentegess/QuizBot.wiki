Bot umożliwia przeprowadzanie gier w quizy na serwerach do których został dodany.

### 1. Zaproszenie bota na serwer

Bota można zaprosić na serwer z poziomu aplikacji internetowej, szczegółowe informacje znajdują się w sekcji [Strona serwerów](https://github.com/tentegess/QuizBot/wiki/Instrukcja-u%C5%BCytkowania-strony-internetowej#3-strona-serwer%C3%B3w).

Przy dodawaniu bota należy się upewnić że zostaną przydzielone następujące uprawnienia:

`Wysyłanie wiadomości`

`Wysyłanie wiadomości w wątkach`

`Załączanie plików`

`Używanie poleceń aplikacji`

![Zrzut ekranu 2025-01-11 170352](https://github.com/user-attachments/assets/433944c2-c1d0-474d-97b8-1ccdd43e35ab)

Po dodaniu bota w bazie MongoDB zostanie utworzony rekord z domyślnymi ustawieniami dla serwera.

### 2. Ograniczanie kanałów bota

Bot po dodaniu może być używany na wszystkich kanałach tekstowych, do których dostęp nie jest ograniczony. Aby zezwolić na korzystanie z bota jedynie na wybranych kanałach, należy z poziomu ustawień serwera wybrać zakładkę integracje i w sekcji boty i aplikacje przejść do ustawień bota, w których można ustawić kanały na których komendy będą dostępne. Należy mieć na uwadze, że użytkownicy z uprawnieniami administratora w dalszym ciągu będą mieli bota na wszystkich kanałach.

![image](https://github.com/user-attachments/assets/a282edd3-ed51-4250-88a1-7fededc6b9fe)

### 3. Dostępne komendy

- `/startquiz` - Rozpoczęcie sesji rozgrywki.
    - Parametry komendy
        - `access_code`- Kod, który identyfikuje wybrany quiz w bazie danych.
    - Opcjonalne parametry
        - `allowed_users`- Lista użytkowników, którzy mogą dołączyć do quizu, jeśli nie zostanie podana, każdy może dołączyć
        - `join_window`- Czas na dołączenie do quizu w sekundach (zakres 5-30), jeśli nie zostanie podany, zostanie pobrany z ustawień serwera.
        - `answer_time`- Czas wyświetlenia odpowiedzi po pytaniu w sekundach (zakres 5-30), jeśli nie zostanie podany, zostanie pobrany z ustawień serwera.
        - `results_time`- Czas wyświetlenia tablicy wyników po pytaniu w sekundach (zakres 5-30), jeśli nie zostanie podany, zostanie pobrany z ustawień serwera.
        - `show_results`- Wysyłanie prywatnych wiadomości do użytkownika po udzieleniu odpowiedzi (True/False), jeśli nie zostanie podany, zostanie pobrany z ustawień serwera.

- `/skipquestion` - Pominięcie aktualnego pytania, użytkownicy, którzy odpowiedzieli zachowują punkty. Komenda dostępna tylko dla administratorów i użytkownika, który rozpoczął rozgrywkę.

- `/endquiz` - Zakończenie aktualnie trwającej rozgrywki. Komenda dostępna tylko dla administratorów i użytkownika, który rozpoczął rozgrywkę.

- `/kickplayer` - Wyrzucenie użytkownika z aktualnie trwającej sesji gry. Komenda dostępna tylko dla administratorów i użytkownika, który rozpoczął rozgrywkę.
    - Parametry komendy
        - `member`- Użytkownik usunięty z rozgrywki.

- `/leaderboard` - ranking użytkowników na podstawie sumy wyników z rozgrywek na serwerze.
    - Opcjonalne parametry
        - `time_range`- Zakres czasu, z którego pobierana jest suma wyników (dzień/miesiąc/tydzień), jeśli nie zostanie podany, uwzględnione zostaną wyniki ze wszystkich sesji rozegranych na serwerze.
        - `limit`- Liczba graczy wyświetlonych w rankingu, domyślnie 10.

- `/searchquiz` - Wyszukiwarka quizów
    - Parametry komendy
        - `keyword`- Fraza, na podstawie której zostanie wyszukany quiz.
    - Opcjonalne parametry
        - `page_size`- Liczba quizów na stronę, domyślnie 5.
        - `sort`- Sortowanie wyników, domyślnie sortowanie po dacie utworzenia od najnowszych.

- `/check_settings` - Sprawdzenie aktualnych ustawień serwera.

- `/set_join_time` - Ustawienie czasu na dołączenie do quizu dla serwera (zakres 5-30 sekund). Komenda dostępna tylko dla administratorów.

- `/set_answer_time` - Ustawienie czasu wyświetlania odpowiedzi po pytaniu dla serwera (zakres 5-30 sekund). Komenda dostępna tylko dla administratorów.

- `/set_leaderboard_time` - Ustawienie czasu wyświetlania wyników dla serwera (zakres 5-30 sekund). Komenda dostępna tylko dla administratorów.

- `/set_response_display` - Ustawienie wysyłania prywatnych wiadomości do użytkownika po udzieleniu odpowiedzi (True/False). Komenda dostępna tylko dla administratorów.

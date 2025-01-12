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

### 4. Sesja rozgrywki
Sesję gry można zacząć komendą `/startquiz` z kodem wybranego quizu. Po wykonaniu komendy na czacie zostanie wyświetlone okno, w którym użytkownicy mogą dołączyć do gry.

![Zrzut ekranu 2025-01-11 184451](https://github.com/user-attachments/assets/d2c57531-a6d3-421f-8d33-f3c9ed5e6579)

Po zakończeniu odliczania rozpocznie się rozgrywka, przy udzielaniu odpowiedzi liczy się pierwsza odpowiedź udzielona przez gracza, pytanie zakończy się przed czasem jeśli wszyscy gracze udzielą odpowiedzi.

![Zrzut ekranu 2025-01-11 184502](https://github.com/user-attachments/assets/d10327f4-1752-43f5-a17a-df640a2c41f3)

Jeśli reakcje na odpowiedzi użytkowników są włączone, po udzieleniu odpowiedzi gracz dostanie wiadomość prywatną informującą o poprawności odpowiedzi i aktualnym wyniku.

![Zrzut ekranu 2025-01-11 184511](https://github.com/user-attachments/assets/da6a7513-d8f9-46a4-b1fc-1bf87d6d0e02)

Za każde pytanie gracz bazowo może dostać do 1000 do 500 punktów. Najwięcej punktów dostaje pierwszy gracz, każda kolejna odpowiedź dostaje 100 pkt mniej, minimalna ilość punktów za poprawną odpowiedź to 500. Dodatkowo za każdą poprawną odpowiedź z rzędu graczowi dodawany jest mnożnik punktów o wartości 0.1, który się zeruje po udzieleniu niepopranej odpowiedzi.

Po zakończeniu pytania wyświetlana jest poprawna odpowiedź i aktualne wyniki, następnie jest wyświetlane kolejne pytanie.

![Zrzut ekranu 2025-01-11 184529](https://github.com/user-attachments/assets/0a439f3c-bab3-4fbc-b88f-ead60226b6f4)

![Zrzut ekranu 2025-01-11 184514](https://github.com/user-attachments/assets/ea29bdbc-5f42-471d-8497-8a3783fc4b37)

Bot pozwala na jednoczesne przeprowadzanie jednej rozgrywki na kanał, przy próbie rozpoczęcia drugiej sesji użytkownik dostanie odpowiedni komunikat.

![image](https://github.com/user-attachments/assets/d97abf40-9365-413d-ad88-6fb3c1526dbb)

Rozgrywka jest widoczna dla wszystkich użytkowników mających dostęp do kanału, jednak odpowiedzi mogą udzielać wyłącznie użytkownicy, którzy dołączyli do gry.

![image](https://github.com/user-attachments/assets/baf510bc-c0d6-4b48-96e4-50d868ef9f80)

Podczas rozpoczynania rozgrywki użytkownik może podać listę osób, które mogą dołączyć do gry.

![image](https://github.com/user-attachments/assets/a6c06cee-e09e-4c73-9c29-cb8144dc5c89)

Użytkownik, który rozpoczął rozgrywkę, oraz administratorzy mogą wyrzucić wybranego gracza z gry, a także pominąć pytanie i przedwcześnie zakończyć grę.

![image](https://github.com/user-attachments/assets/5aba0924-68da-4ece-b0eb-43d45b2d3692)

### 5. Wyszukiwarka quizów

Quizy można wyszukiwać za pomocą komendy `/searchquiz`, po wykonaniu komendy zostanie wyświetlone okno z quizami pasującymi do wyszukiwania, jako dodatkowe parametry można podać liczbę quizów na stronę (domyślnie 5) i sposób sortowania. Okno wyszukiwarki zawiera najważniejsze informacje o quzie, takie jak nazwa, kod dostępu, liczba pytań i autora.

![image](https://github.com/user-attachments/assets/b51b3e47-ce81-40bf-8c9c-9202df6087cf)

### 6. Tablica wyników

Tablicę wyników można wyświetlić za pomocą komendy `/leaderboard`. Tablica zawiera ranking graczy na podstawie sumy ich punktów z gier rozegranych na serwerze. Jako dodatkowe parametry można podać liczbę wyświetlonych graczy, oraz wybrać uwzględniany zakres czasu (dzień/tydzień/miesiąc).

![image](https://github.com/user-attachments/assets/2ffd7874-a999-4f33-9f6f-85efa622661f)

### 7. Konfiguracja ustawień

Aktualne ustawienia dla serwera można sprawdzić używając komendy `/check_settings`.

![image](https://github.com/user-attachments/assets/32aab873-98df-47d5-8cb8-bb351c0df177)

Każde z ustawień można zmienić za pomocą odpowiadającej ustawieniu komendy:
* `/set_join_time` - zmiana domyślnego czasu na dołączenie do quizu.
* `/set_answer_time` - zmiana domyślnego czasu wyświetlana odpowiedzi po pytaniu.
* `/set_leaderboard_time` - zmiana domyślnego czasu wyświetlania wyników po pytaniu.
* `/set_response_display` - wyświetlanie reakcji na odpowiedź użytkownika.

Każda z komend zmieniających ustawienia jest dostępna wyłącznie dla administratorów serwera.

![image](https://github.com/user-attachments/assets/7fc3c386-96e9-4dfc-8735-e47eddce3c3f)








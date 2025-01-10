Strona internetowa Quizbot umożliwia zapraszanie bota na serwery, personalizacje ustawień konkretnie pod dany serwer, tworzenie, przeglądanie oraz edycje quizów wraz z pytaniami. Dostęp do większości funkcji zależy od procesu logowania.

### 1. Strona główna
Strona główna jest dostępna tylko dla niezalogowanych użytkowników. Z pozycji strony głównej, za pomocą paska nawigacyjnego, istnieje możliwość przejścia do przeglądu quizów. Na samym środku strony głównej znajduje się przycisk przekierowujący do autoryzacji konta discordowego; jest to jedyna dostępna metoda logowania. Zalogowany użytkownik jest przekierowywany na stronę podglądu serwerów.

![strona_glowna](https://github.com/user-attachments/assets/b6cb2f39-d064-4068-878e-1686d337ab30)

### 2. Pasek nawigacyjny zalogowanego użytkownika
Pasek nawigacji zalogowanego użytkownika zawiera pięć hiperłączy. Pierwszym hiperłączem jest ikona Discorda; po jej naciśnięciu otwiera się strona serwerów. _Dodaj Quiz_ przekierowuje do formularza dodawania nowego quizu, natomiast kolejne dwa, _Moje Quizy_ i _Przeglądaj Quizy_, przekierowują do przeglądu quizów. W zależności od wybranego przycisku, wyświetlą się wszystkie quizy lub tylko quizy aktualnie zalogowanego użytkownika. Ostatnim hiperłączem jest ikona służąca do wylogowania.

![pasek_nawigacji](https://github.com/user-attachments/assets/d8d0a167-8e07-4f63-a292-a8afb66a7960)

### 3. Strona serwerów
Na stronie wyświetlane są profilowe wszystkich serwerów, na których aktualnie zalogowany użytkownik ma uprawnienia administratora lub właściciela. W przypadku braku profilowego, na stronie wyświetli się domyślne logo Discorda. Po najechaniu kursorem na profilowe serwera, ukazuje się jego nazwa. Kliknięcie na serwer, na którym nie ma jeszcze dodanego bota, przekieruje na stronę Discorda, umożliwiającą jego dodanie. W sytuacji, gdy bot już wcześniej został zaproszony, kliknięcie przekieruje do ustawień bota na konkretnym serwerze.

![serwery](https://github.com/user-attachments/assets/ba185ade-8711-4794-a3b5-f4f743ac42c5)

### 4. Strona ustawień na konkretnym serwerze
W tym miejscu znajdują się ustawienia bota pod konkretny serwer. Ustawić można 
* Czas wyświetlania okienka dołączania (w przedziale 5s-30s)
* Czas wyświetlania odpowiedzi na pytanie (w przedziale 5s-30s)
* Czas wyświetlania wyników po każdym pytaniu (w przedziale 5s-30s)
* Czy wyświetlać wyniki po każdym pytaniu

![ustawienia_serwera](https://github.com/user-attachments/assets/775fd991-8ce5-4107-b3cc-ef2f33494166)

### 5. Tworzenie/Edycja quizu
Na stronie znajduje sie formularz tworzenia quizu umozliwiający na dodanie:
* Nazwy quizu (maksymalnie 200 znaków)
* Treści pytania (maksymalnie 256 znaków)
* Zdjęcia do pytania (zdjęcia są opcjonalne)
* Treści odpowiedzi (maksymalnie 60 znaków)
* Prawidłowej odpowiedzi
* Czasu na odpowiedź (z przedziału 5s-30s)
* Czy quiz jest prywatny (prywatne quizy wyświetlają się tylko autorowi)

Zdjęcie dodaje sie po naciśnięciu ikony obrazu znajdującego się po lewej stronie od treści pytania. Jeżeli zdjęcie zostało dodane pojawi się obok przycisk z ikoną lupy po jego najechaniu w tooltipie wyświetli się wybrane zdjęcie. Wybór można anulować poprzez naciśnięcie ikony lupy. Od razu po utworzeniu quizu użytkownik zostaje przekierowany na jego listę utworzonych quizów. 

![tworzenie_quizu](https://github.com/user-attachments/assets/b95abada-f2bd-4706-9f10-493f921146d7)

### 6. Przeglądanie quizów
W zależności od wybrania z pozycji paska nawigacyjnego _Moje quizy_ lub _Przeglądaj quizy_ wyświetlone zostaną wszystkie quizy, do których użytkownik ma dostęp lub wszystkie quizy, które zostały utworzone przez zalogowanego użytkownika. Na stronie jednocześnie może zostać wyświetlone maksymalnie dziewięć quizów, a każdy z nich zawiera informacje o tytule, autorze i ilości pytań. Na każdym z quizów znajduje sie przycisk do szczegółowego podglądu (ikona oka) oraz dodatkowo na każdym quizie utworzonym przez zalogowanego użytkownika występują kolejne dwa przyciski funkcyjne umozliwiające na:
* Edycje quizu
* Usunięcie quizu (musi zostać następnie potwierdzone)

Na samym dole wyświetlony jest numer strony z quizami z możliwością przewijania o jeden lub do maksymalnej strony. Nad quizami znajduje się pole tekstowe umożliwiające na wyszukiwanie po nazwie oraz pole wyboru sortowania. Istniejące metody sortowania:
* Sortowanie po dacie modyfikacji (malejąco)
* Sortowanie po dacie modyfikacji (rosnąco)
* Sortowanie po dacie utworzenia (malejąco)
* Sortowanie po dacie utworzenia (rosnąco)
* Sortuj po nazwie (A-Z)
* Sortuj po nazwie (Z-A)
* Sortuj po liczbie pytań (rosnąco)
* Sortuj po liczbie pytań (malejąco)
* Sortuj po autorze (A-Z)
* Sortuj po autorze (Z-A)

![przegladanie_quizow](https://github.com/user-attachments/assets/f1f71064-83fc-4b4e-928b-346c289618bc)

### 7. Podgląd quizu
W podglądzie konkretnego quizu widoczne są szczegółowe informacje takie jak:
* Autor
* Dostępność quizu (Publiczny/Prywatny)
* Kod dostępu do quizu (należy go wpisać w celu zaczęcia gry)
* Ilość rozegranych gier
* Data utworzenia
* Data ostatniej modyfikacji
* Tytuł quizu
* Treści wszystkich pytań wraz z odpowiedziami i zdjęciami

![podglad_quizu](https://github.com/user-attachments/assets/d8d68671-470b-44c2-b820-88ed973f850d)

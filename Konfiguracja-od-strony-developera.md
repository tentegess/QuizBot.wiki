Poniżej przedstawiono kroki niezbędne do uruchomienia bota

## Tworzenie i konfiguracja bota w Discord Developer Portal.
### 1. Rejestracja aplikacji
1.1. Przejdź do [Discord Developer Portal](https://discord.com/developers/applications) i utwórz nową aplikację za pomocą przycisku **"New Application"** 

1.2. Nadaj aplikacji nazwę (np. "Quizbot") i kliknij przycisk **"Create"**.
### 2. Ustawienia bota
2.1 Przejdź do sekcji **Bot** i kliknij przycisk **"Reset Token"** w celu wygenerowania tokenu bota.

2.2 Zapisz token. **Uwaga**, po wyjściu ze strony token nie będzie możliwy do podglądu.
### 3. Konfiguracja OAuth2.
3.1 Przejdź do sekcji **OAuth2**.

3.2 W sekcji **"Client information"** skopiuj `Client ID` oraz kliknij przycisk `Reset Secret` w celu wygenerowania `Client Secret` i skopiuj tą wartość.

3.3 W sekcji **Redirects** dodaj adres URL do endpointa login aplikacji webowej np. `http://127.0.0.1:5000/login` i zapisz zmiany.

3.4 W sekcji **"OAuth2 URL Generator"** zaznacz uprawnienia `identify`, `email` i `guilds`.

3.5 Poniżej uprawnień wybierz wcześniej dodany adres URL i skopiuj adres wygenerowany w sekcji **"Generated URL"**.

### 4. Konfiguracja Zaproszenia bota
4.1 Przejdź do sekcji **"Installation"**

4.2 W sekcji **"Installation Contexts"** zaznacz pole `Guild Install`.

4.3 W sekcji **"Guild Install"** -> **"Scopes"** wybierz pola `applications.commands` i `bot`.

4.4 W sekcji **"Permissions"** wybierz `Attach Files`, `Send Messages`, `Send Messages in Threads` i `Use Slash Commands`




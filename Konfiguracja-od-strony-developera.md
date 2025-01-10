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

4.5 Skopiuj link do zaproszenia bota w sekcji **"Install Link"**

### 5. Plik .env
Należy utworzyć plik ze zmiennymi środowiskowymi `.env`, który zawiera następujące zmienne:


```
DC_TOKEN= #Token Bota
DISCORD_CLIENT_ID= #Client ID
DISCORD_CLIENT_SECRET= #Client Secret
DISCORD_LOGIN_URL= #URL do autoryzacji wygenerowany w punkcie 3.5
DISCORD_INVITE= #URL do zaproszenia bota skopiowany w punkcie 4.5
REDIRECT_URL= #URL do autoryzacji podany w punkcie 3.3
```

## Konfiguracja bazy MongoDB
### 1. Utworzenie bazy danych.
1.1 Przejdź do [MongoDB](https://account.mongodb.com/account/login), po zalogowaniu się utwórz bazę danych

1.2 Z strony z poprzedniego punktu skopiuj łańcuch połączenia, a następnie w pliku .env dodaj zmienną **DB_CONNECTION_STRING** wykorzystywaną przez pymongo do połączenia z bazą w chmurze.
```
DB_CONNECTION_STRING= #Twój łańcuch połączenia
```

## Konfiguracja Bazy Redis

## Przygotowanie środowiska
Bota można uruchomić bezpośrednio w systemie lub za pomocą dockera.
### 1. Przygotowanie bota bezpośrednio na urządzeniu.
1.1 Bot wymaga do działania pythona w wersji >= 3.10, zalecane jest korzystanie z wersji 3.12, upewnij się że masz zainstalowaną obsługiwaną wersję.

1.2 Opcjonalnie można utworzyć środowisko wirtualne dla projektu.

'python -m venv ścieżka\do\środowiska'
'ścieżka\do\środowiska\Scripts\activate'

1.3 sklonuj repozytorium projektu za pomocą komendy

`git clone https://github.com/tentegess/QuizBot.git`

1.4 Do pliku .env dodaj zmienną **SECRET_KEY** wykorzystywany przez fast api.

```
SECRET_KEY= #Twój klucz
```

1.5 Zainstaluj wymagane biblioteki z pliku `r.txt`

`pip install -r r.txt`

1.6 Upewnij się że plik .env znajduje się w folderze projektu.

Będąc w folderze projektu procesy bota można uruchomić za pomocą komend

```
python bot.py
python fastapi_bot.py
```



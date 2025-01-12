Poniżej przedstawiono kroki niezbędne do uruchomienia bota

## Tworzenie i konfiguracja bota w Discord Developer Portal.
### 1. Rejestracja aplikacji
1.1. Przejdź do [Discord Developer Portal](https://discord.com/developers/applications) i utwórz nową aplikację za pomocą przycisku **"New Application"** 

1.2. Nadaj aplikacji nazwę (np. "Quizbot") i kliknij przycisk **"Create"**.
### 2. Ustawienia bota
2.1 Przejdź do sekcji **Bot** i kliknij przycisk **"Reset Token"** w celu wygenerowania tokenu bota.

2.2 W **Privileged Gateway Intents** włącz uprawnienia `Presence Intent`, `Server Members Intent` i `Message Content Intent`.

2.3 Zapisz token. **Uwaga**, po wyjściu ze strony token nie będzie możliwy do podglądu.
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
Baza redis służy do przechowywania danych rozgrywek pozwalających na przywrócenie sesji gry po restarcie serwera, dane wygasają po 5 minutach.
### 1. Utworzenie bazy danych.
1.1 Bazę można utworzyć np. przy użyciu [Redis Cloud](https://redis.io/cloud/)

1.2 Po utworzeniu bazy skopiuj łańcuch połączenia do bazy i dodaj go jako zmienną **REDIS_CONNECTION** do pliku .env.
```
REDIS_CONNECTION= #Twój łańcuch połączenia
```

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

### 2. Przygotowanie bota za pomocą dockera
Korzystanie z dockera pozwala na skalowanie bota poprzez uruchomienie wielu instancji. Każda z uruchomionych instancji odpowiada za część shardów, co pozwala rozłożyć obciążenie.

2.1 sklonuj repozytorium projektu za pomocą komendy

`git clone https://github.com/tentegess/QuizBot.git`

2.2 Do pliku .env dodaj zmienną **SECRET_KEY** wykorzystywany przez fast api.

```
SECRET_KEY= #Twój klucz
```

2.3 Będąc w folderze projektu zbuduj obraz bota za pomocą komendy `docker build -t nazwa-obrazu .`.

2.4 Liczbę instancji bota należy zdefiniować w docker-compose, każdej instancji należy podać liczbę shardów, całkowitą liczbę instancji oraz index instancji. Liczba shardów i instancji jest wspólna, więc można je podać w pliku .env.

Przykładowa konfiguracja dla 2 instancji bota i aplikacji webowej.

```
services:
  web_app: #serwis aplikacji webowej
    image: nazwa-obrazu
    command: python fastapi_bot.py
    env_file:
      - .env
    environment:
      HOST: "0.0.0.0"
    ports:
      - "5000:5000"

  bot_ins_1: #pierwsza instancja bota
    image: nazwa-obrazu
    env_file:
      - .env
    environment:
      INSTANCE_INDEX: 0
      TOTAL_INSTANCES: 2
      TOTAL_SHARDS: 6

  bot_ins_2: #druga instancja bota
    image: nazwa-obrazu
    env_file:
      - .env
    environment:
      INSTANCE_INDEX: 1
      TOTAL_INSTANCES: 2
      TOTAL_SHARDS: 6


networks:
  botnet:
    driver: bridge
```

2.5 Będąc w folderze z plikami docker-compose i .env są w jednym folderze, uruchom kontener z botem komendą `docker-compose up -d`

## Lista zmiennych środowiskowych.
```
DC_TOKEN= #Token Bota
DISCORD_CLIENT_ID= #Client ID
DISCORD_CLIENT_SECRET= #Client Secret
DISCORD_LOGIN_URL= #URL do autoryzacji użytkownika
DISCORD_INVITE= #URL do zaproszenia bota
REDIRECT_URL= #URL do przekierowania po autoryzacji
SECRET_KEY= #Klucz fast-api
DB_CONNECTION_STRING= #Url do połączenia z bazą MongoDB
REDIS_CONNECTION= #Link do połączenia z bazą Redis

#Opcjonalne Zmienne
HOST= #adres na którym działa serwer aplikacji webowej, domyślnie "127.0.0.1"
PORT= #port na którym działa serwer aplikacji webowej, domyślnie "5000"
TOTAL_INSTANCES= #liczba instancji bota, domyślnie 1
TOTAL_SHARDS= #liczba shardów bota, domyślnie 1
INSTANCE_INDEX= #index instancji, domyślnie 0
SCOPE= #zakres danych do autoryzacji, domyślnie 'identify%20email%20guilds'
```

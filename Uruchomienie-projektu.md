# Uruchomienie projektu

Ściągamy oprogramowanie Docker i instalujemy zgodnie z krokami
https://docs.docker.com/docker-for-windows/install/

Ściągamy i uruchamiamy WSL dla Windowsa
https://docs.microsoft.com/pl-pl/windows/wsl/install-win10#step-4---download-the-linux-kernel-update-package

#### Mapowanie WSL do eksploratora plików Windows
- Wejdź do eksploratora plików Windows
- W wyświetlonym oknie kliknij prawym przyciskiem myszy na zakładkę `Sieć`
- Wybierz `Mapowanie dysku sieciowego ...`
- W polu `Folder` kliknij przycisk `Przeglądaj` wpisz lub wybierz `\\wsl$\Ubuntu`

#### Utwórz folder projektu 
Następnie tworzymy ścieżkę dla projektu np. `\\wsl$\Ubuntu\home\KNotes`, a następnie umieszczamy w nim obok siebie dwa repozytoria.
- `/KNotes/docker` -> klonujemy <link do repo>
`git clone XXX docker`

- `/KNotes/app` -> klonujemy <link do repo>
`git clone XXX backend`

#### Konfiguracja Dockera
- Uruchom `Docker Desktop`
- Wybierz `Ustawienia`, a następnie `Resources`
- Następnie w sekcji `Enable integration with additional distros` włącz `Ubuntu`
- Kliknij `Apply & Restart` 

#### Konfiguracja projektu
Następnie ustawiamy zmienne środowiskowe w pliku `/Knotes/docker/.env`

#### Uruchomienie projektu
Po skonfigurowaniu projektu uruchamiany projekt z pozycji `/KNotes` poleceniem
`docker-compose up -d`

#### Instalacja zależności
Wejść za pomocą terminala do `docker exec -it knotes bash`, a następnie wprowadź `npm install`

#### Uruchom projekt za pomocą WebStorem

#### Sprawdzenie
Wejdź na stronę `http://localhost/api` i sprawdź czy otrzymujesz odpowiedź z serwera

# Bazy danych

Zainstalować program XXX ze strony XXX
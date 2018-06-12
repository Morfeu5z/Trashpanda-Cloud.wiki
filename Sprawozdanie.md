>Projekt chmury internetowej, sprawozdanie ogólne
<div align="center">

![Logo](https://raw.githubusercontent.com/Morfeu5z/Trashpanda-Cloud/version/static/pic/trashpanda.PNG)


<div align="justify">

### 1. Wstęp
Celem projektu jest postawienie własnego serwera na sprzęcie Mac Pro 1.1 i utworzenia na nim chmury z danymi wielu użytkowników. Podstawą chmury będzie system operacyjny Fedora 27 w wersji Server na której stoi Docker z przygotowanymi narzędziami.

Rejestracja odbędzie się na zasadzie zalogowania na konto google i sprawdzenia czy użytkownik już istnieje. Jeśli nie to wyskoczy zapytanie czy chce założyć swój TrashBox. Jeśli tak to dostanie do dyspozycji 5GB pamięci. Domyślnie użytkownicy będą logowali się tylko z pomocą konta Google.

Wszystkie pliki domyślnie będą ustawione jako publiczne, jednak użytkownik dostanie możliwość zastrzeżenia wybranych plików jako prywatne. Podczas dodawania nowego pliku, program przeprowadzi porównywania z istniejącymi już plikami poprzez wykorzystanie hash sumy, a gdy wykryje identyczny plik, zamiast dodawania kolejnego, powiąże dodającego użytkownika z istniejącym już plikiem.

Gdy użytkownik zechce usunąć plik, wówczas we wpisie wiążącym zostanie wprowadzona modyfikacja, przez co plik będzie widoczny w „Koszu”. Po opróżnieniu kosza plik zostanie usunięty całkowicie, bądź jeśli korzystają z niego inni użytkownicy, odłączony od konta tego kto usuwał.

System daje możliwość update’u pliku dzięki czemu starsza wersja zostanie zachowana jako old, a nowa będzie aktualną. Pozwoli to na przywracanie poprzednich wersji plików. Serwer będzie również sprawdzał i usuwał pliki stare, nieużywane i niepołączone z żadnym użytkownikiem.

### 2. Funkcjonalności:
> __Administrator:__
>>* Blokowanie użytkowników
>>* Wyświetlanie logów
>>* Zarządzanie zgłoszeniami
>>* Blokada i analiza plików zgłoszonych
>
>__Użytkownik:__
>>* Logowanie przez Google,
>>* Zmiana nazwy użytkownika (nickname),
>>* Zgłaszanie niebezpiecznych plików,
>>* Dodawanie plików,
>>* Przeniesienie do kosza,
>>* Usuwanie plików z kosza,
>>* Wyszukiwanie plików na własnej przestrzeni dyskowej,
>>* Wyszukiwanie plików globalnie,
>>* Pobieranie plików,
>>* Update pliku z przechowywaniem starszej wersji,
>>* Przywrócenie starszych wersji plików.

### 3.	Role i obowiązki:
#### Lider: 	
>Aleksander Sinkowski (Super Boss)

Czuwanie nad projektem i etapami wykonywania zadań. Zebranie poszczególnych sprawozdań i stworzenie końcowego. Ocena końcowa osób biorących udział w projekcie.

#### Front-end:
>Aleksander Sinkowski (boss)

Projektowanie design’u strony w wersji desktopowej oraz mobilnej. Oprogramowanie obsługa narzędzi oraz usług po stronie klienta. Tworzenie grafiki.
>Aleksandra Pawlaczyk

Projektowanie design’u strony w wersji desktopowej oraz mobilnej. Oprogramowanie obsługa narzędzi oraz usług po stronie klienta. Tworzenie grafiki.

#### Back-end:
>Serhii Riznychuk (boss)

Stworzenie architektury chmury, baz danych, obsługi baz danych, stworzenie narzędzi oraz usług chmury. Prowadzenie testów.

>Mikołaj Rychel

Stworzenie architektury chmury, baz danych, obsługi baz danych, stworzenie narzędzi oraz usług chmury. Prowadzenie testów.

#### Full-stack:
>Marcin Ochociński

Będzie dynamicznie zmieniał front i pomagał tym co pomocy potrzebują, a także tester.

#### Administracja serwera:
>Serhii Riznychuk (boss)

Instalacja Fedory Server oraz niezbędnych narzędzi do zarządzania. Konfiguracja zdalnego dostępu. Serwis hardware’u. Wprowadzenie sztuk zaawansowanej magii (przede wszystkim czarnej).
>Mikołaj Rychel

Instalacja Fedory Server oraz niezbędnych narzędzi do zarządzania. Konfiguracja zdalnego dostępu. Serwis hardware’u.
>Aleksander Sinkowski

Instalacja Fedory Server oraz niezbędnych narzędzi do zarządzania. Konfiguracja zdalnego dostępu. Serwis hardware’u.

### 4.	Technologie i sprzęt:
#### Technologie web:
* Front-end:
    * HTML
    * CSS
    * JavaScript
    * Flask

* Back-end:
  * Python
  * Flask
  * MySQL
  * SQLAlchemy

### 5.	Etapy prac:
#### Progres projektu (nie zawsze chronologicznie):
> **1. Podział obowiązków i ustalenie zakresu prac.**
>> Podzieliliśmy się na grupy i ustaliliśmy kto co robi.
>
> **2. Instalacja Fedora Server na Mac Pro 1.1.**
>> Złożyliśmy w całość stary sprzęt po czym uruchomiliśmy system Fedora 27 w wersji Server
>>
>> ![server](https://raw.githubusercontent.com/Morfeu5z/Trashpanda-Cloud/version/static/pic/llapadiy-server.jpg)
>
> **3. Konfiguracja serwera do pracy zdalnej, github i trello.**
>> Zdobyliśmy dynamiczne IP oraz przeprowadziliśmy konfigurację urządzeń tak by serwer był widoczny w sieci.  Założyliśmy nowe Repo na github'ie oraz skonfigurowaliśmy tryb współpracy. Stworzyliśmy na trello nową tablicę, po czym przydzieliliśmy zadania do zrobienia.
>
> **4. Pierwszy szablon.**
>> Zaprojektowaliśmy pierwszą wersję wyglądu chmury oraz stworzyliśmy diagram przypadków użycia.
>
> **5. Uruchomiliśmy Docker'a z własnym przygotowanym obrazem.**
>> Okazało się, że jest możliwość uruchomienia docker'a na systemie Fedora 27 Server. Przygotowaliśmy obraz, który pobiera ubuntu, update'y, instaluje potrzebne elementy i uruchamia wszystko automatycznie. Dzięki temu w razie problemów wystarczy zniszczyć kontener i uruchomić go na nowo.
>
>**6. Przyjazny link.**
>> Nasz mały serwer trafił do szkolnej serwerowni, dzięki czemu uzyskaliśmy przyjazny link oraz szybkie łącze.
>> Link: trashpanda.pwsz.nysa.pl
>>
>> ![server in server room](https://raw.githubusercontent.com/Morfeu5z/Trashpanda-Cloud/version/static/pic/llapadiy-server-in-server-room.jpg)
>> To ten maluszek po prawej na dole.
>
> **6. Przygotowanie drugiej wersji design'u oraz przeniesienie trello na github projects.**
>> Uznaliśmy, że pójdziemy w styl minimalistyczny wzorując się na Google. Przygotowaliśmy więc wersję drugą design'u strony i umieściliśmy na github'ie. Po restarcie kontenera na dockerze pobrała się nowa wersja z github'a. Trello niestety nie dawało możliwości na publiczne przedstawienie zadań więc przenieśliśmy wszystko na github projects co było bardzo dobrą decyzją.
>
> **7. Logowanie przez konto Google i częściowe dopracowanie wyglądu.**
>> Zrealizowaliśmy logowanie za pomocą konta Google. Najpierw zarejestrowaliśmy naszą usługę na Google api console podając link do strony. Bez tego nie działało by logowanie. Usunęliśmy również bugi związane z css'em oraz przy pomocy inkscape stworzyliśmy pierwsze wersje logo. Ta poniżej to aktualna.
>>
>>![drugie logo](https://raw.githubusercontent.com/Morfeu5z/Trashpanda-Cloud/version/static/pic/trashpanda.PNG)
>
>**8. Restrukturyzacja projektu**
>> Po napisaniu wielu linii kodu zapanował chaos. Biedni programiści nie mogli się połapać co jest gdzie. Pliki walały się co całym projekcie, a app.py miał tysiące linii kodu. Na ratunek przybyły nam `blueprint'y` i strategia standardy flaskowego.
>>
>> Cały nasz projekt jest podzielony na odpowiednie katalogi, w których znajdują się odpowiednie skrypty, dane, szablony, grafiki itp. Plik `app.py` jest plikiem startowym, odpowiedzialnym za całą aplikację. Zawiera on w sobie importowanie bibliotek oraz blueprintów zawierających kod w innych plikach. Mówiąc w prost `blueprint` jest to osobny plik, który dołącza się do głównego, posiada zawartość taką jaka by wystąpiła w `app.py` wraz ze wskazaniem, iż jest to `blueprint`. W szablonach widnieją katalogi extend oraz include, zaś w nich są pliki html z szablonami podciągającymi później dzięki ajax'owi.
 >>
>**9. Jeden plik dla wielu użytkowników**
>> Głównym naszym założeniem było pozbycie się powtarzających plików w ramach zaoszczędzenia pamięci. By tego dokonać niskimi nakładami serwera stworzyliśmy algorytm porównujący hashsumę. Pliki jedynie o takiej samej zawartości są w stanie wygenerować identyczną. Sposób niezbyt skomplikowany, a za razem bardzo skuteczny. Pliki są trzymane na serwerze i jest to ważna informacja, ponieważ chmura działa na Dockerze, czyli maszynie wirtualnej. W razie problemów z kontenerem na Dockerze, pliki nie zostaną zniszczone. Więcej szczegółów można znaleźć w sprawku u Mikołaja oraz Serhiego.
>>
>**10. Tworzenie zapytań do bazy danych**
>> Normalnie użylibyśmy modeli jednak stawiając na lekkość systemu, opracowaliśmy metody tworzenia zapytań przez łączenie stringów. Generujemy w ten sposób różnego rodzaju żądania, a dzięki generacji na bieżąco nie zajmujemy niepotrzebnie pamięci operacyjnej. Więcej na ten temat można poczytać w sprawozdaniu Serhiego Riznychuka, autora tej części programu, a za razem głównego bac-end'owca.
>>
>**11. Sesja w JavaScript!**
>> Tak! Dokładnie! Zrobiliśmy to! A tak na prawdę po raz kolejny łączymy się przez ajax'a. Napisaliśmy funkcję, która wysyła nazwę sesji oraz wartość dla niej po czym serwer sobie takową tworzy. Jest również wyciąganie, sprawdzanie, usuwanie sesji. To wszystko po stronie JS'a :sunglasses:. Co nieco więcej pewnie będzie w sprawozdaniu u Aleksandra Sinkowskiego.
>>
>**12. Front-end ver. 2.1**
>> Po zabawie z ajax'em otworzyliśmy oczy na nowy świat. Teraz tak na prawdę strona ma dwa szablony główne czyli dwa adresy URL, po których się porusza. Zawartość już wygenerowanych stron zmienia się przy pomocy ajax'a. Działa to na zasadzie odwołania się do ścieżki routing'owej z przekazaniem lub bez przekazania parametrów typu post, a następnie flask renderuje podstronę. Ta jest zwracana w formie tekstu do funkcji z ajax'em, a następnie wklejana do przygotowanego w szablonie głównym miejsca. Przeładowanie jest obudowane animacją, a sama podmiana zawartości kasuje poprzednią dzięki czemu po raz kolejny oszczędzamy na pamięci (tym razem po stronie klienta).
>>
>**13. Tłumaczenie strony**
>
> :x: Gotowe ale niewdrożone
>> Chcieliśmy uczynić naszą stronę wielojęzyczną, a konkretnie dodać możliwość zmiany na język angielski. Tłumaczenie zostało skończone, niestety zabrakło czasu na implementację do projektu. Nie znaczy to, iż nie zostanie dodane. Projekt choć oddajemy w wersji aktualnie nie do końca dopracowanej, będzie wciąż rozwijany.
>>
>**14. Moduł e-mail**
>> W zakładce kontaktów widnieje pole do którego można wpisać wiadomość. Pod nim, jeśli nie jesteśmy zalogowani trzeba się podpisać i następnie można wysłać. Jeśli jesteśmy zalogowani, podpis zostanie dodany automatycznie jako imię i nazwisko z konta Google.
>>
>**15. Kolejkowanie procesów**
>
> :x: Gotowe ale niewdrożone
>> Stworzyliśmy system wieloagentowy mający negocjować zasoby serwera do odpowiednich działań. Przykładowo przenoszenie większych plików trwa długo i blokuje serwer, przez co dostęp do chmury jest trudny lub niemożliwy. System kolejkowania ma sobie ustalić na podstawie aktualnie zużytych zasobów, jakie procesy mają pierwszeństwo, a jakie powinny być odłożone na moment najmniejszego obciążenia. Podobnie ja w przypadku tłumaczenia, dostanie to wdrożone z czasem. Więcej informacji u Serhiego.
>>
>**16. System Log'ów**
>> Dla trzymania kontroli nad działaniami na serwerze, stworzyliśmy system logów. Wyświetla on w konsoli odpowiedni komunikat informując o akcji, problemie itp. Każdy log trafia do pliku poza kontenerem by w razie problemu nie stracić informacji o przebiegu zdarzeń.
>>
>**17. Skrypt instalacji Trashpandy**
>> By całość działała trzeba przeprowadzić kilka niezbędnych konfiguracji takich jak wskazanie jaki folder ma być widziany w kontenerze docker'a czy gdzie mają trafiać logi. By uprościć ten proces, napisaliśmy skrypt wykonujący niezbędne konfiguracje w pełni automatycznie lub z wprowadzeniem ustawień ręcznie. Druga opcja przydatna jest w momencie gdy chcemy odbiec od domyślnych ścieżek, a nie chcemy wszystkiego po kolei ręcznie konfigurować.
>>
>**18. Narzędzia administratora**
>
>:x: Gotowe ale niewdrożone
>> Na początku myśleliśmy by stworzyć stronę zarządzania dla admina ale ostatecznie zdecydowaliśmy się na wykorzystanie wyszukiwarki jako swego rodzaju wiersza poleceń. Po wprowadzeniu odpowiedniego ciągu zapytań, nad wyszukiwarką pojawiła by się konsola/terminal wypisujący odpowiedzi, a pasek wyszukiwania posłużyłby do wpisywania komend. Niestety choć back-end'owa strona jest gotowa to nie zdążyliśmy połączyć jej z front-end'em.
___
## 6. Podsumowanie
### :notebook: Strzeszczając:
Praca nad tym projektem była nie lada wyzwaniem ale również samą przyjemnością i choć czasem napotykaliśmy problemy będącymi na pierwszy rzut oka nie do przejścia to zwykle udawało nam się stworzyć rozwiązanie.

Duża część kodu przez nas napisana nie jest podrobiona, ani kopiowania. Poza niektórymi funkcjami z frameworków całość praktycznie pisaliśmy sami od początku do końca, wzorując się jedynie niektórymi pomysłami i rozwiązaniami. Z czystym sumieniem możemy powiedzieć iż jest to masz system, przy którym każdy miał swój udział i całkowicie spełnił przydzieloną rolę. Dzięki systemowi git, praca była bardzo przyjemna, nie traciliśmy czasu na przerzucanie kodu, po prostu wysyłaliśmy najnowszą wersję i łączyliśmy do jednej najnowszej gałęzi.

Pomysł pracy nad własną chmurą powstał już dużo wcześniej, zanim dowiedzieliśmy się o przedmiocie na zaliczeni noszącym nazwę `Projekt`. Zobaczywszy okazję postanowiliśmy wprowadzić pomysł w życie, dlatego też choć jest to zakończenie prac oficjalnych, nie mamy zamiaru poprzestawać. Dokończymy Trashpandę z nadzieją, że rozwinie się ona dużo dalej przestając być jedynie chmurą internetową na dane, a stanie serwisem o wielu funkcjonalnościach. Jeszcze nam długo posłuży, jak nie na mac'u to na innym sprzęcie.

### :bookmark_tabs: Oceny:
Do oceniania podszedłem humorystycznie, jednak same oceny wystawiłem odpowiednio do zrobionej pracy jak i zaangażowania.
* **Serhii Riznychuk:** jest to człowiek, który ma niesamowitą wiedzę i z nas wszystkich chyba zrobił najwięcej dlatego jak psiakowi buda należy mu się pingwin :penguin:, a z ocen to  **5** 
* **Mikołaj Rychel:** poprosił o uśmiechnięte słoneczko więc oto i ono :sun_with_face:. Zrobił jednak kawał dobrej roboty pisząc menadżera plików dla systemu, pomógł mi również połączyć back-end z front-end'em, więc osobiście bym mu wystawił **5**
* **Aleksander Sinkowski:** jako iż robiłem za lidera, głównego front-end'owca, grzebałem w back-end'zie, bawiłem się z js'em i pisałem 2 sprawozdania to mam like a boss :sunglasses: piąteczkę: **5**
* **Aleksandra Pawlaczyk:** częściej jej nie było niż była, jednak sporo pomogła przy projektowaniu front-end'u, ogarnęła moduł e-mail oraz przetłumaczyła projekt na język angielski, więc myślę, że choć chciała niebieską żaglówkę, a mam tylko taką :boat:, to  też zasłużyła na: **5**
* **Marcin Ochociński:** Głównie robił za maskotkę i poprawiał morale. Jednak trzeba przyznać, że niemało pomógł w tworzeniu logów oraz wyjątków, a także pracował przy plikach konfiguracyjnych. Z czystym sumieniem dostaje bakłażana :eggplant: i powiedzmy, że: **4**


### :notebook: Elementy projektu:
#### :bookmark: Legenda
>:white_check_mark: Elementy wykonane i wdrożone
>
>:white_square_button: Elementy wykonane ale niewdrożone
>
>:black_square_button: Elementy na które zabrakło czasu

####  :open_book: Funkcje i założenia:
:white_check_mark: Własny sprzęt serwerowy

:white_check_mark: Publiczna domena

:white_check_mark: Serwer na systemie Fedora Server

:white_check_mark: Uruchomiony Docker

:white_check_mark: Zbudowany kontener dla docker'a

:white_check_mark: Przechowywanie danych na serwerze nie w kontenerze dockera

:white_check_mark: Aktualizacja projektu na serwerze za pomocą git'a

:white_check_mark: Konsola admina po stronie terminalu na serwerze

:white_check_mark: Baza danych na MySQL

:white_check_mark: GUI przeładowywane ajax'em

:white_check_mark: Testowy użytkownik `Faker`

:white_check_mark: Generator danych testowych

:white_check_mark: Logo Trashpanda własnego projektu

:white_check_mark: Logowanie za pomocą Google

:white_check_mark: Rejestracja nowego użytkownika

:white_check_mark: Tworzenie katalogów w TrashBox'ie

:white_check_mark: Upload plików do katalogu z plikami tymczasowymi `DUMP`

:white_check_mark: Sprawdzanie hashsum'y pliku tymczasowego

:white_check_mark: Przeniesienie pliku tymczasowego do katalogu użytkownika i rejestracja jego danych do bazy jeśli hashsum'a się nie powtórzy

:white_check_mark: Usunięcie pliku tymczasowego i dodanie linkowania do istniejącego jeśli hashsum'a się powtórzyła

:white_check_mark: Tajny folder z laseczkami w ascii

:white_check_mark: Skrypt instalacji systemu

:white_check_mark: Routing dla ajax'a

:white_check_mark: Menadżer plików używany przez serwer

:white_check_mark: Użycie dekoratorów

:white_check_mark: Skrypt proszący o dane do połączenia z bazą przy uruchomieniu Trashpandy

:white_check_mark: Tworzenie ścieżek do katalogów

:white_check_mark: Tworzenie ścieżek do plików

:white_check_mark: Pobieranie plików

:white_check_mark: Strona 404

:white_check_mark: Strony informacyjne

:white_check_mark: Wysyłanie e-mail'a ze strony z kontaktami

:white_check_mark: Projekt aktualizowany na github'ie

####  :open_book: To co czeka na wdrożenie:
:white_square_button: System rozproszonego kolejkowania

:white_square_button: Zmiana języka na stronie

:white_square_button: Spis numerów błędów dla log'ów

:white_square_button: Konsola administratora wywoływana na stronie po wpisaniu do wyszukiwarki odpowiedniej frazy

:white_square_button: Odseparowano krytyczne logi z możliwością ich wysłania jako wiadomość do admina na e-mail itp.

####  :open_book: To na co zabrakło czasu:
:black_square_button: Usuwanie pliku

:black_square_button: Wyszukiwarka plików

:black_square_button: Usunięcie TrashBox'a

:black_square_button: Obserwowanie innych użytkowników

:black_square_button: Wyszukiwanie innych użytkowników

:black_square_button: Przeglądanie zawartości innych TrashBox'ów

:black_square_button: Dodanie uprawnień do plików i katalogów

:black_square_button: Tworzenie kopii zapasowej plików

:black_square_button: Tworzenie kopii zapasowej bazy danych

:black_square_button: System komunikatów na stronie

:black_square_button: Tworzenie plików Torrent

:black_square_button: Dodanie opisu pliku i katalogu

:black_square_button: Dodanie tagów do pliku i katalogu

:black_square_button: Ograniczenie miejsca na dane użytkownika

:black_square_button: System kontroli wersji pliku

:black_square_button: Przenoszenie plików do kosza przed usunięciem

##  :mag_right: Explore, czyli linkacze odsyłacze:
### Trashpanda Cloud:
#### [http://trashpanda.pwsz.nysa.pl](http://trashpanda.pwsz.nysa.pl)

### Trashpanda GitHub:
#### [https://github.com/Morfeu5z/Trashpanda-Cloud](https://github.com/Morfeu5z/Trashpanda-Cloud)

### Trashpanda Docker:
#### [https://hub.docker.com/r/morfeu5z/trashpanda-cloud/](https://hub.docker.com/r/morfeu5z/trashpanda-cloud/)

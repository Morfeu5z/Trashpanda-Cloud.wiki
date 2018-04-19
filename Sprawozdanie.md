<span style="opacity: 0">Sprawozdanie</span>

>Projekt chmury internetowej
<div align="center">

![Logo](https://raw.githubusercontent.com/Morfeu5z/Trashpanda-Cloud/version/static/pic/trashpanda.PNG)

</div>

<div align="justify">

### Wstęp
Celem projektu jest postawienie własnego serwera na sprzęcie Mac Pro 1.1 i utworzenia na nim chmury z danymi wielu użytkowników. Podstawą chmury będzie system operacyjny Fedora 27 w wersji Server na której stoi Docker z przygotowanymi narzędziami. 

Rejestracja odbędzie się na zasadzie zalogowania na konto google i sprawdzenia czy użytkownik już istnieje. Jeśli nie to wyskoczy zapytanie czy chce założyć swój TrashBox. Jeśli tak to dostanie do dyspozycji 5GB pamięci. Domyślnie użytkownicy będą logowali się tylko z pomocą konta Google.

Wszystkie pliki domyślnie będą ustawione jako publiczne, jednak użytkownik dostanie możliwość zastrzeżenia wybranych plików jako prywatne. Podczas dodawania nowego pliku, program przeprowadzi porównywania z istniejącymi już plikami poprzez wykorzystanie hash sumy, a gdy wykryje identyczny plik, zamiast dodawania kolejnego, powiąże dodającego użytkownika z istniejącym już plikiem. 

Gdy użytkownik zechce usunąć plik, wówczas we wpisie wiążącym zostanie wprowadzona modyfikacja, przez co plik będzie widoczny w „Koszu”. Po opróżnieniu kosza plik zostanie usunięty całkowicie, bądź jeśli korzystają z niego inni użytkownicy, odłączony od konta tego kto usuwał. 

System daje możliwość update’u pliku dzięki czemu starsza wersja zostanie zachowana jako old, a nowa będzie aktualną. Pozwoli to na przywracanie poprzednich wersji plików. Serwer będzie również sprawdzał i usuwał pliki stare, nieużywane i niepołączone z żadnym użytkownikiem. 

>### Funkcjonalności:

* Administrator:
Blokowanie użytkowników,
Wyświetlanie logów,
	Zarządzanie zgłoszeniami,
	Blokada i analiza plików zgłoszonych.
	Użytkownik:
	Logowanie przez Google,
	Zmiana nazwy użytkownika (nickname),
	Zgłaszanie niebezpiecznych plików,
	Dodawanie plików,
	Przeniesienie do kosza,
	Usuwanie plików z kosza,
	Wyszukiwanie plików na własnej przestrzeni dyskowej,
	Wyszukiwanie plików globalnie,
	Pobieranie plików,
	Update pliku z przechowywaniem starszej wersji,
	Przywrócenie starszych wersji plików.

3.	Role i obowiązki:
Lider: 	
•	Aleksander Sinkowski (Super Boss)
Czuwanie nad projektem i etapami wykonywania zadań. Zebranie poszczególnych sprawozdań i stworzenie końcowego. Ocena końcowa osób biorących udział w projekcie. 
Front-end: 
•	Aleksander Sinkowski (boss)
Projektowanie design’u strony w wersji desktopowej oraz mobilnej. Oprogramowanie obsługa narzędzi oraz usług po stronie klienta. Tworzenie grafiki.
•	Aleksandra Pawlaczyk 
Projektowanie design’u strony w wersji desktopowej oraz mobilnej. Oprogramowanie obsługa narzędzi oraz usług po stronie klienta. Tworzenie grafiki.
Back-end: 
•	Serhii Riznychuk (boss)
Stworzenie architektury chmury, baz danych, obsługi baz danych, stworzenie narzędzi oraz usług chmury. Prowadzenie testów.
•	Mikołaj Rychel 
Stworzenie architektury chmury, baz danych, obsługi baz danych, stworzenie narzędzi oraz usług chmury. Prowadzenie testów.
Full-stack:
•	Marcin Ochociński
Będzie dynamicznie zmieniał front i pomagał tym co pomocy potrzebują, a także tester.

Administracja serwera: 
•	Serhii Riznychuk (boss)
Instalacja Fedory Server oraz niezbędnych narzędzi do zarządzania. Konfiguracja zdalnego dostępu. Serwis hardware’u. Wprowadzenie sztuk zaawansowanej magii (przede wszystkim czarnej).
•	Mikołaj Rychel 
Instalacja Fedory Server oraz niezbędnych narzędzi do zarządzania. Konfiguracja zdalnego dostępu. Serwis hardware’u.
•	Aleksander Sinkowski 
Instalacja Fedory Server oraz niezbędnych narzędzi do zarządzania. Konfiguracja zdalnego dostępu. Serwis hardware’u.

4.	Technologie i sprzęt:
Technologie web:
•	Front-end: HTML, CSS, JavaScript, AngularJS, Bootstrap.
•	Back-end: Django, MySQL, PostgreSQL.

5.	Etapy prac:

•	Podział obowiązków i ustalenie zakresu prac.
•	Instalacja Fedora Server na Mac Pro 1.1.
•	Konfiguracja serwera do pracy zdalnej.
•	Stworzenie wersji roboczej nakładki graficznej do obsługi chmury.

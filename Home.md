1. Podsumowaniem spotkania z dnia 28.05 powinien być opis funkcjonalności modułów.
Tutaj proszę wpisywać funkcjonalność każdego ze swoich modułów rozpoczynając każdą linię od znaku *, proszę podawać jaki moduł będzie z danej funkcjonalności korzystał

# Klient Optitrack
* 1 Aplikacja wyszukuje dostępne serwery
* 2 Podać parametry połączenia z serwerem: (connectionType, serverCommandPort, serverDataPort, serverAddress, localAddress, multicastAddress)
* 3 Jeśli udało się połączyć z serwerem, połącz się z Motive:
* Aplikacja ustala jaki jest typ (MarkerSet,RigidBody,Skeleton,ForcePlate,Device)
* 4 Pobierać dane z DataHandler():
* współrzędne x,y,z oraz qx,qy,qz,qw

# Panel sterujący i wizualizacja
## Umożliwianie poszczególnym modułom kalibracje i połączenie przez aplikację
### Łączenie Optitrac i UR3:
* wymaga ip optitrac[Moduł optitrac]
* wymaga ip UR3[Moduł UR3CPP]
### Po wciśnięciu przycisku KALIBRUJ"nazwa modułu" wyświetla okno dialogowe i pobiera potrzebne dane a potem wysyła ramkę z danymi do poszczególnych modułów
* informacje o danych wymaganych przez moduły[Optitrac],[Text2UR3]
## Wizualizacja stanu robota:
### Wyświetlanie położenia ramienia i markera: 
* wymaga danych o połozeniu TCP robota [Moduł UR3CPP]
* wymaga danych o położeniu markera[Moduł Optitrac]



# Optitrack2UR3
* funcjonalność1 + opis
* funcjonalność2 + opis

# TextToUR3
* wymaga danych kalibracyjnych o współrzędnych x,y,z [Panel Sterujący]
* Przekazanie do modułu wizualizacji danych o współrzędnych, tekście, który tworzy UR3
* przekazanie do UR3 konkretnych komend ruchowych(rozwinięcie w #2.) [UR3]

## 1.Kalibracja Modułu

* Nauka UR3, jakie współrzędne x,y,z reprezentują dane punkty na klawiaturze
* Nauka UR3, jakie przesunięcie w współrzędnych globalnych  reprezentuje konkretny przeskok pomiędzy przyciskami na klawiaturze


## 2.Działanie operacyjne systemu

* Użytkownik wprowadza dane do okna dialogowego, jaki jest ciąg znaków, który powinien odtworzyć na klawiaturze [moduł wizualizacji]
* tekst wysyłany jest do modułu Text2UR3
* Naprowadzenie fizyczne robota na 1(2 lub więcej) punkt charakterystyczny, który będzie bazą do kolejnych przesunięć
* Zatwierdzenie operacji, robot rozpoczyna sekwencje ruchów, której skutkiem jest wyklikanie przez UR3 oczekiwanych przez nas przycisków
*odległosc pomiędzy przyciskami jest liczona na podstawie odległosci pomiedzy punktami charakterystycznymi

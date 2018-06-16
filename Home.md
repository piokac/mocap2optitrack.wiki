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
### Po wciśnięciu przycisku KALIBRUJ"nazwa modułu" wyświetla okno dialogowe i pobiera potrzebne dane a potem wysyła ramkę z danymi do Optitrac2UR3
* informacje o danych wymaganych przez moduły[Optitrac],[Text2UR3]
## Wizualizacja stanu robota:
### Wyświetlanie położenia ramienia i markera: 
* wymaga danych o połozeniu TCP robota [Moduł UR3CPP]
* wymaga danych o położeniu markera[Moduł Optitrac]



# Optitrack2UR3
* funcjonalność1 + opis
* funcjonalność2 + opis

# TextToUR3
* wymaga danych kalibracyjnych[Optitrack2UR3]
* Obsługa wizarda do komunikacji z modułem wizualizacji stanu robota [Wizualizacja]
* przekazanie do UR3 konkretnych komend ruchowych [UR3]




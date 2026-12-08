Mamy już jako tako działający Hyprland, wiadomo config dalej kręci się dookoła defaultowego ale to i tak postęp. Umiemy względnie zarządzać oknami. Tylko że jedynym oknem jakie otwieramy jest terminal...

Nie ma zegarka, launchera, powiadomienia nie istnieją bla bla bla. Przydałoby się je uzyskać. Mamy dwie ścieżki: Manualna lub użycie Desktop Shella.

## 6.1 Czym jest Desktop Shell.

W poprzednich rozdziałach trochę o tym wspomniałem.
Desktop Shell to gotowy pakiet funkcji które dodajemy do window managera aby uzyskać pełne środowisko graficzne. To jeden program który robi wszystkie te "pierdoły" które wymieniłem wyżej.

Można w uproszczeniu zrobić takie pseudo równanie że Window Manager + Desktop Shell = Desktop Enviroment.

**Ważne:** Nie należy mylić desktop shell z shellem systemu. Powłoka systemu np. bash jest czymś zupełnie innym - tym programem który odpala się w terminalu.

## 6.2 Podejście pierwsze - samodzielne składanie środowiska (Manual)

To podejście polega na dodaniu do systemu wszystkich klocków w postaci programów które przestrzegają filozofii unixa (rób jedną rzecz i rób ją dobrze), a następnie zasadniczo dodanie ich do autostartu Hyprlanda. 

| Zalety | Wady |
| --- | --- |
| Bardzo duża swoboda konfiguracji | Każdy komponent wymaga ręcznego pisania configu |
| Możliwość wyboru dokładnie takiego narzędzia jakie chcemy | Poszczególne programy mogą mieć różne mechanizmy ustawień (.conf, .ini, .json, .lua)|
| Niezależność poszczególnych komponentów | Samodzielne utrzymanie spójnej kolorystyki wymaga więcej pracy |
| Możliwość nauki linuxa | Konieczność nauki linuxa |
| Możliwość tworzenia własnych oddly specific funkcji | Więcej procesów = więcej miejsc gdzie coś może się zepsuć |

> Dlaczego? 
> Każdy komponent jest osobnym programem, który komunikuje się z pozostałymi elementami środowiska za pomocą określonych protokołów i interfejsów.
>
> Przykładowo Waybar musi pobierać informacje o workspace'ach z compositora, a SwayNC musi odbierać powiadomienia wysyłane przez aplikacje.
>
> Takie rozwiązanie daje dużą elastyczność, ale wymaga również zadbania o poprawną integrację. Dodatkowo każdy program może mieć własny system motywów i konfiguracji, co komplikuje utrzymanie jednolitego wyglądu pulpitu.

## 6.3 Podejście drugie - Desktop Shell (Noctalia)

Jeżeli nie chcemy konfigurować 10 narzędzi samodzielnie, możemy skorzystać z gotowego Desktop Shella. 

W naszym przypadku będzie to Noctalia - wybrana ponieważ jej używam

Jest to nowoczesny shell przeznaczony do kompozytorów wayland. Zawiera wszystkie funkcje których potrzebujemy. Włączająć w to tapety, launcher a nawet override configów naszych innych aplikacji żeby przestrzegały theme noctalii (zmieniasz kolory noctalia to zmieni się kolor terminala, albo innych gui)

| Zalety | Wady |
| --- | --- |
| Wszystko jest w jednym programie | Jesteśmy ograniczeni decyzjami dev teamu noctalii |
| Spójny wygląd wszystkich elementów środowiska | Niektóre zaawansowane rozwiązania mogą nie być dostępne |
| Jeden Proces, Jeden Logfile z błędami | Aktualizacja może popsuć dużo rzeczy na raz |
| Wszystko działa po dodaniu 1 linijki do configu hyprlanda | |

## 6.4 Co wybierasz?

W zależności od twojego wyboru:
- Manual - przeczytaj rozdział 7A-7D
- Noctalia - skocz do rozdziału 7E



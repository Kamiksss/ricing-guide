# 01. Z czego składa się desktop linuxa
Zanim przejdziemy do typowego działania musimy zrozumieć co właściwie robimy.
Najistotniejsze wydaje mi się to co mówiłem wiele razy - dystrybucja nie ma znaczenia pod kątem wyglądu. To co Cię interesuje to środowisko graficzne (Desktop Environment). Potrzebujemy jednak istotnego rozgraniczenia

## 1.1 Desktop Environment vs Window Manager

To dwa pojęcia które należy rozróżnić żeby wiedzieć czego w ogóle szukać.

### Desktop Environment
To jest cały kombajn wielu elementów które w połączeniu tworzą sensowne środowisko pracy. Dwa najpopularniejsze z nich to twoja KDE Plasma (przypomina Windows) oraz GNOME (trochę jak macOS ale to uproszczenie).

Z tych interesowałbym się tylko plasmą ale wspomnę że jest jeszcze cosmic i xfce (są bardziej minimalistyczne ale dalej out of the box) - dobre na słabsze kompy (w sensie takie 2010).

Typowe środowisko robi wszystko czego oczekujesz na windowsie:
- Zarządza ułożeniem okienek
- Panel powiadomień
- Obsługa tapet
- Aplikacje typu ustawienia/panel sterowania
- Daje ci też defaultowe aplikacje - notatnik, galeria zdjęć, przeglądarka PDF

Ważne jest to że te elementy są mocno zintegrowane. Instalując plasmę pobierasz wszystkie jej aplikacje i masz najbardziej spójne środowisko.

### Window Manager (WM)

To jest menadżer okien, i tylko manager okien (odpowiednik dwm.exe). Robi jedną rzecz i robi ją dobrze (tzw. filozofia unixa) - ustawia okienka na ekranie, dobiera ich rozmiar, określa które okno ma focus itd.

**Ważne**: wyróżniamy dwa podstawowe typy WM.
- *Floating* - okna zachowują się jak na windowsie, wszystko się stackuje, możesz ustawiać je dowolnie, rozciągnać itd.
- *Tiling* - okna automatycznie wypełniają całą dostępną przestrzeń na ekranie, otworzenie nowego okna np. powoduje że zajmuje pół ekranu kurcząc apkę która była wcześniej do drugiej połowy

Praktycznie każdy tiling WM ma opcję przełączenia okna w tryb floating.

Sam window manager nie zapewnia żadnych paneli, launchera aplikacji a nawet ekranu blokady. Te elementy należy dobrać i uruchomić

### Podsumowując
- DE = gotowy system do użytku
- WM = jeden z elementów takiego systemu, dodajemy do niego resztę i wtedy otrzymujemy użytkowy system

## 1.2 Czym jest kompozytor

Kompozytor jest modyfikatorem obrazu wyświetlonego na ekranie. Dzięki niemu możliwe są takie rzeczy jak:
- Przezroczystość
- Rozmycie / blur
- Cienie
- Animacje otwierania okienek
- Płynne przejścia

Zatem Window Manager i Kompozytor nie są tym samym. jeden układa okna drugi je prezentuje. W dzisiejszym linuxie w praktyce jeden program robi obie rzeczy na raz więc podział jest raczej na poziomie yyy acutally 🤓

## 1.3 X11 (inaczej Xorg) oraz Wayland
Generalnie sesja graficzna linuxa może być jednym z tych dwóch "typów" - ciężko określić co to jest dokładnie.
Nie są to środowiska czy WM tylko taki poziom niżej, fundament na którym to wszystko stoi. (coś jak sterownik)

Ogólnie ten rozdział jest ten rozdział jest mocno techniczny i możesz go pominąć - **TLDR: Używamy Wayland**

### X11 
> To starszy system (w sensie literalnie lata 90.). Do dzisiaj niektórzy tego używają, tacy puryści na gentoo itd. Jest turbo minimalistyczny. Tutaj jest bardzo wyraźny podział na X server (główny proces który zarządza oknami), window manager (rysuje to co serwer nakazał) i kompozytor (nakłada efekty). Ja nie widzę w ogóle potrzeby używania tego ale wspominam bo prawdopodobnie przewinie się kiedyś ta nazwa przy kilku zagadnieniach. Przykładami WM pod niego jest: dwm, qttile, xmonad, bspdm ale raczej cie to nie obchodzi.

### Wayland
> To nowoczesny (dobra, nowocześniejszy...) system sesji. Protokuł Wayland łączy w sobie wszystkie 3 funkcje. Jego cechą nadrzędną jest bezpieczeństwo - jeśli aplikacja nie ma focusu to nie moze odczytać niczego - nie widzi inputu klawiatury, nie widzi pozycji kursora itd. Funkcje pokroju udostępnianie ekranu lub keybinds oczywiście działają ale to nie jest moment na tłumaczenie tego. Przykładami z największą liczbą userów są Hyprland i niri.

Najistotniejsze do zapamiętania jest to że jest to dziś główny sposób wyświetlania GUI i tego się trzymajmy

### XWayland - tłumacz

Xwayland to narzędzie które pozwala uruchomić aplikację napisaną na X11 w Wayland. Na większości kompozytorów Wayland (Hyprland included) działa out of the box.

## 1.4 Z czego jeszcze składa się taki pulpit?

Skoro wiemy że WM jest tylko elementem gotowego Desktop Environment dowiedzmy się czego jeszcze potrzebujesz. Tutaj zaczyna się modularność, wszysztko można łączyć z wszystkim. Jeden status bar działa tak samo na Hyprland, niri itd.

| Kompontent | Do czego służy | Najpopularniejsze narzędzie |
| --- | --- |---|
| Status bar/ Pasek z godziną | wyświetla podstawowe rzeczy jak kalendarz, na którym jesteś workspace itd | Waybar|
| Launcher | Pozwala na uruchomienie aplikacji| Rofi|
| Notification daemon | Wyświetla powiadomienia z aplikacji | SwayNC|
| Wallpaper manager | Wyświetla tapetę | awww, hyprpaper|
| Screen locker | Blokuje dostęp do sesji | Hyprlock|
| Terminal Emulator | To jest aplikacja ale kluczowa | Kitty, alacritty|
| File manager | Przeglądarka plików | Nautilus, Dolphin, Thunar |

To przykłady, pewnie znajdzie się jeszcze kilka rzeczy. Jak widać mamy tutaj sporo rzeczy ale większość ustawia się raz i zapomina.

### Alternatywa
 Jeżeli nie chcemy lepić configów dla 10 różnych małych apek możemy skorzystać z tak zwanego desktop shella. To jest program który robi wszystko co DE, oprócz okien. Czyli łączmy go z kompozytorem i mamy gotowe środowisko. Używanym przeze mnie shellem jest Noctalia której poświęce rozdział. Są inne jak DankShell, oraz można napisać swój własny z użyciem biblioteki Quickshell, ale to wymaga programowania.

## 1.5 Podsumowanie rozdziału

Desktop Linuxa może być zarówno zintegrowaną platformą gdzie wszystko działa i jest spójne, oraz może być również placem zabaw gdzie spędziesz 30 godzin aby odpicować se pulpicik typowo pod siebie.

Zapamiętaj:
DE - kompletne środowisko graficzne np. KDE Plasma
WM - menadżer okien, jest tylko elementem DE np. Hyprland
Kompozytor - w dzisiejszej nomenklaturze to samo co WM.
Wayland - mocno techniczny termin oznaczający niejako sterownik graficzny.
Komponenty desktopu - wszystko co zawiera DE a nie jest WM.
Desktop Shell - asystent który może pomóc w sklejaniu ładnego pulpitu

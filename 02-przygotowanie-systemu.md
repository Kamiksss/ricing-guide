Masz już pewną wiedzę dotyczącą systemów arch ponieważ mówię ci o tym co przerwę i na pewno już przesiąkłeś chociaż trochę. Tutaj krótko powiem o takich technicznych rzeczach które są podstawami żebyś nie musiał pytać AI o najbanalniejsze sprawy.

## 2.1 Zarządzanie pakietami

CachyOS to jest arch, jest pare tweaków, instalator graficzny bla bla bla. Ale pod maską to ten sam jeden piękny ArchLinux więc używasz narzędzi z ArchLinux, ArchWiki to największa skarbnica wiedzy etc. etc.

### Aktualizacja
Chcąc nie chcąc musisz pamiętać o aktualizacjach bo jak się nawarstwi to updateów to mogą pojawić się konflikty. Ciekawe czy uda ci się pierwszy update hehe.

Aby zaktualizować system

```bash
sudo pacman -Syu
```
> Każda literka coś znaczy nie będę rozpisywać za każdym razem bo to bez sensu:
>  S - sync czyli połącz z zdalnym repozytorium
>  y - refresh czyli odśwież bazę danych (sprawdź czy aktualne)
>  u - update czyli zastąp stare pakiety nowymi 

> Arch/Cachy nie wspierają partial upgrade czyli aktualizacji tylko pojedynczych pakietów, nie należy tego robić: zawsze -Syu = nigdy -Sy 

### Wyszukiwanie pakietów

Aby zainstalować pakiet używamy
```bash
sudo pacman -S *nazwa-pakietu*
```
Jeśli nie znamy nazwy możemy albo wejść na [strone z pakietami](https://dashboard.cachyos.org/) albo wpisać komendę
```bash sudo pacman -Ss *słowo kluczowe*
```
## 2.2 Repozytoria oficjalne a AUR

Wiesz czym jest repozytorium prawda? Taka baza danych z paczkami. CachyOS używa repozytoriów archa oraz swoich własnych. Oba są połączone i używamy do nich pacmana. Praktycznie wszystkie pakiety które nas interesują do ricingu będą w tych repozytoriach.

### Oficjalne repozytoria

To nasz główny sposób instalacji oprogramowania. Te pakiety są budowane przez zaufanych ala adminów i gotowe do pobrania w formie binarek

Przykładowo wyszukując z użyciem pacman -Ss możemy znaleźć

```
extra/nazwa-pakietu
cachyos/inny-pakiet
```

### Arch User Repository (AUR)

AUR to nie jest repozytorium pakietów binarnych. To zbieranina plików nazywanych PKGBUILD które są w gruncie rzeczy skryptami bash które pobierają source code ze źródeł (głównie github), budują/kompilują program i instalują go w zystemie

Do korzystania z AUR używa się tak zwanych helperów które są nakładkami na pacmana (najpopularniejszy nazywa się yay - nie mam pewnosci czy jest zainstalowany od razu na cachy)

**UWAGA: Nie pobieraj losowych pakietów z AUR bez czytania pliku PKGBUILD. Zasadniczo to najprostrzy sposób żeby ściągnać sobie malware na linuxie.
To ma być poradnik ricingu więc nie wyjaśnię ci tutaj jak to czytać.**

### To kiedy używać AUR?

W tym poradniku postaram się ograniczyć się do repozytoriów binarnych, chyba że będzie to naprawde niezbedne to wczesniej sam obejrze te PKGBUILDy.

## 2.3 Gdzie są te wszystkie pliki.

To moment na który czekałeś. "Gdzie to się instaluje jak pobiorę tym pacmanem".

Spieszę z odpowiedzią: to zależy, ale jest bardziej przewidywalne niż na windows.

Musimy rozgraniczyć jednak dwie rzeczy: System vs config użytkownika.

### Ustawienia systemowe Linuxa.

Wszystko co systemowe trafia na sam szczyt hierarchi do root file system czyli / Jest tam dużo katalogów ale najistotniejsze są dwa w naszym przypadku:
- /etc - tutaj trafiają pliki konfiguracyjne - zawsze tekstowe. Jest to coś w rodzaju rejestru windowsa, tylko nie ssie.
- /usr - tutaj trafia wszystko co zostanie zainstalowane jako systemowe. mamy tutaj takie rzeczy jak /usr/bin (binarki czyli programy) i /usr/share gdzie trafiają assety (/usr/share/icons, /usr/share/applications (skróty które wykrywa menu start/launcher), /usr/share/licences (licencja każdego programu) i wiele więcej)

Tymi rzeczami zarządza pacman - jeśli usuniesz pakiet to on posprząta usuwając wszystko z powyższych folderów - nie zostanie nawet ślad (oprócz logów pacmana heh)

### Ustawienia użytkownika

Tutaj jest większe zamieszanie troche. Katalog użytkownika również znajduje sięw rootfs, w katalogu /home np. /home/kamiksss. W świecie linuxa oznacza się go jako ~ czyli ~/Desktop => /home/kamiksss/Desktop

Każdy program który uruchomisz ma pełne prawo odczytu i zapisu w katalogu domowym. zwykle przy pierwszym uruchomieniu stworzy on swój config.

No dobra ale gdzie? W 90% przypadków będzie to ~/.config/nazwa-apki, i tyle wystarczy w części podstawowej.

Ważne dla ciebie: Pacman nie ingeruje w twój katalog domowy, jeżeli firefox utworzył ~/.config/mozilla/firefox to odinstalowanie firefoxa nie usunie jego configuracji => możesz to zrobić ręcznie

> Are you still reading?
> okej większość aplikacji przestrzega tak zwanego XDG Base Directory. to jest standard który mówi co gdzie powinno być. Mamy więc takie katalogi:
> - ~/.config = pliki configuracyjne (tutaj będziemy riceować)
> - ~/.cache = tutaj jest cache, zaleca się co jakiś czas przeczyścić ten folder, trochę jak windows %TEMP%
> - ~/.local/share = to jest trochę taki AppData, tutaj trafiają dane użytkownika np. domyślnie tutaj steam tworzy swoje steamapps gdzie zainstlują ci się gry>
> Generalnie niektóre aplikacje poorly written mogą też tworzyć swoje configi bezpośrednio w katalogu domowym. czyli np wszystko będzie w ~/.minecraft. Nie jest to porządane, społeczność z tym walczy i jest presja na deweloperów aby XDG było przestrzegane.

### Ukryte pliki (dotfiles)

To bardzo ważne słowo. Generalnie w systemach unixowych jeśli plik zaczyna się od kropki to jest hidden. Terminal go nie pokaże przy komendzie ls, w eksploratorze też domyślnie ich nie zobaczysz

aby wyświetlić te pliki w terminalu należy użyć flagi -l lub w eksploratorze kliknąć zwykle Ctrl+H
```bash
ls -l folder
```
Jak możesz zauważyć katalog ~/.config jest ukryty, dlatego wszystkie podfoldery i pliki w nim nazywami naszymi dotfiles. to te właśnie pliki edytujesz aby riceować.

Warto je backupować przed dużymi zmianami, najprościej robiąc kopie folderu, gita cię uczyć nie będę bo nie lubisz heh.

## 2.4 Podsumowanie 

1. Wszyskie pakiety które będziemy pobierać będziemy starali się instalować z repozytoriów binarnych używając pacmana.
2. Nie pobieraj rzeczy z AUR bez choćby spytania AI.
3. Konfiguracje systemowe są w /etc, Użytkownika w ~/.config. /usr to królestwo pacmana i tam mu nie przeszkadzamy.
4. Dotfiles to ogólna nazwa plików konfiguracyjnych.

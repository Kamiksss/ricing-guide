Heh dopiero teraz zaczniemy prawdziwe podwaliny pod rice. chyba muszę to zaznaczyć na wstępie bo jest szansa że nie dojdziesz do tego etapu XD.

Teraz już wiesz o tych wszystkich podwalinach więc zaczniemy migrację do nowego środowiska - Hyprlanda

## 4.1 Ale dlaczego ten Hyprland.

TLDR: Jest najpopularniejszy.

Hyprland jest kompozytorem wayland który działa sensownie out of the box, ma świetną dokumentację [na swojej wiki](https://wiki.hypr.land)

Tutaj zaczynają się schody ponieważ właśnie straciliśmy wszystko co Plasma nam dawała i zostajemy tylko z ładnymi animacjami otwierania okienek i tapetą z anime dziewczynką w standardzie. Czyli w sumie same plusy.

Najważniejsze założenia hyprlanda:
- Jest Dynamic Tiling WM - wszystkie okna są widoczne, można je przełączyć na floating, ma wiele układów jak rozstawia te okna.
- Workspaces - masz w sumie 10 pulpitów na których rozkładasz okna z możliwościami przypisania np. firefox zawsze otworzy się na 1, discord na 4, steam 5 etc.
- Animacje i wizualia - ładne by default, wyłącz żeby oszczędzić baterie
- Konfigurowalność - ma rozbudowany config i możliwość sterowania terminalem (przydatne do skryptów jak się wdroższysz)

## 4.2 Co stracilśmy wyłączając KDE Plasme 
No naprawdę wiele. Oczywiście aplikacje na dysku jak firefox zostały ale nie bardzo możesz je włączyć bo nie masz paska ani nawet launchera, musisz go doinstalować. Na szczęście pod SUPER+Q masz terminal więc nie musisz odpalać TTY.

Musimy zadbać o wszystko co omówiłem w rozdziale 2 czyli:
- pasek
- powiadomienia
- launcher apek
- zarządzanie tapetami (chyba że dziewczynka ci się podoba)
- lockscreen
- Bindy klawiszy F (podjaśnianie, wyciszanie)

## 4.3 Instalacja Hyprlanda
Na początku nie warto odinstalowywać plasmy, możesz bez problemu mieć oba i wybierać podczas logowania gdzie wchodisz.

**Istotna sprawa:** Hyprland zakłada że masz zainstalowany terminal kitty. Jeśli go nie masz utkniesz bez możliwości zrobienia niczego.

Zainstalujmy więc te dwie rzeczy:
```bash
sudo pacman -S hyprland kitty
```

Warto zauważyć że instalujemy pakiet extra/hyprland więc jest to binarka z oficjalnego repo. Najnowsza wersja jest dostępna w aur/hyprland-git ale to nas nie interesuje.
> Dlaczego? 
> wersje -git pakietów oznaczają latest commit z githuba, nawet tak dynamiczny linux jak arch nie nadążyłby z aktualizowaniem repozytoriów (bo są rozproszone po świecie) więc nie ma dla nich binarek => instalowanie pakietu -git polega na budowaniu ze źródeł / kompilacji co zajmie dobre 20 minut na nowym ryzenie, a co dopiero na czymś słabszym

## 4.4 Pierwsze uruchomienie
Po instalacji wystarczy wylogować się z plasmy. Trafisz do ekranu logowania gdzie będzie opcja wyboru Hyprlanda z rozwijanej listy.

Po zalogowaniu powita nas anime dziewczynka oraz prawdopodobnie ekran powitalny który może pomóc w zrozumieniu podstaw.

Aby otworzyć terminal należy nacisnąć *SUPER + Q*. Kitty powinno sie pokazać.

## 4.5 Nie usuwaj Plasmy. 

Na razie środowisko Hyprlanda jest gołe i wesołe, a więc niewygodne. Apki średnio będą działać, nie masz keybindów więc twoja praca będzie daleka od produktywności. Więc miej awaryjnie normalne DE 

## 4.6 A czemu nie to co masz na laptopie? i co to w ogóle jest?

Na chinolu używam niri, drugi najpopularniejszy kompozytor Wayland.
On działa trochę inaczej, jest scrolling a więc ekran jest nieskończony itd.

Pobrałem go w sumie żeby poużywać sobie czegoś innego, ale widzę jego wady, mało pluginów, słabe skryptowanie i ogólnie brakuje mi w nim paru featureów. Wiesz z resztą że mówię że przejde na hyprlanda ale nie chce mi sie zmienac teraz w srodku semestru

Hyprlanda zalecam dlatego że używam go na main pc, jestem w stanie z nim pomóc, coś podpowiedzieć itd.
No i najwięcej go jest na r/unixporn więc najłatwiej się inspirować hehe.

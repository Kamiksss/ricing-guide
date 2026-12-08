
Okej tutaj zaczyna się jazda, nie przeraź się tym wszystkim. Nie chwytaj za głowę że to wszystko jest takie trudne bo pamiętaj że jest AI, a ja staram się pomóc.
Mamy już gotowego hyprlanda wraz z terminalem kitty. Przejdźmy do pierwszej zmiany czegokolwiek.

## 5.1 Ważne zastrzeżenie dotyczące Lua.

Od wersji 0.55 Hyprland porzucił swoją starą składnie configu nazywaną hyprlang na rzecz Lua.

Lua to jest skryptowy język programowania (robi się w nim gry roblox i często skrypty w misjach np. GTA V) prosty w obsłudze ale ważnym jest że Jejaje często zapominają o tym wydarzeniu i mogą podawać ci configi w tym starym. Dlatego zawsze musisz napisać "Pamiętaj że hyprland przeszedł na lua".

## 5.2 Gdzie jest główny plik konfiguracyjny?
```plaintext
~/.config/hypr/hyprland.lua
```

To jest moment w którym należy zrobić przerwę. Na tym etapie nie zamierzam uczyć cię vima. najlepiej jakbyś zainstalował jeden z dwóch edytorów kodu:
- Terminalowy micro - wpisujesz micro ścieżka i masz keybinds takie jak w windows Ctrl+S,C,V
- code (vscode ale pakiet nazywa się code) - normalny graficzny program, możesz zainstalować sobie w nim addon lua syntax żeby ci podkreślało błędy składni itd.

## 5.3 Jak czytać lua?

Nikt ci nie każe się uczyć całego języka ja też nie umiem, bo nie będziesz używać jakiś pętli, ifów itd. przykładowa konfiguracja tam w środku
```lua
hl.config({
  general = {
    gaps_in = 5,
    gaps_out = 10,
    -- komentarz który nic nie wnosi
    border_size = 2,
    layout = "dwindle"
  },
})
```

Wiem że już ci słabo spokojnie. Co tu właściwie widzimy?
- hl.config(...) = główna funkcja która ustawia opcje Hyprlanda
- general = kategoria ustawień. Wszystko jest klarownie opisane [tutaj na wiki](https://wiki.hypr.land/configuring/core/config-options/)
- {} = tablica w której będą ustawienia wyglądające tak: key = value
- stringi muszą być w "cudzysłowach", liczby nie
- jeżeli linia zaczyna się od -- to interpreter lua ją ignoruje

## 5.4 Skróty klawiszowe

To absolutnie najważniejszy element używania Window Managera. W defaultowym configu są już podstawowe skróty takie jak SUPER+(1 do 0) zmieniające workspace, SUPER+Q otwiera terminal itd.

Aby stworzyć skrót klawiszowy wykorzysujemy funkcję hl.bind()

```lua
hl.bind("SKRÓT", hl.dsp.exec_cmd("KOMENDA"))
hl.bind("SUPER + Q", hl.dsp.exec_cmd("kitty"))
```

Ten bind który jest już w configu oznacza że hyprland wykona komendę kitty czyli otworzy terminal po naciśnięciu SUPER + Q

### Dispatch
Okej ale co to jest za potwór jako drugi argument? Rozbijmy go:
- hl. to jakaś funkcja hyprland
- dsp. to dispatcher, są różne opisane na wiki, to ma być prosty guide więc nie mogę rozpisywać wszystkiego bo się poddasz.
- exec_cmd to nasz wybrany dispatcher, oznacza "wykonaj komendę w nawiasie"

Są różne inne dispatchers np.
```lua
-- Zamknięcie aktywnego okna
hl.bind("SUPER + C", hl.dsp.window.close())
-- Przełączenie aktywnego okna w tryb floating
hl.bind("SUPER + V", hl.dsp.window.float())
-- Przeniesienie fokusu w lewo
hl.bind("SUPER + H", hl.dsp.focus({ direction = "l" }))
-- Przeniesienie fokusu w prawo
hl.bind("SUPER + L", hl.dsp.focus({ direction = "r" }))
```

jeszcze jeden kluczowy dotyczy manipulacji workspace'ami
```lua
-- Przełączenie na workspace 1
hl.bind("SUPER + 1", hl.dsp.focus({ workspace = "1" }))
-- Przełączenie na workspace 2
hl.bind("SUPER + 2", hl.dsp.focus({ workspace = "2" }))
-- Przeniesienie aktywnego okna na workspace 1
hl.bind("SUPER + SHIFT + 1",
    hl.dsp.window.move({ workspace = "1" }))
```
## 5.5. Okna i sposoby ich rozmieszczania
Jedną z najważniejszych cech Hyprlanda jest możliwość dynamicznego rozmieszczania okien.

### Układ 
Domyślnie wykorzystuje on układ dwindle, ale dostępne są również inne sposoby organizacji przestrzeni roboczej.

Najważniejsze układy:
- Dwindle — okna są rozmieszczane w sposób przypominający podział przestrzeni na coraz mniejsze obszary. Kolejne okna zajmują dostępne miejsce, tworząc układ przypominający drzewo binarne.
- Master — jedno okno pełni rolę głównego, a pozostałe zajmują przestrzeń obok niego.
- Scrolling — okna są rozmieszczane w przewijanym układzie, zamiast zawsze dopasowywać się do widocznego obszaru.
- Monocle — okna zajmują cały dostępny obszar, a użytkownik przełącza się pomiędzy nimi.

Możemy wybrać domyślny układ za pomocą:
```lua
hl.config({
    general = {
        layout = "dwindle",
    },
})
```

### Tiling i floating

Niezależnie od wybranego układu możemy również korzystać z okien pływających (floating windows).

W praktyce oznacza to, że nie każde okno musi podlegać automatycznemu rozmieszczaniu. Możemy na przykład wyświetlić kalkulator, małe okno ustawień lub terminal nad pozostałymi aplikacjami.

Stan floating możemy przełączać skrótem przypisanym wcześniej do:
```lua 
hl.dsp.window.float()
```
>Dlaczego?
>Dynamic tiling pozwala compositorowi automatycznie przydzielać przestrzeń nowym oknom. Nie musimy ręcznie przesuwać i zmieniać rozmiarów aplikacji.
>
>Floating zachowuje natomiast bardziej tradycyjny sposób pracy. Oba rozwiązania mogą współistnieć, dlatego nie musimy rezygnować z klasycznego zachowania okien tam, gdzie jest ono wygodniejsze.

## 5.6 Workspace'y
Workspace'y, czyli przestrzenie robocze, pozwalają organizować otwarte aplikacje bez konieczności trzymania wszystkiego na jednym ekranie.

Możemy przykładowo przyjąć następujący podział:
| Workspace | Przeznaczenie |
| --- | --- |
| 1 | Firefox |
| 2 | Obsidian |
| 3 | Spotify |
| 4 | Steam i gry |

Warto używać ich bo jak masz otwarte 3-4 okna to robi się mało miejsca na tych 27 calach

## 5.7 Reguły okien (window rules)
To chyba druga najważniejsza sprawa

Niektórych apek po prostu używa się lepiej jak są luźno na ekranie np. kalkulator. Możesz powiedzieć Hyprland żeby automatycznie ustawiał go na float, a firefox był na workspace 1

```lua
hl.window_rule({
  match = {
    class = "KLASA_PROGRAMU" -- można również po title ale class jest bardziej specific więc lepiej
    },
  float = true, -- ustawiamy żeby domyślnie latało
  workspace = 2
})
```

### A jak sprawdzić klasę okna?

najlepiej użyć komendy hyprctl clients => zwróci ona wiele ciekawych informacji w tym class i title.

## 5.8 Autostart - co uruchomić razem z Hyprlandem?

W Plasmie lub Windows wiadomym jest że chcesz mieć programy które same startują po zalogowaniu - np. discord czy spotify

W środowisku from scratch jest to szczególnie ważne. Bo musisz odpalić przecież niektóre moduły które siedzą w tle np. tapetę, pasek statusu albo daemon powiadomień

\*daemon - w systemach unix oznacza program bez gui działający w tle.

Najlepiej stworzyć sobie jedną dużą listę programów do autostartu.
```lua
hl.on("hyprland.start", function()
    hl.exec_cmd("waybar")
    hl.exec_cmd("discord")
    hl.exec_cmd("steam")
end)```

>Dlaczego?
>
>Hyprland udostępnia system zdarzeń, który pozwala reagować na określone sytuacje podczas działania compositora.
>
>hyprland.start jest zdarzeniem emitowanym po uruchomieniu sesji. Możemy podpiąć do niego własną funkcję Lua i wykonać odpowiednie polecenia.
>
>To bardziej elastyczne rozwiązanie niż sztywna lista programów uruchamianych bezwarunkowo przez zewnętrzny mechanizm autostartu.

## 5.9. Przeładowywanie konfiguracji i diagnostyka

Podczas eksperymentowania z ustawieniami nie chcemy za każdym razem wylogowywać się z sesji i uruchamiać jej ponownie.

Na szczęście Hyprland potrafi automatycznie wykrywać zmiany w plikach konfiguracyjnych. Każdy zapis pliku ~/.config/hypr/hyprland.lua powoduje hot reload więc nie musisz się przelogować aby zobaczyć zmiany.

## 5.10 Podsumowanie

I know that was a lot. Po 4 nudnych rozdziałach gadania nagle rzucam cię do pisania jakiegoś kodu w skryptach roblox. Ale nikt nie mówił że ricing jest łatwy. Na pocieszenie mogę powiedzieć że inne moduły zwykle są prostrze do configurowania bo są w normalnych plikach .conf gdzie piszesz key = value. Ale trochę CSS się może pojawić 💀

W następnym rozdziale przejdziemy do tego że skoro ten Hyprland to jakiś taki skomplikowany, to może warto się zastanowić nad użyciem Desktop Shella, przynajmniej na początku hehe...

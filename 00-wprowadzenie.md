## Czym jest ricing
Nie będę tutaj tak jak ChatGPT proponował pisać o wielkiej historii całego unixporna, tym bardziej że pewnie nie przeczytasz i tak całości. Pisze se to z nudów bo może się przyda tobie albo spokujowi albo komuś innemu.

Ricing to oczywiście jest odwalanie tych ładnych pulpitów gdzie wszystko jest spójne. Wiadomo że część jest nieużywalna bo ma tylko ładnie wyglądać ale ja będę się skupiał tylko na tym co faktycznie się przydaje. Postaram się opisywać wszystko klarownie i wyraźnie rozdzielać "jak zrobić" od "dlaczego tak to działa". Będę wyjaśniał pewne koncepcje (np. "gdzie to sie instaluje mi na dysku").

## Jak z tego korzystać
Wiadomo nie będziesz czytać całego. Liczę że chociaż jeden plik w całości cię zainteresuje. Niemniej - poradnik porozbijałem na niezależne rozdziały, najlepiej czytać oczywiście pokolei ale postaram się żeby dało się niezależnie od np. tapet ustawić kolorki terminala itd.

Treść podzielę na dwa rodzaje informacji

**Jak** - clue tematu, tutaj wyjaśnie jak wykonać daną czynność, same konkrety tak jak ojciec instalujący sterownik
> Dlaczego - w takim bloku wyjaśnie rzecz trochę bardziej w swoim stylu. Postaram sie żeby to były inforamcje z gwiazdką dla chętnych (pamiętaj że mama mówi że jesteś chętny) które nie są wymagane żeby mieć piękny desktop ale wiesz już że wychodzę z założenia że lepiej wiedzieć co pod spodem generuje dany output.

Nie będę tutaj wpierdzielać całych plików configuracyjnych bo jak wspomniałeś chciałbyś "od zera zrobić swoje". Skupię się tylko na najważniejszych fragmentach zostawiając ci pole do popisu.

## Założenia techniczne
Pamiętam że chyba masz CachyOS czyli w sumie Archa, więc jeśli pojawią się komendy to będą the Arch way. Z tego co pamiętam coś tam ogarniałeś więc tylko przypomnę:
- sudo = run as admin
- pacman -Syu czyli sync(użyj zdalnych), refresh(ściągnij nowe), update(zainstaluj aktualizacje) = twój windows update ale kiedy chcesz
- pacman -S \*pakiet*\ czyli sync(jak wyżej) = zainstaluj pakiet
- pacman -Rns \*pakiet\* czyli Remove, recurreNtly(usuń też dependencies),noSave(nie zapisuj starych configów w /etc) = odinstaluj pakiet

Będziemy używać repozytoriów binarnych/głównych, nie AUR (w ostateczności), więc te 3 komendy wystarczą

Dodatkowo masz obecnie środowisko graficzne KDE Plasma (najbardziej windowso-podobne) które też da się sensownie riceować, docelowo wyślę cię na hyprland bo jest najpopularniejszy i mam w nim ekspertyzę.

## Co chcemy osiągnać
Przejdziemy tutaj pokolei drogę od stanu obecnego czyli Plasmy do Hyprlanda gdzie będę tłumaczyć co właściwie trzeba zrobić żeby riceować. Będzie wybór między pełnym from scratch a easymode. Postaram się wyjaśnić co robią poszczególne pakiety w tym całym burdelu co pozwoli wybrać rzeczy świadomie.

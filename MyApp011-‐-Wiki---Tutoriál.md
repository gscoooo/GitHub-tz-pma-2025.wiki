# Uživatelská příručka a technický přehled aplikace "Objednávka Pizzy"

Tato příručka vás provede používáním aplikace a vysvětlí klíčové technické koncepty použité při jejím vývoji.

## 1. Jak používat aplikaci

Aplikace se skládá ze dvou hlavních částí: objednávky pizzy a jednoduché hry.
### A. Objednávka Pizzy (Hlavní obrazovka)
Po spuštění aplikace se zobrazí obrazovka pro objednání pizzy.
### Výběr pizzy:
- Pomocí kulatých tlačítek (RadioButtons) si vyberte jednu z nabízených pizz (Salami, Hawai, Margherita).
- Po výběru se (pokud jste přidali obrázky do projektu) zobrazí náhled pizzy.
### Extra přísady:
- Pomocí zaškrtávacích políček (CheckBoxes) můžete k pizze přidat extra sýr nebo olivy.
- Odeslání objednávky:•Stiskněte tlačítko "Objednat".
- V dolní části obrazovky se v sekci "Souhrn objednávky" vypíše vaše volba.•Zobrazí se krátké potvrzení "Objednávka přijata!" (Toast).
- Ve spodní části obrazovky se objeví lišta s poděkováním (Snackbar).
### Spuštění hry:
- Stisknutím tlačítka "Hrát hru" se přesunete na druhou obrazovku s hrou "Hádej číslo".

## B. Hra "Hádej číslo"
- Cílem je uhodnout náhodně vygenerované číslo od 1 do 10.
- Do textového pole zadejte svůj tip.•Stiskněte tlačítko "Hádej".
- Aplikace vám pomocí Toast zprávy oznámí, zda jste se trefili ("Správně!") nebo ne ("Vedle!").
- Pokud uhodnete správně, hra automaticky vygeneruje nové číslo pro další kolo.
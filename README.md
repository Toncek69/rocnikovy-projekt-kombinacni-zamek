# Ročníkový projekt: 4-bitový hardwarový kombinační zámek s 5V LED indikací

## 1. Zadání a cíl práce
Cílem tohoto ročníkového projektu bylo navrhnout, sestrojit a v praxi ověřit funkční mechanický kombinační zámek bez použití mikroprocesorů nebo programování. Celé zařízení funguje čistě na hardwarovém principu sériového řazení spínacích kontaktů a při zadání správné kombinace rozsvítí 5V LED pásek napájený z běžného USB zdroje (např. powerbanky nebo 5V adaptéru).

Důraz byl kladen především na:
* promyšlené mechanické uspořádání ovládacích prvků na čelním panelu,
* čisté a mechanicky pevné pájené spoje,
* důslednou izolaci všech živých částí proti zkratu,
* průběžnou kontrolu a proměřování obvodu multimetrem během stavby.

---

## 2. Princip funkce a odemykací kombinace

### Elektrické zapojení
Celý obvod je napájen bezpečným stejnosměrným napětím **5 V DC** z USB kabelu (červený vodič `+5V`, černý vodič `GND`). Kladná větev `+5V` prochází postupně přes všechny čtyři kolébkové spínače zapojené **v sérii** a teprve z výstupu posledního spínače pokračuje na kladný pól (`+`) 5V LED pásku. Záporný pól (`-`) LED pásku je spojen přímo se zemí (`GND`) USB kabelu.

Z hlediska číslicové techniky obvod realizuje logickou funkci **AND** (součin) se čtyřmi vstupy – proud začne obvodem procházet a LED pásek se rozsvítí pouze ve chvíli, kdy jsou **všechny čtyři spínače současně v sepnutém stavu (`I`)**.

### Mechanické kódování zámku
Aby nebylo na první pohled zřejmé, že stačí všechny vypínače přepnout stejným směrem, jsou oba krajní spínače (1. a 4.) v čelním panelu mechanicky otočeny o 180° oproti prostředním spínačům (2. a 3.):
* **1. spínač (vlevo):** otočený (`O` nahoře, `I` dole) → pro sepnutí se přepíná **dolů**
* **2. spínač:** standardní (`I` nahoře, `O` dole) → pro sepnutí se přepíná **nahoru**
* **3. spínač:** standardní (`I` nahoře, `O` dole) → pro sepnutí se přepíná **nahoru**
* **4. spínač (vpravo):** otočený (`O` nahoře, `I` dole) → pro sepnutí se přepíná **dolů**

Správný odemykací kód je tedy **Dolů – Nahoru – Nahoru – Dolů**. Při čtyřech dvoupolohových spínačích existuje celkem **2⁴ = 16** různých kombinací, z nichž obvod uzavře pouze tato jediná.

| Pozice spínače | Fyzická orientace v panelu | Poloha pro sepnutí (`I`) | Logický stav |
| :--- | :--- | :--- | :--- |
| **1. spínač (vlevo)** | Otočený o 180° (`O` nahoře) | **Dolů** | `1` (sepnutý kontakt) |
| **2. spínač** | Základní (`I` nahoře) | **Nahoru** | `1` (sepnutý kontakt) |
| **3. spínač** | Základní (`I` nahoře) | **Nahoru** | `1` (sepnutý kontakt) |
| **4. spínač (vpravo)** | Otočený o 180° (`O` nahoře) | **Dolů** | `1` (sepnutý kontakt) |

---

## 3. Použité součástky a materiál
* **4× kolébkový spínač (SPST):** dvoupolohový panelový spínač se značením poloh `I / O`.
* **5V LED pásek (úsek se 3 SMD diodami):** obsahuje integrované předřadné rezistory (`151`, tj. 150 Ω), takže jej lze připojit přímo na 5 V DC bez externího rezistoru.
* **Napájecí kabel s konektorem USB-A:** využity napájecí žíly `+5V` (červená) a `GND` (černá).
* **Propojovací lankové vodiče (licny):** pro sériové propojení kontaktů spínačů.
* **Smršťovací bužírky (různé průměry):** pro elektrickou izolaci kontaktů a mechanické zpevnění pájených spojů.
* **Krabička (šasi prototypu):** slouží jako nosný čelní panel a kryt vnitřní kabeláže.

---

## 4. Postup stavby a fotodokumentace

### 4.1 Základní návrh a výběr spínačů
Na začátku stavby byl ověřen základní koncept zámku se čtyřmi samostatnými kolébkovými spínači, které tvoří čtyři nezávislé mechanické bity odemykací kombinace.

![Čtyři kolébkové spínače před montáží](IMG_8597.jpeg)

### 4.2 Mechanické osazení čelního panelu
Do čelního panelu krabičky byly vyřezány čtyři přesné otvory v jedné ose a spínače do nich byly pevně zacvaknuty. Už při osazování bylo nutné hlídat správné pootočení krajních spínačů, aby odpovídalo navrženému kódu.

![Osazení čtyř spínačů do čelního panelu krabičky](IMG_8604.jpeg)

### 4.3 Příprava a pocínování propojovacích vodičů
Pro propojení spínačů byly nastříhány krátké propojovací můstky. Jejich konce byly odizolovány, stočeny a předem pocínovány, aby se při pájení nerozplétaly jednotlivé drátky licny a vznikl spolehlivý vodivý spoj.

![Odizolovaný a pocínovaný propojovací vodič](IMG_8599.jpeg)

### 4.4 Sériové pájení spínačů a odhalení vadného kusu
Připravené vodiče byly postupně připájeny na vývody spínačů do série a každý spoj byl ihned zaizolován smršťovací bužírkou. Během průběžné kontroly obvodu multimetrem (test průchodnosti / propípání) bylo zjištěno, že druhý spínač zleva nespíná ani po přepnutí do polohy `I`.

![Průběžné pájení a izolace spínačů během proměřování obvodu](IMG_8601.jpeg)

Vadný spínač byl proto z panelu vyjmut, nahrazen bezvadným kusem a obvod byl znovu proměřen. Po ověření správného spínání všech čtyř prvků bylo sériové propojení spínačů dokončeno.

![Kompletní sériové propojení všech čtyř funkčních spínačů](IMG_8603.jpeg)

### 4.5 Příprava LED pásku a jeho montáž na čelní panel
Z 5V LED pásku byl oddělen třídiodový segment. Na jeho měděné plošky (`+` a `-`) byly připájeny přívodní vodiče (červený pro `+5V`, černý pro `GND`) a celý začátek pásku byl stažen smršťovací bužírkou, aby se pájené spoje při manipulaci neutrhly.

![Třídiodový úsek 5V LED pásku před připájením vodičů](IMG_8606.jpeg)
![5V LED pásek s připájenými vodiči a ochrannou bužírkou](IMG_8609.jpeg)

Hotový LED pásek byl poté nalepen z vnější strany čelního panelu přímo pod řadu spínačů a jeho přívodní vodiče byly protaženy otvorem dovnitř krabičky.

![Nalepení 5V LED pásku na čelní panel a protažení vodičů dovnitř krabičky](IMG_8620.jpeg)

### 4.6 Úprava USB napájení a finální zapojení obvodu
Napájecí USB kabel byl zkrácen, odizolován a konce napájecích vodičů (`+5V` a `GND`) byly pocínovány. Následně byl kabel protažen do krabičky a připojen ke zbytku obvodu:
* červený vodič `+5V` z USB kabelu na vstup prvního spínače,
* výstup ze čtvrtého spínače na červený vodič `+` od LED pásku,
* černé vodiče `GND` (od USB kabelu a LED pásku) spojeny k sobě a zaizolovány modrou smršťovací bužírkou.

![Upravený napájecí USB kabel s pocínovanými konci](IMG_8610.jpeg)
![Finální vnitřní zapojení celého kombinačního zámku](IMG_8611.jpeg)

### 4.7 Video ukázka funkčního zámku
* **Odkaz na video z testování (napájení z powerbanky):** *(Bude doplněno po natočení finální ukázky)*

---

## 5. Kontrola, měření a řešené problémy
* **Odhalení vadného spínače multimetrem:** Největším přínosem průběžného měření bylo včasné odhalení vadného kusu na druhé pozici ještě před uzavřením celého obvodu. Kontrola propípáním ušetřila pozdější rozebírání hotové kabeláže.
* **Ochrana proti zkratu a mechanickému namáhání:** Vzhledem k tomu, že jsou vývody spínačů uvnitř krabičky blízko sebe a na LED pásku jsou malé pájecí plošky, byly všechny spoje zakryty smršťovacími bužírkami. Bužírky zároveň zpevňují přechod mezi pevným pájeným spojem a ohebným lankovým vodičem.

---

## 6. Závěr a zdroje
Výsledkem stavby je funkční hardwarový kombinační zámek napájený bezpečným napětím 5 V DC, který rozsvítí LED pásek pouze při nastavení správné kombinace přepínačů. Při realizaci se v praxi potvrdilo, jak důležité je předběžné pocínování vodičů, důsledná izolace spojů smršťovací bužírkou a průběžná kontrola obvodu multimetrem ještě před jeho uzavřením.

### Použité zdroje a poděkování
* **Zapojení a funkce spínačů v sérii:** Učivo předmětu Základy elektrotechniky a Číslicová technika (sériové řazení spínacích prvků, logická funkce AND).
* **Standard napájení USB 2.0:** Specifikace barevného značení napájecích vodičů VBUS (`+5V` červená) a `GND` (černá).
* **Poděkování:** Děkuji AI asistentovi (Google Gemini) za konzultace při návrhu zapojení, postupu diagnostiky obvodu multimetrem a struktuře technické dokumentace.

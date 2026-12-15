# Ročníkový projekt: 4-bitový hardwarový kombinační zámek s 5V LED indikací

## 1. Cíl projektu
Cílem ročníkového projektu je návrh, konstrukce a ověření funkčního mechanického kombinačního zámku realizovaného pomocí sériového zapojení čtyř kolébkových spínačů, který ovládá 5V LED pásek napájený z USB zdroje.

---

## 2. Princip zapojení a odemykací kód
Obvod tvoří uzavřenou sériovou smyčku napájenou bezpečným stejnosměrným napětím **5 V DC** z USB kabelu (červený vodič `+5V`, černý vodič `GND`). Všechny čtyři kolébkové spínače jsou zapojeny v sérii v kladné větvi před 5V LED páskem (logická funkce **AND**).

Aby zařízení fungovalo jako kombinační zámek, jsou krajní spínače (1. a 4.) v čelním panelu mechanicky otočeny o 180° oproti vnitřním spínačům (2. a 3.). K uzavření obvodu a rozsvícení LED pásku dojde pouze tehdy, jsou-li všechny spínače současně v poloze `I` (sepnutý stav), čemuž vizuálně odpovídá kombinace **Dolů – Nahoru – Nahoru – Dolů**.

| Pořadí spínače | Orientace v panelu | Poloha pro sepnutí (`I`) | Logický stav |
| :--- | :--- | :--- | :--- |
| 1. spínač (vlevo) | Otočený (`O` nahoře) | **Dolů** | `1` (sepnutý) |
| 2. spínač | Standardní (`I` nahoře) | **Nahoru** | `1` (sepnutý) |
| 3. spínač | Standardní (`I` nahoře) | **Nahoru** | `1` (sepnutý) |
| 4. spínač (vpravo) | Otočený (`O` nahoře) | **Dolů** | `1` (sepnutý) |

*(Celkový počet možných kombinací je $2^4 = 16$, přičemž pouze 1 kombinace obvod uzavře.)*

---

## 3. Postup stavby a fotodokumentace

### 1. Příprava součástek a mechanická montáž panelu
Pro stavbu byly použity dvoupólové kolébkové spínače, třídiodový úsek 5V LED pásku s integrovanými předřadnými rezistory a napájecí USB kabel. Spínače byly osazeny do výřezů v čelním panelu krabičky.

![Kolébkové spínače před montáží](1_spinace.jpeg)
![Osazení spínačů do čelního panelu](2_panel.jpeg)

### 2. Příprava propojovacích můstků a sériové zapojení spínačů
Propojovací vodiče byly odizolovány, stočeny a pocínovány. Následně byly spínače ze zadní strany propojeny do série a každý pájený vývod byl samostatně zaizolován smršťovací bužírkou.

![Pocínovaný propojovací vodič](3_vodice.jpeg)
![Sériové propojení spínačů a izolace bužírkami](4_serie_spinacu.jpeg)

### 3. Příprava LED pásku, USB kabelu a kompletace obvodu
K měděným ploškám (`+5V` a `GND`) na 5V LED pásku byly připájeny přívodní vodiče a spoj byl zpevněn i zaizolován smršťovací bužírkou. Po úpravě napájecího USB kabelu byl celý obvod uvnitř krabičky propojen do uzavřené smyčky.

![5V LED pásek před připájením](5_led_pasek.jpeg)
![LED pásek zaizolovaný smršťovací bužírkou](6_led_izolace.jpeg)
![Upravený napájecí USB kabel](7_usb_kabel.jpeg)
![Kompletní vnitřní zapojení celého obvodu](8_komplet_vnitrek.jpeg)

### 4. Video ukázka funkčnosti
* **Video z testování prototypu:** *(Odkaz bude doplněn po natočení finálního videa s powerbankou)*

---

## 4. Řešené technické problémy během stavby
* **Kontrola vodivosti a výměna vadného spínače:** Při výstupní kontrole obvodu multimetrem (test vodivosti) bylo zjištěno, že jeden ze spínačů nespíná ani po přepnutí kolébky. Vadný kus byl odhalen proměřením a vyměněn za nový.

![Původní vadný spínač zjištěný při proměřování obvodu](vadny_spinac.jpeg)

* **Zajištění mechanické pevnosti a izolace spojů:** Vodiče byly před zapájením provlečeny otvory ve vývodech spínačů a všechny spoje uvnitř krabičky i na začátku LED pásku byly zakryty smršťovacími bužírkami.

---

## 5. Zdroje, citace a poděkování
* **Teoretické podklady (sériové zapojení spínačů a Booleova logika):** Učebnice základů elektrotechniky a digitální techniky – realizace logické funkce AND pomocí mechanických kontaktů.
* **Standard zapojení USB napájení (5 V DC):** Specifikace USB 2.0 (barevné značení napájecích vodičů VBUS `+5V` červená, `GND` černá).
* **Poděkování:** Děkuji AI asistentovi (Google Gemini) za konzultaci při návrhu zapojení, postupu proměření obvodu multimetrem a struktuře technické dokumentace.

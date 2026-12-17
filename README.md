## Ročnikovy_projekt
## Fotbalový displej - Raspberry Pi Pico 2 W s WiFi

**Autor:** Maxmilian Čančara  
**Školní rok:** 2026/2027   

## 1. Cíl projektu / Zadání

Cílem projektu je vytvořit přenosné zařízení pro zobrazování výsledků fotbalových zápasů na LCD displeji pomocí Raspberry Pi Pico 2 W. Zařízení využívá integrovanou WiFi pro připojení k internetu a zobrazí názvy týmů, aktuální skóre, součet gólů a nejvyšší počet gólů. Hardware je osazen v 3D tištěné krabičce.

## 2. Současný stav projektu

K 17.12 2027 je dokončen hardware, funkční inicializace LCD displeje a připojení k WiFi síti. Zařízení se úspěšně připojí k AP a vypíše IP adresu na displej. Zobrazuje testovací fotbalový zápas. 

### **Fotodokumentace**
![Raspberry Pi Pico 2W s LCD 1.8 v krabičce](Image.jpg)
![Displej s IP adresou](Image-2.jpg)
![Zobrazení zápasu](Image-3.jpg)

### **Video ukázka**
Prozatím nemam hotové.
**Odkaz na video:**
Prozatím nemam hotové.

### **Blokové schéma** 
[ WiFi Router ] <-- WiFi --> [ Raspberry Pi Pico 2 W ] --> [ 1.8" LCD ST7735 ]

                                     |

                                     --> [USB - C napájeni]


### **Schéma zapojení**

| Pico 2 W Pin | LCD Pin | Funkce |

| --- | --- | --- |

| GP8 | DC | Data/Command |

| GP9 | CS | Chip Select |

| GP10 | SCK | SPI Clock |

| GP11 | MOSI | SPI Data |

| GP12 | RST | Reset |

| GP13 | BL | Podsvícení PWM |

| 3V3 | VCC | Napájení 3.3V |

| GND | GND | Zem |

### **Současná podoba programu**

Zdrojové kódy jsou ve složce `/src/`. Hlavní soubor `/src/main.py` obsahuje inicializaci LCD, připojení k WiFi a vykreslení zápasu.

### **Postup výroby hardwaru**

1. **Pájení pinů:** K Raspberry Pi Pico 2 W byly připájeny 2x20 pinové lišty pro možnost zasunutí do patice LCD modulu. Použita mikropájka a cín. Následně jsem dal piny do display.


### **Zjištěné problémy a náklady**

| Problém | Popis | Řešení / Stav | Cena komponenty |

| --- | --- | --- | --- |

| Pájení pinů | Pico 2 W se prodává bez pinů, nutnost ručního pájení | Piny úspěšně připájeny. Riziko poškození při přehřátí. | Pinové lišty: ~15 Kč |

| Barevný model RGB/BGR | Barvy RED a BLUE byly prohozené | Prohozeny hex hodnoty. Vyřešeno. | LCD 1.8" ST7735: ~180 Kč |

| WiFi připojení | První připojení trvá 5-8s | Přidán stavový text a timeout. | Pico 2 W: ~220 Kč |


**Celkové náklady na hardware: ~415 Kč**

## 3. Tým

Projekt zpracovávám samostatně ,ale Radim se se spolužákem který ma stejný projekt. 

## 4. Použité zdroje a citace

Všechny externí zdroje jsou citovány dle normy ČSN ISO 690.

 
https://www.youtube.com/watch?v=_ouzuI_ZPLs




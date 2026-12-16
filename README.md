## Ročnikovy_projekt
## Fotbalový displej - Raspberry Pi Pico 2 W s WiFi

**Autor:** Maxmilian Čančara  
**Školní rok:** 2026/2027   

## 1. Cíl projektu / Zadání

Cílem projektu je vytvořit přenosné zařízení pro zobrazování výsledků fotbalových zápasů na LCD displeji pomocí Raspberry Pi Pico 2 W. Zařízení využívá integrovanou WiFi pro připojení k internetu a zobrazí názvy týmů, aktuální skóre, součet gólů a nejvyšší počet gólů. Hardware je osazen v 3D tištěné krabičce.

## 2. Současný stav projektu

K 17.12 2027 je dokončen hardware, funkční inicializace LCD displeje a připojení k WiFi síti. Zařízení se úspěšně připojí k AP a vypíše IP adresu na displej. Zobrazuje testovací fotbalový zápas.K Raspberry Pi Pico 2 W jsem také úspěšně připíjel piny ve škole. 

### **Fotodokumentace**
![Raspberry Pi Pico 2W s LCD 1.8 v krabičce](./docs/img/pico_lcd_krabicka.jpg)
![Displej s IP adresou](./docs/img/wifi_ip.jpg)
![Zobrazení zápasu](./docs/img/zapas.jpg)

### **Video ukázka**
**Odkaz na video:**
Prozatím nemam hotové.

### **Blokové schéma** 
[ WiFi Router ] <-- WiFi --> [ Raspberry Pi Pico 2 W ] --> [ 1.8" LCD ST7735 ]

                                     |

                                     --> [USB - C napájeni]



## Ročnikovy_projekt
## Fotbalový displej - Raspberry Pi Pico 2 W s WiFi

**Autor:** Maxmilian Čančara  
**Školní rok:** 2026/2027   

## 1. Cíl projektu / Zadání

Cílem projektu je vytvořit přenosné zařízení pro zobrazování výsledků fotbalových zápasů na LCD displeji pomocí Raspberry Pi Pico 2 W. Zařízení využívá integrovanou WiFi pro připojení k internetu a zobrazí zkrácené názvy týmů, aktuální skóre. 

## 2. Současný stav projektu

K 18.12 2027 mám dokončen hardware, funkční LCD displej a připojení k WiFi síti. Zařízení se úspěšně připojí k AP a vypíše IP adresu na displej. Zobrazuje tabulky fotbalových zápasů.Po každých 30 sekundách se displej přepne na jinou ligu a ukáže její tabulku. 

### **Fotodokumentace**
![Raspberry Pi Pico 2W s LCD 1.8 v krabičce](Image.jpg)
![Displej s IP adresou](Image-2.jpg)
![Zobrazení zápasu](Image-3.jpg)


### **Blokové schéma** 
[ WiFi Router ] <-- WiFi --> [ Raspberry Pi Pico 2 W ] --> [ 1.8" LCD ST7735 ]

                                     |

                                     --> [USB - C napájeni]



### **Postup výroby hardwaru**

1. **Pájení pinů:** K Raspberry Pi Pico 2 W byly připájeny 2x20 pinové lišty pro možnost zasunutí do  LCD displeje. Použita mikropájka a cín. Následně jsem dal piny do displeje.


### **Náklady**

| Kabel USB-C to Micro USB: ~90 Kč |

| LCD 1.8" ST7735: ~310 Kč |

| Rasberry Pi Pico 2 W: ~80 Kč |


**Celkové náklady na hardware: ~480 Kč**
 
### **Problémy a jejich řešení**
Jediný problem co nastal je že se PLC displej vypne pokaždé když ho vytáhnu ze zdroje.Tím pádem bych chtěl koupit nějaký malí zdroj 
například powerbanku a udělat trochu větší krabičku do které by se oboje vešlo.

## **Do budoucna**
1. Koupit powerbanku a udělat krabičku do které by se vešel zdroj i s Pico 2 W a LCD displejem
2. Přidat do tabulky loga týmů

### **Použité zdroje a citace**

 Všechny externí zdroje jsou citovány dle normy ČSN ISO 690.

 #### **Hardware a dokumentace**

 1. WAVESHARE. *Pico-LCD-1.8* [online]. 2023 [cit. 2026-12-18]. Dostupné z: https://www.waveshare.com/

 #### **Software a API**  

 2. FOOTBALL-DATA.ORG. *Football Data API Documentation - Quickstart* [online]. 2024 [cit. 2026-12-18]. Dostupné z: https://www.football-data.org/documentation/quickstart

 #### **AI nástroje**  

 3. META. *Meta AI* [online]. 2026 [cit. 2026-12-18]. Dostupné z: https://www.meta.ai

 4. OPENAI. *ChatGPT* [online]. 2024 [cit. 2026-12-18]. Dostupné z: https://chatgpt.com/

 #### **Video návody**  

 5. TECHTRONIC. *Raspberry Pi Pico W - Getting Started with WiFi* [online]. YouTube, 2023 [cit. 2026-12-18]. Dostupné z: https://www.youtube.com/watch?v=_ouzuI_ZPLs

## **poděkování**
Chtěl bych poděkovat Al chetgpt a meta AI za rady a pomoc s realizaci také bych chtěl poděkovat panu učiteli Jiřímu Vinterovi za pomoc při vybýrání projektu když se nevěděl co za projekt mám udělat a take bych chtěl poděkovat za ukázání ,jak se připájí Rasberry Pi Pico 2 w k pinům 

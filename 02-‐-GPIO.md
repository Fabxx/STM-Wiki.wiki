# Introduzione

GPIO sta per **General Purpose Input/Output**. Sono dei pin dedicati a operazioni generiche di inserimento o ricezione dati e possono essere configurati
tramite appositi registri. I pin sono **3.3v** o **5V** tolleranti. Possono operare ad entrambi i voltaggi.

- Se colleghiamo la scheda tramite USB-C, si accenderà un led rosso su **PWR** che indicherà un'alimentazione attuale di **3.3V**
- Se colleghiamo la scheda con un alimentatore esterno da **5V** il led **PWR** si accenderà verde.

<img src="https://github.com/Fabxx/STM-Wiki/blob/main/Introduction/assets/GPIO/PWR.jpg?raw=true" alt="PWR" width="600" height="600"/>


I pin GPIO dispongono di: 

- 11 porte GPIO, ciascuna contenente i registri di configurazione per i PIN. sull'STM32F407G-DISC1 ci sono 11 porte GPIO, dalla A alla K.

- 16 pin per porta, 0-15.

- Comunicano tramite il bus **AHB1**, vedi sezione **2.3 MEMORY MAP** del **reference manual**

Per poter configurare i registri GPIO e di conseguenza i PIN, dobbiamo prima attivare il **clock** interno, poiché nel caso della nostra scheda, non ha un'attivazione interna di default.


## Configurazione Clock

Qui abbiamo bisogno del **Reset Clock Control Register** (RCC), un registro dedicato alle configurazioni del clock per i vari componenti.




## Configurazione pin


## Configurazione registri
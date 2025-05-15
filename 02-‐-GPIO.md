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


## Prassi da seguire per mappare la memoria

- Individua l'indirizzo di memoria base del **BUS** su cui si trovano i registri

- Mappa l'indirizzo di memoria base del BUS

- Mappa la memoria dei **registri** ai loro rispettivi offset

- Scrivi le **operazioni** per operare sui registri



## Configurazione Clock

Qui abbiamo bisogno del **Reset Clock Control Register** (RCC), un registro dedicato alle configurazioni del clock per i vari componenti.

il registro è mappato sul BUS **AHB1**, perciò nel nostro file header definiremo la memoria come segue:

```c
#define AHB1_BASE 0x40020000U

#define RCC (AHB1_BASE + 0x3800)
```

Osserva la **Memory Map** nel reference manual, il blocco di indirizzi è il seguente:

<img src="https://github.com/Fabxx/STM-Wiki/blob/main/Introduction/assets/GPIO/AHB1.png?raw=true" alt="AHB1" width="300" height="300"/>

- Il BUS **AHB1** inizia sull'indirizzo di memoria della porta GPIO **A**

- I registri RCC che ci servono hanno un offset di **3800** rispetto all'indirizzo base

  - Offset significa il **la distanza tra il punto iniziale e il punto di arrivo**

- La **U** negli indirizzi sta per **unsigned**, gli indirizzi non hanno numeri negativi, ma solo positivi senza segno.


Adesso dobbiamo mappare il registro RCC specifico che ci serve per attivare il clock sul bus AHB1.

Nella sezione **6.RCC Registers** ci servirà il registro **AHB1ENR** per attivare il clock:

<img src="https://github.com/Fabxx/STM-Wiki/blob/main/Introduction/assets/GPIO/AHB1ENR.png?raw=true" alt="AHB1" width="600" height="300"/>

Mappiamolo come segue:

```c
#define AHB1ENR (RCC + 0x30U)
```

Bene, abbiamo i registri essenziali per ora. Adesso dobbiamo creare una **struct** che contenga tutti i registri a 32 bit.

NOTA: L'ordine di scrittura delle variabili deve combaciare esattamente con l'ordine dei registri in base agli offset.

```c
typedef struct {

} RCC_Regs_t;
```


## Configurazione pin


## Configurazione registri
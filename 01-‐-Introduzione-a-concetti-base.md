# Operazioni Bitwise

## Descrizione
Sono operazioni che manipolano a livello di bit i valori. Quando una sequenza numerica è sottoposta ad un operatore bitwise, quest'ultimo viene manipolato in un formato binario.

Esempio:

`int a = 15`

diventa internamente:

`0000 0000 0000 1111`

Il valore binario ha corrispondenza con il valore `esadecimale`.

NOTA: A seconda dell'architettura il numero di `Trailing zeroes` potrebbe variare. In questo esempio la sequenza rappresenta una lunghezza a 32 bit.

I tailing zeroes rappresentano il numero di zeri che vengono accodati al numero principale, per effettuare un allineamento dei valori dall'interno della memoria, per avere settori contigui di dimensioni precise. Vedi [Data Structure Alignment](https://en.wikipedia.org/wiki/Data_structure_alignment)

## Bitwise AND (&)

Dati due set di bit, l’operazione ritorna 1 solo se entrambi i bit sono 1:

- a: `0101`
- b: `0011`

  - a & b = `0001`

E’ una moltiplicazione. In embedded viene usata nei seguenti casi:


- Testare i bit con una bitmask:

- a: 0xF (`1111`)

- b: 0xF (`1111`)

  - a & b = `0xF` tutti i bit sono uguali perciò il numero resta invariato.

Per testare i bit interessati, si scrive una bitmask che corrisponda alla sequenza binaria dei bit da preservare. In questo caso volevamo testare solo i primi 4 bit, quindi abbiamo scritto 0xF, se il test ritorna sempre 0xF allora è andato con successo.


- Pulire uno o più bit specifici con una bitmask negata (bit invertiti). Esempio:

- a: 0xF

- bitmask: ~(0x1)

  - a & ~b = `1111 & 1110` = `1110`


<img src="https://github.com/Fabxx/STM-Wiki/blob/main/Introduction/AND table.png?raw=true" alt="and table" width="500" height="300"/><br>

## Bitwise OR (|)

Dati due set di bit, l’operazione ritorna 1 se almeno un bit è 1:

- a: 0101
- b: 0011

  - a | b =  0111

Viene usata per impostare i bit nei registri a `1`.

<img src="https://github.com/Fabxx/STM-Wiki/blob/main/Introduction/OR table.png?raw=true" alt="or table" width="500" height="300"/><br>

## Bitwise XOR (^)

Dati due set di bit, l’operazione ritorna 1 se entrambi i bit sono diversi:

- a: 0101
- b: 0011

  -a ^ b =  0110

Viene usata per cambiare lo stato di un bit, come un pulsante che mantiene il suo stato quando cliccato.

<img src="https://github.com/Fabxx/STM-Wiki/blob/main/Introduction/XOR table.png?raw=true" alt="xor table" width="500" height="300"/><br>


## Bitwise NOT (~)

Effettua una negazione dei bit, inverendone lo stato.

<img src="https://github.com/Fabxx/STM-Wiki/blob/main/Introduction/NOT table.png?raw=true" alt="not table" width="500" height="300"/><br>


## Bitwise LEFT SHIFT (<<)

Viene usato per spostare i bit di una sequenza binaria, aggiungendo `n` zeri.

- A: `0101`
- B: `2`

  - A << B = `0100`

ha spostato i primi 2 bit a cascata in A partendo da sinistra.

L’operazione può essere combinata con le operazioni bitwise precedenti per effettuare operazioni di toggle, pulizia o settaggio di bit specifici.

Esempio:

- A: `0000`
- B: `0101`

  - A = A | (B << 2) = `0100`

  - `B << 2` ha generato una sequenza binaria di tipo `0100` ovvero `4`. 
  -  `A` ha effettuato l'OR con la sequenza binaria generata dall'altro shift.


<img src="https://github.com/Fabxx/STM-Wiki/blob/main/Introduction/Left-Shift.png?raw=true" alt="LShift" width="600" height="300"/><br>
<img src="https://github.com/Fabxx/STM-Wiki/blob/main/Introduction/Left Shift.png?raw=true" alt="L-Shift" width="200" height="50"/><br>

## Bitwise RIGHT SHIFT (>>)

È un'operazione di `bit extraction`. Spositiamo i bit che ci servono verso il `Least Significant Bit`, per poi preservarlo con una bitmask su AND.

Esempio:

- a = `F1 - 1111 0001`

- b = 4`
  
  - ((a >> b) & 0xF)

Sposto i bit di 4 posizioni partendo da destra verso l'LSB, poi testo quei bit con una bitmask che corrisponda esattamente ai bit da preservare.


Per farla breve, nelle oprazioni di shifting inseriamo dei numeri per spostare i bit a cascata, in modo da impostare, pulire o cambiare i bit interessati.


# Big-Endian vs Little-Endian

- L'architettura `ARM Cortex-M` ha un ordinamento dei bit disposto in questo modo:

  - Il **Byte meno significativo** (LSB) parte da destra
  - Il **Byte più significativo**  (MSB) parte da sinistra.

- Nelle architetture LE come ad esempio `x86-64` o `x86`, l'ordinamento dei byte è l'esatto opposto.

  - Questo influenza le operazioni di **bit shifting**, le operazioni descritte diventano al contrario.

<img src="https://github.com/Fabxx/STM-Wiki/blob/main/Introduction/BE vs LE.png?raw=true" alt="BELE" width="500" height="200"/><br>


NOTA: Non confondere il **numero** del bit con il **valore** contenuto nel bit, i quadrati blu rappresentano il valore, ma a noi interessa la sequenza numerica dei bit.

Tuttavia, durante le operazioni non dobbiamo preoccuparci del valore di per se ma dell'orientamento impostato delle operazioni di shifting.

## Byte Esadecimale vs Byte Decimale

- Un **Byte Hex** è rappresentato da **due** cifre in esadecimale.

  - Una singola cifra **hex** pesa 4 bit, perciò in memoria per rappresentare un byte si accoppiano 2 cifre.
  - Ad esempio per calcolare la lunghezza di un indirizzo la formula è la seguente:
  - **N cifre hex x peso della singola cifra**: 0x11 FF 44 88 sono 8 cifre in hex, ciascuna con un peso di 4 bit, quindi: **8x4 = 32 bit**

- Un byte **decimale** è rappresentato da 1 sola cifra

  - Questo perché una singola cifra pesa già **8 bit**, ovvero 1 byte.
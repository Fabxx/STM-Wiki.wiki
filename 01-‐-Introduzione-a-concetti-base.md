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


## Bitwise OR (|)

Dati due set di bit, l’operazione ritorna 1 se almeno un bit è 1:

- a: 0101
- b: 0011

  - a | b =  0111

Viene usata per impostare i bit nei registri a `1`.



## Bitwise XOR (^)

Dati due set di bit, l’operazione ritorna 1 se entrambi i bit sono diversi:

- a: 0101
- b: 0011

  -a ^ b =  0110

Viene usata per cambiare lo stato di un bit, come un pulsante che mantiene il suo stato quando cliccato.



## Bitwise LEFT SHIFT (<<)

Viene usato per spostare i bit di una sequenza binaria.

- A: `0101`
- B: `0001`

  - A << B = `1010`

ha spostato di 1 a cascata i bit in A partendo da sinistra, e riempie i bit vuoti con 0. 

L’operazione può essere combinata con le operazioni bitwise precedenti per effettuare operazioni di toggle, pulizia o settaggio di bit specifici.


## Bitwise RIGHT SHIFT (>>)

È un'operazione di `bit extraction`. Spositiamo i bit che ci servono verso il `Least Significant Bit`, per poi preservarlo con una bitmask su AND.

Esempio:

- a = `F1 - 1111 0001`

- b = 4`
  
  - ((a >> b) & 0xF)

In questo caso voglio preservare i bit di F, quindi li sposto verso l'LSB e testo quei bit con una bitmask che corrisponda esattamente ai bit da preservare.


# Big-Endian vs Little-Endian

- L'architettura `ARM Cortex-M` ha un ordinamento dei bit disposto in questo modo:

  - Il **Bit meno significativo** (LSB) parte da destra
  - Il **Bit più significativo**  (MSB) parte da sinistra.

- Nelle architetture LE come ad esempio `x86-64` o `x86`, l'ordinamento dei bit è l'esatto opposto.

  - Questo influenza le operazioni di **bit shifting**, le operazioni descritte diventano al contrario.
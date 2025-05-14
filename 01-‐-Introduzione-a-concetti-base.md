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

a: 0101
b: 0011

a & b = 0001

E’ una moltiplicazione. In embedded viene usata nei seguenti casi:

- Testare i bit con una bitmask:

a: 0xF

bitmask: 0xF

a & b = 0xF 

Per testare i bit interessati, si scrive una bitmask che corrisponda alla sequenza binaria dei bit da preservare. In questo caso volevamo testare solo i primi 4 bit, quindi abbiamo scritto 0xF, se il test ritorna sempre 0xF allora è andato con successo.


2)	Pulire i bit con una bitmask impostata a 0xFFFFFFFF
3)	Pulire un bit specifico con una bitmask negata.

-	BITWISE OR (|)

Dati due set di bit, l’operazione ritorna 1 se almeno un bit è 1:

a: 0101
b: 0011

a | b =  0111

Viene usata per impostare i bit.







-	BITWISE XOR ()

Dati due set di bit, l’operazione ritorna 1 se entrambi i bit sono diversi:

a: 0101
b: 0011

a  b =  0110

Viene usata per cambiare lo stato di un bit, come un toggle.

-	BITWISE LEFT SHIFT (<<)

Viene usato per spostare un bit in una posizione precisa.

A: 0101
B: 1

A << b = 0111

Il numero 1 è stato spostato partendo dall’LSB, i bit vengono spostati a cascata. L’operazione può essere combinata con le operazioni bitwise precedenti per effettuare operazioni di toggle, pulizia o settaggio.

Nota: Nelle architetture Little-Endian, l’operazione equivale al bit extraction, dove si estrae una porzione di bit portandola all’LSB, e estraendola con una bitmask AND che preservi i bit.

Nel caso del big-endian, questo corrisponde al right shift >>


`a << (1 << 2)`

La seconda operazione si traduce nella seguente sequenza binaria. Nota che a seconda della grandezza dell'architettura in bit, il numero di `Trailing zeroes` potrebbe variare, in questo caso è un esempio su architettura  a 32 bit.

`a = 0000 0000 0000 1111` << `(0000 0000 0000 0001 << 0000 0000 0000 0010)`



# Big-Endian vs Little-Endian



# Struttura Registri
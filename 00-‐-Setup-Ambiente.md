# Componenti

- Crea un account STM e installa [STM32CubeIDE](https://www.st.com/en/development-tools/stm32cubeide.html)
  - L'account è necessario per scaricare i driver quando dovremo creare il progetto.

- Installa [ARM GNU Toolchain](https://developer.arm.com/downloads/-/arm-gnu-toolchain-downloads)


# Setup Progetto

- Apri il Cube IDE e vai su `File > new > STM32 Project`

- Seleziona il tab `Board Selector` e in `Commercial part Number` cerca `F407`

- Seleziona la board trovata in basso a sinistra e premi `next`

- Apparirà una finestra con i seguenti campi da riempire:
  
  - Project name
  - Targeted Language: selezionate `C`
  - Targeted binary type: selezionate `Executable`
  - Targeted project type: selezionate `empty`

- Cliccate su Finish e in alto a sinistra apparirà la workspace con il vostro progetto.


# Impostazione FPU (Floating Point Unit)

- Andate su `Project > C/C++ Build > Settings > MCU/MPU Settings`

- Su `Floating-point ABI` selezionate `Software Implementation (-mfloat-abi=soft)`

# Documentazioni

- [Reference Manual STMF407G-DISC1](https://www.st.com/resource/en/reference_manual/dm00031020-stm32f405-415-stm32f407-417-stm32f427-437-and-stm32f429-439-advanced-arm-based-32-bit-mcus-stmicroelectronics.pdf)

- [Datasheet STMF407G-DISC1](https://www.st.com/resource/en/datasheet/dm00037051.pdf)

- [Schemi STMF407G-DISC1](https://www.st.com/resource/en/schematic_pack/mb997-f407vgt6-e01_schematic.pdf)

- [User Manual](https://www.st.com/resource/en/user_manual/um1472-discovery-kit-with-stm32f407vg-mcu-stmicroelectronics.pdf)

- [ElectroDoc](https://electrodoc.it/)
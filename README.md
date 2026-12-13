# DipStick Lite 0.16 IT - IV3OTE

Versione italiana del firmware DipStick Lite
per NanoVNA-H con display da 2,8 pollici.

**Andrea Crevatin - IV3OTE**

## Funzionalità

- Menu e schermate in italiano
- Misurazione ROS e impedenza
- Carta di Smith
- Panoramica delle bande HF
- Test dei cavi coassiali
- Calibrazione guidata
- Selezione metri e piedi
- Schermata informazioni con bandiera italiana

## Compatibilità

Versione sperimentale v06, compilata per
STM32F072 con supporto Smith Chart.

Verificata su NanoVNA-H 3.6.1_SM_ST
con generatore SWC5351.

NON installare su NanoVNA-H4.

## Download e installazione

Consultare la sezione Releases per il firmware
e la guida di aggiornamento Mac e Windows.

Eseguire sempre un backup prima di aggiornare.

## Compilazione

make TARGET=F072 SMITH=1

## Stato del progetto

Interfaccia verificata su un dispositivo reale.
Collaudo completo delle misurazioni ancora in corso.
Versione indipendente, non ufficiale.

## Riconoscimenti

- Dude Tested and Friends
- DiSlord - NanoVNA-D
- edy555 - NanoVNA originale

Progetto originale:
https://github.com/HamRadioDude/NanoVNA-DipStick

Licenza GPL-3.0.

[Documentazione originale in inglese](README-EN.md)

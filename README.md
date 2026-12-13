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


## Schermate della versione italiana

Fotografie reali del NanoVNA-H con firmware DipStick Lite 0.16 IT - IV3OTE.

| Menu principale | Taratura | Grafico ROS |
|---|---|---|
| ![Menu](doc/it/menu.jpg) | ![Taratura](doc/it/taratura.jpg) | ![ROS](doc/it/ros.jpg) |

| Carta Smith | Panoramica HF | Test cavo |
|---|---|---|
| ![Smith](doc/it/smith.jpg) | ![HF](doc/it/hf.jpg) | ![Cavo](doc/it/cavo.jpg) |

| Test coassiale | Impostazioni | Informazioni |
|---|---|---|
| ![Coassiale](doc/it/coassiale.jpg) | ![Impostazioni](doc/it/impostazioni.jpg) | ![Informazioni](doc/it/informazioni.jpg) |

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

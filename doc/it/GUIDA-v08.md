# DipStick Lite 0.16 IT – IV3OTE v08
## Guida all'aggiornamento e alle misure

Versione italiana di Andrea Crevatin – IV3OTE. Firmware per NanoVNA-H da 2,8 pollici con STM32F072 e 128 KiB di Flash, compilato con Carta Smith e profilo RAM_LITE. Non installare su H4, NanoVNA-F, V2 o altri modelli.

Progetto: https://github.com/iv3ote/NanoVNA-DipStick-IT  
Download: https://github.com/iv3ote/NanoVNA-DipStick-IT/releases

## 1. Novità

- Menu e istruzioni in italiano, ROS, metri/piedi, riconoscimenti agli autori.
- Test componenti (R, L, C equivalenti in serie e Q stimato) su PORT 1.
- Profilo a RAM ridotta: buffer grafico da 4096 a 2048 byte; nella build di collaudo, 3480 byte liberi di RAM (stima statica) e 10994 byte liberi nell'area firmware da 96 KiB.
- Carta Smith, test antenna, taratura, grafico ROS, panoramica HF, test cavo, test coassiale e calibrazione guidata.

La schermata RLC è stata provata sul NanoVNA reale; i calcoli osservati con un'antenna risultano coerenti. La precisione assoluta su componenti campione e la stabilità prolungata non sono ancora caratterizzate. Installazione Windows documentata ma non testata direttamente da IV3OTE. SD, S21 dedicato, generatore RF autonomo e visualizzazione orizzontale non sono inclusi.

## 2. Prima dell'aggiornamento

Caricare la batteria, scollegare gli accessori RF e collegare il NanoVNA al computer mediante un cavo USB dati. Scaricare dagli Assets della release il file `DipStick-Lite-0.16-IT-IV3OTE-v08.bin` e il file SHA-256 corrispondente. Non usare il file per un modello differente. Conservare un backup completo e verificato del proprio strumento: contiene anche dati di calibrazione e configurazione.

Entrare in DFU da **Impostazioni > Firmware**, confermando due volte. Lo schermo può diventare nero. Se si proviene da un firmware diverso, seguire la procedura DFU specifica del proprio apparecchio.

## 3. macOS

Installare dfu-util, se non presente, tramite Homebrew (https://brew.sh/):

```sh
brew install dfu-util
```

Per esempio, copiare il firmware e il file .sha256 in Download e aprire Terminale:

```sh
cd ~/Downloads
dfu-util -l
```

Verificare il dispositivo STM32 DFU 0483:df11, alt=0 Internal Flash, indirizzo 0x08000000, 64 pagine di 2 KiB. Se il modello o la mappa non corrispondono, fermarsi. Non usare alt=1 (Option Bytes).

Backup (scegliere un nome nuovo; la seconda lettura è un controllo indipendente):

```sh
B="backup-NanoVNA-$(date +%Y%m%d-%H%M%S)"
dfu-util -d 0483:df11 -a 0 -s 0x08000000:131072 -U "$B.bin"
dfu-util -d 0483:df11 -a 0 -s 0x08000000:131072 -U "$B-verifica.bin"
wc -c "$B.bin" "$B-verifica.bin"
cmp "$B.bin" "$B-verifica.bin" && echo "Backup identici"
shasum -a 256 "$B.bin"
shasum -a 256 -c DipStick-Lite-0.16-IT-IV3OTE-v08.bin.sha256
```

Entrambe le letture devono riuscire, essere di 131072 byte e coincidere. Il checksum del firmware deve risultare OK. Altrimenti non proseguire.

Programmazione:

```sh
dfu-util -d 0483:df11 -a 0 -s 0x08000000:leave -D DipStick-Lite-0.16-IT-IV3OTE-v08.bin
```

Attendere la conferma di scrittura riuscita. Non interrompere alimentazione o USB durante l'operazione.

## 4. Windows

Scaricare dfu-util dal sito ufficiale https://dfu-util.sourceforge.net/releases/ ed estrarre il pacchetto con le DLL. Copiare firmware e checksum nella cartella dell'eseguibile. Aprire PowerShell in quella cartella.

```powershell
.\dfu-util.exe -l
```

Se non compare il dispositivo, e solo se necessario, usare Zadig (https://zadig.akeo.ie/): Options > List All Devices, selezionare STM32 BOOTLOADER (0483:DF11) e installare WinUSB. Non modificare altri driver. Verificare nuovamente modello e mappa Flash come per macOS.

```powershell
$b = "backup-NanoVNA-" + (Get-Date -Format yyyyMMdd-HHmmss)
.\dfu-util.exe -d 0483:df11 -a 0 -s 0x08000000:131072 -U "$b.bin"
.\dfu-util.exe -d 0483:df11 -a 0 -s 0x08000000:131072 -U "$b-verifica.bin"
(Get-Item "$b.bin").Length
(Get-Item "$b-verifica.bin").Length
Get-FileHash "$b.bin" -Algorithm SHA256
Get-FileHash "$b-verifica.bin" -Algorithm SHA256
Get-FileHash .\DipStick-Lite-0.16-IT-IV3OTE-v08.bin -Algorithm SHA256
Get-Content .\DipStick-Lite-0.16-IT-IV3OTE-v08.bin.sha256
```

I backup devono avere entrambi 131072 byte e lo stesso SHA-256; confrontare anche lo SHA-256 del firmware con quello pubblicato. Solo se tutti i controlli riescono:

```powershell
.\dfu-util.exe -d 0483:df11 -a 0 -s 0x08000000:leave -D .\DipStick-Lite-0.16-IT-IV3OTE-v08.bin
```

Attendere la conferma. Se necessario, riavviare lo strumento dopo la conclusione.

## 5. Calibrazione e precauzioni

PORT 1 / S11 (a destra con le porte in alto) è l'uscita RF e l'ingresso di riflessione. PORT 2 / S21 è l'ingresso di trasmissione; in questa versione non c'è una modalità S21 dedicata. Misurare solo componenti e circuiti passivi, senza alimentazione né trasmettitori connessi; scaricare i condensatori. Rispettare i limiti RF e DC indicati sulla scocca.

Nel menu **Calibrazione**, scegliere la gamma: HF ALL (1,5–31 MHz), VHF/UHF (45–475 MHz), LoRa/33 cm (800–1000 MHz), ADS-B (940–1120 MHz). Premere AVVIA; seguire le istruzioni OPEN, SHORT e LOAD da 50 Ω su PORT 1, usando MISURA per ogni terminatore. Calibrare sullo stesso piano di riferimento della prova, includendo eventuali adattatori. Controllare con il carico 50 Ω: ROS vicino a 1 e reattanza vicino a zero.

Una calibrazione precedente compatibile può rimanere durante l'aggiornamento, ma non è garantito. Verificarla dopo il riavvio e rifarla se necessario. La calibrazione del touchscreen è distinta da quella RF.

## 6. Guida alle funzioni

- **Test antenna:** collegare l'antenna a PORT 1, scegliere la banda con BANDE o BANDA-/BANDA+, impostare la frequenza obiettivo, leggere ROS, minimo e impedenza. Un ROS basso indica buon adattamento, non garantisce rendimento.
- **Taratura:** scegliere la frequenza toccando il valore, modificare PASSO e usare -/+ mentre si regola l'antenna.
- **Grafico ROS:** osservare il minimo di ROS sulla banda; spostare il marcatore e cambiare banda.
- **Carta Smith:** leggere l'impedenza complessa; centro ≈ 50+j0 Ω; metà superiore induttiva, inferiore capacitiva. Il cerchio verde indica ROS 2:1.
- **Panoramica HF:** premere TEST per confrontare le bande HF; è una panoramica, non sostituisce la scansione dettagliata.
- **Test cavo:** selezionare il tipo di cavo (CAVO) e l'unità metri/piedi, lasciare aperta l'estremità lontana, premere MISURA. La lunghezza dipende dal fattore di velocità VF impostato.
- **Test coassiale:** inserire la lunghezza reale se nota per stimare VF; lasciare zero per ometterlo. Seguire le schermate di misura con estremità aperta e in corto; leggere Z0 e VF quando disponibili. Non collegare un corto a circuiti alimentati.
- **Impostazioni:** regione ITU 1 in Italia, orientamento verticale, jog, calibrazione touch e scelta del chip generatore. Sul SeeSii di IV3OTE funziona SWC5351; scegliere secondo la propria revisione hardware.

## 7. Test componenti RLC

Nel menu principale scorrere oltre Calibrazione e aprire **Test componenti**. Collegare un componente passivo singolo tra centro e massa di PORT 1 mediante un adattatore adatto e collegamenti corti. Calibrare nella gamma comprendente la frequenza di prova (e sul piano dell'adattatore). Toccare FREQUENZA, inserire il valore e confermare MHz o kHz. PASSO modifica l'incremento, -/+ cambiano frequenza.

Il firmware misura Z = R + jX e mostra:

- **RESISTIVO**: quando |X| è inferiore a 1 Ω, mostra la R serie.
- **INDUTTIVO**: X positiva, L = X/(2πf).
- **CAPACITIVO**: X negativa, C = 1/(2πf|X|).
- **Q STIMATO**: |X|/R quando R e |X| sono almeno 1 Ω.
- **NON CALIBRATO** o **MISURA INCERTA**: verificare calibrazione, frequenza, collegamenti e carico. Il calcolo rifiuta R negativa, R >1000 Ω, |X| >1000 Ω e valori non finiti.

Esempi teorici per componenti ideali, nell'intervallo HF calibrabile:

| Componente | Frequenza | Risultato atteso | Reattanza |
|---|---:|---:|---:|
| Carico 50 Ω | 10 MHz | 50 Ω | ≈0 Ω |
| Resistenza 100 Ω | 10 MHz | 100 Ω | ≈0 Ω |
| Bobina 1 µH | 10 MHz | 1 µH | +62,83 Ω |
| Condensatore 100 pF | 10 MHz | 100 pF | −159,15 Ω |
| Condensatore 1 nF | 2 MHz | 1 nF | −79,58 Ω |

Scegliere frequenze che rendano la reattanza misurabile e restino lontane dalle auto-risonanze. Ripetere a più frequenze e confrontare con valori noti. Le tolleranze dei componenti e dell'adattatore influenzano il risultato. Non è un LCR meter da laboratorio. Il valore mostrato è un equivalente serie alla frequenza scelta, non identifica necessariamente un componente fisico: anche un'antenna può apparire capacitiva o induttiva.

## 8. Ripristino e verifica finale

Dopo la scrittura controllare Informazioni, touch, menu, carico da 50 Ω, antenna, cavo noto e Test componenti. Verificare nuovamente dopo riavvio. Se si torna alla versione precedente, è possibile riscrivere il backup completo dello stesso strumento mediante DFU (il backup ripristina anche la relativa calibrazione/configurazione):

```sh
dfu-util -d 0483:df11 -a 0 -s 0x08000000:leave -D nome-backup-verificato.bin
```

Su Windows usare .\dfu-util.exe. Mai usare backup di altri esemplari, mass-erase o Option Bytes. In caso di errore conservare i log, non procedere con comandi di sblocco.

## Crediti e sorgenti

Versione italiana: Andrea Crevatin – IV3OTE. Progetto originale Dude Tested and Friends, basato su NanoVNA-D di DiSlord e NanoVNA di edy555. Licenza GPL-3.0 secondo il progetto originale; sorgente e licenze disponibili nel repository e nel tag della release. Originale: https://github.com/HamRadioDude/NanoVNA-DipStick.

Compilazione: `make clean && make -j4 TARGET=F072 SMITH=1 RAM_LITE=1`; controllo: `bash tools/check_lite.sh build/H.elf`.

73 de IV3OTE

# 01 — Architettura di sistema

| Campo | Valore |
| --- | --- |
| Versione | 0.1 |
| Stato | Proposta per revisione |
| Data | 2026-12-12 |
| Autore | Agente automatico `agentlabMic` (Issue #4) |
| Ambito | Postazione esterna: hardware, alimentazione e backup, audio, firmware, servizi e stack mobile |
| Documenti correlati | `AGENTS.md` (costituzione di progetto), `docs/02-requirements.md`, `hardware/bom.md`, `docs/04-protocols-security.md` |

## 1. Scopo

Questo documento fissa l'architettura della **postazione esterna** del citofono
multifunzione e le scelte di piattaforma che la circondano: componenti hardware e
loro interconnessioni, topologia di alimentazione con backup, catena audio con
cancellazione d'eco, organizzazione del firmware, servizi di chiamata e stack
dell'app mobile.

Il documento non ripete i requisiti (R1–R12) né i casi d'uso, che vivono in
`docs/02-requirements.md`, e non sostituisce il dettaglio di protocolli e sicurezza,
che vive in `docs/04-protocols-security.md`. Le decisioni qui prese sono vincolanti
per i documenti successivi salvo una richiesta esplicita dell'operatore.

Il documento è completo rispetto alla convenzione di progetto quando ogni scelta
lasciata aperta è elencata come **questione aperta** (§ 9) e ogni scelta decisa ha
una motivazione e almeno un'alternativa scartata (§ 7, § 8).

### 1.1 Come leggere le decisioni

- `D1…D21` sono le decisioni architetturali, con motivazione e alternative.
- `Q1…Q21` sono le questioni aperte, con l'impatto e il documento che le chiuderà.
- Le scelte già fissate in `AGENTS.md` (ESP32-P4, ESP32-C6, LTE Cat-4, NFC
  ST25R3916B, display 5" MIPI-DSI, audio con AEC nella catena I2S, firmware
  ESP-IDF + LVGL, web React + TypeScript, enclosure parametrica) non vengono
  rimesse in discussione: qui si documenta come sono integrate e si motivano solo
  le scelte ancora libere.

## 2. Contesto e driver architetturali

### 2.1 Driver

| Categoria | Driver | Conseguenza architetturale |
| --- | --- | --- |
| Funzionale | Videochiamata bidirezionale con visitatore e inquilino (R2) | Pipeline media hardware su P4, codec a bassa latenza, AEC full-duplex |
| Funzionale | Apertura serratura da app, portineria e NFC (R3) | Serratura pilotata localmente, comandi autenticati, feedback di stato |
| Funzionale | Messaggio di assenza (R4) | Storage locale cifrato e upload differito |
| Funzionale | Disponibilità, orari, portineria, log (R5, R6, R10) | Servizi autoritativi lato condominio, non sul dispositivo |
| Funzionale | Standby con risveglio su presenza (R7) | Radar di presenza a basso consumo e display con retroilluminazione controllata |
| Funzionale | Web, app mobile, portineria (R8, R9) | Backend unico e API versionata; WebRTC per i client |
| Funzionale | OTA firmato con rollback (R11) | Partizioni A/B su P4 e C6, verifica firma, anti-rollback |
| Ambientale | IP54, IK09, −20 °C…+55 °C, antiappannamento | Enclosure sigillato, gestione termica, heater sul vetro camera |
| Elettrico | Bus condominiale o alimentatore locale, backup | Ingresso 12 V con protezioni, power path e batteria LiFePO4 |
| Normativo | RED, EMC, LVD, EN 50133-1, GDPR | Moduli pre-certificati, log e retention configurabili, nessun dato in chiaro |
| Economico | Impianto condominiale, nessun costo ricorrente obbligatorio | Servizi self-hosted nel condominio; cloud solo per raggiungibilità remota |

### 2.2 Assunzioni

- Il condominio fornisce una rete WiFi (2,4 GHz; il 5 GHz è oggetto di Q16, con
  SSID dedicato) e una rete elettrica con alimentatore 12 V oppure un bus 12 V
  protetto.
- Il nodo servizi (§ 5.5) è una macchina nel locale portineria, alimentata da UPS,
  raggiungibile dai dispositivi sulla LAN condominiale.
- La copertura LTE è presente nella zona della postazione esterna; non è garantita
  la raggiungibilità in ingresso sul modem (NAT dell'operatore): il dispositivo
  apre sempre le connessioni verso l'esterno.
- Non sono richiesti dati personali reali in repository o nei log.

### 2.3 Requisiti non funzionali

| Requisito | Obiettivo | Verifica |
| --- | --- | --- |
| Latenza audio unidirezionale | < 150 ms | Misura con tono e analizzatore |
| Latenza glass-to-glass | < 400 ms | Test con clapperboard su rete nominale |
| Risposta alla selezione | < 2 s fino al 180 Ringing | Log e test end-to-end |
| Avvio a freddo | < 15 s fino a `IDLE` | Test su 100 riavvii |
| Autonomia backup | ≥ 4 h a 20 °C, ≥ 2 h a −20 °C | Test strumentato su batteria carica |
| Consumo standby | < 3 W | Misura con power analyzer |
| Temperatura operativa | −20 °C … +55 °C | Camera climatica |
| Disponibilità del nodo servizi | Riavvio automatico e UPS; nessun singolo punto di guasto sul disco | Test di tolleranza e monitoraggio |

## 3. Architettura hardware

### 3.1 Vista a blocchi

```mermaid
flowchart TB
  subgraph EXT["Postazione esterna — IP54 / IK09"]
    PSU["Ingresso 12 V<br/>bus condominiale o PSU locale"]
    PWR["Scheda alimentazione<br/>power path + backup LiFePO4<br/>5 V · 3,3 V · 1,8 V · 3,8 V · 12 V serratura"]
    P4["ESP32-P4<br/>dual-core RISC-V 400 MHz<br/>768 KB SRAM + 32 MB PSRAM<br/>MIPI · ISP · H.264 · JPEG"]
    C6["ESP32-C6<br/>WiFi 6 · 802.15.4 · BLE 5.3"]
    LTE["SIM7600E-H<br/>LTE Cat-4"]
    NFC["ST25R3916B<br/>NFC 13,56 MHz"]
    DISP["Display 5 pollici<br/>MIPI-DSI 720×1280<br/>touch GT911"]
    CAM["Camera 2 MP<br/>MIPI-CSI + filtro IR-cut<br/>illuminazione IR 850 nm"]
    AUD["Audio front-end<br/>ES7210 + 2 microfoni<br/>ES8311 + NS4150B + altoparlante"]
    RADAR["LD2410C<br/>radar presenza 24 GHz"]
    LOCK["Driver serratura<br/>fail-safe / fail-secure<br/>sense corrente + contatto"]
    SE["ATECC608B<br/>identità e chiavi dispositivo"]
    FLASH["Flash NOR 16 MB<br/>boot + OTA A/B"]
    EMMC["eMMC 8 GB<br/>registrazioni e log cifrati"]
    SENS["Sensori di servizio<br/>accelerometro · temperatura<br/>tamper · RTC"]
  end

  subgraph RETE["Rete"]
    WIFI["WiFi 6 condominiale"]
    MOBILE["Rete mobile LTE"]
    NODO["Nodo servizi condominiale<br/>LAN portineria"]
  end

  PSU --> PWR
  PWR --> P4
  PWR --> C6
  PWR --> LTE
  PWR --> NFC
  PWR --> DISP
  PWR --> CAM
  PWR --> AUD
  PWR --> RADAR
  PWR --> LOCK
  PWR --> SE
  PWR --> FLASH
  PWR --> EMMC
  PWR --> SENS

  P4 <-->|SDIO 4 bit| C6
  P4 -->|MIPI-DSI + I2C touch| DISP
  CAM -->|MIPI-CSI| P4
  AUD <-->|I2S / TDM| P4
  P4 <-->|SPI| NFC
  P4 <-->|USB 2.0 HS| LTE
  P4 <-->|QSPI| FLASH
  P4 <-->|SDMMC| EMMC
  P4 <-->|I2C| SE
  P4 <-->|I2C / GPIO| SENS
  P4 -->|GPIO + PWM| LOCK
  P4 <-->|UART| RADAR

  C6 <-->|WiFi 6| WIFI
  LTE <-->|LTE Cat-4| MOBILE
  WIFI <-->|LAN| NODO
  MOBILE <-->|Internet| NODO
```

Il percorso LTE della postazione passa da internet e dal relay WireGuard prima di
arrivare al nodo; in LAN il salto è diretto via WiFi.

### 3.2 Componenti e interfacce

| Blocco | Scelta | Interfaccia verso P4 | Note |
| --- | --- | --- | --- |
| SoC applicativo | ESP32-P4, 768 KB SRAM, 32 MB PSRAM | — | Display, camera, H.264, audio, USB, storage |
| Radio | ESP32-C6 (modulo con antenna u.FL) | SDIO 4 bit, `esp_hosted` | WiFi 6 2,4 GHz, 802.15.4, BLE 5.3; coesistenza gestita dal C6 |
| WAN | SIM7600E-H (variante europea) | USB 2.0 High Speed | Alimentazione dedicata 3,8 V/2,5 A; antenna principale + diversità |
| NFC | ST25R3916B | SPI + IRQ | Antenna accordata sul frontale, lettura fino a 12 cm |
| Display | 5" 720×1280 MIPI-DSI, vetro antigraffio | MIPI-DSI 2 lane + I2C touch GT911 | Driver retroilluminazione separato, dimming PWM |
| Camera | Sensore 2 MP (SC2336 o equivalente) | MIPI-CSI 2 lane | Filtro IR-cut, IR 850 nm per visione notturna, obiettivo grandangolare |
| Audio | ES7210 (4 canali ADC) + ES8311 (DAC) + NS4150B | I2S/TDM | Due microfoni frontali + riferimento di riproduzione; altoparlante 8 Ω 3 W |
| Presenza | LD2410C, radar 24 GHz | UART | Presenza statica e di movimento, nessuna immagine |
| Serratura | Driver a relè/MOSFET con sense corrente | GPIO + ADC/I2C | Configurabile fail-safe o fail-secure, feedback di stato |
| Identità | ATECC608B | I2C | Chiave privata del certificato dispositivo non estraibile |
| Firmware | Flash NOR 16 MB | QSPI | Boot, partizioni applicative A/B, OTA firmato |
| Storage | eMMC 8 GB (industriale) | SDMMC 4 bit | Registrazioni cifrate AES-GCM, log, buffer OTA |
| Servizio | LIS2DH12, SHT40, PCF85063A, tamper | I2C / GPIO | Rilevamento atti vandalici, diagnostica, orologio |

Il P4 non ha radio: tutto il traffico passa dal C6 via `esp_hosted` (WiFi) o dal
modem via USB (LTE). Il C6 è anche il controllore della coesistenza radio e, se
abilitato, il border router Thread/Matter per l'integrazione domotica prevista tra
le funzioni aggiuntive.

### 3.3 Pipeline video

La camera 2 MP genera frames MIPI-CSI a 1080p; l'ISP del P4 applica correzione
ottica, bilanciamento del bianco, WDR e riduzione del rumore. Il percorso di
chiamata usa 720p30, codifica H.264 hardware sul P4, profilo baseline/main, senza
B-frame, GOP 30, CBR 2,5 Mbit/s, packetization mode 1 per l'interoperabilità
WebRTC. Gli snapshot usano JPEG hardware a 1080p; la registrazione riusa lo stesso
flusso H.264 della chiamata (tee dell'encoder) con Opus, senza un secondo encoder.

L'app mobile riceve il video della postazione esterna. Il video dell'inquilino
verso la postazione è **previsto e attivo per default** (disattivabile per privacy
dall'inquilino): il P4 non ha un decoder H.264 hardware, quindi il flusso
app→esterna usa JPEG/MJPEG a 480p/10 fps su un canale WSS ausiliario autenticato
verso il nodo, decodificato in hardware sul P4. Questa è l'implementazione di R2
(audio e video bidirezionali) ed è la scelta D14; se il requisito impone il video
bidirezionale H.264 pieno, la conseguenza è una revisione del SoC o un transcoder
nel nodo servizi (Q3).

### 3.4 Audio e cancellazione d'eco

La catena audio è composta da:

1. **Due microfoni frontali** in ingresso all'ES7210, campionati a 16 kHz mono,
   più il **segnale di riferimento elettrico** prelevato dal percorso di
   riproduzione.
2. **AEC software sul P4**: cancellazione adattiva dell'eco con il segnale di
   riferimento, più riduzione del rumore, controllo automatico di guadagno e
   rilevamento attività vocale. Il riferimento è lo stesso buffer inviato
   all'ES8311, così il ritardo è deterministico.
3. **Codec**: Opus 16 kHz mono, frame 20 ms, 24 kbit/s VBR, FEC in banda, DTX.
4. **Riproduzione**: ES8311 → NS4150B → altoparlante 8 Ω 3 W, con limitatore di
   picco e protezione termica.

L'AEC software è preferito a un codec con AEC hardware perché il P4 ha cicli
sufficienti per 16 kHz mono e perché la taratura acustica resta nel firmware, senza
dipendere da un DSP chiuso. Il componente è l'AFE di ESP-SR se il supporto per il
P4 è disponibile; in caso contrario si implementa un cancellatore NLMS dedicato.
La scelta è parte della validazione (Q11); il fallback è un codec con AEC
hardware dedicato (Q19).

Il posizionamento meccanico è parte del progetto: distanza microfono/altoparlante
≥ 60 mm come minimo, disaccoppiamento meccanico, gommini antivibrazione e
guarnizione acustica sul vetro; l'obiettivo è un ERLE ≥ 20 dB, da verificare in
prototipo (Q11). Un AEC software non corregge un accoppiamento meccanico sbagliato.

La decisione di progetto «codec I2S con cancellazione d'eco» è rispettata: la
catena resta I2S e l'AEC è parte del percorso audio; cambia solo il luogo di
esecuzione (P4 anziché DSP del codec), per i motivi di D7. Se l'operatore intende
l'AEC *dentro* il codec e non nella catena, serve un'approvazione esplicita prima
del rilascio (Q19).

### 3.5 Presenza, ambiente e atti vandalici

- **LD2410C** rileva presenza statica e movimento. È usato per il risveglio del
  display (R7) e per il conteggio di presenze ai fini diagnostici; non acquisisce
  immagini né audio.
- **LIS2DH12** rileva urti e tentativi di effrazione; genera un evento con snapshot
  e allarme verso il nodo servizi (funzione aggiuntiva, da confermare nei requisiti).
- **SHT40 + NTC** misurano temperatura e umidità interne; sotto 5 °C si attiva la
  pellicola riscaldante trasparente sul vetro della camera (circa 1,5 W) per
  l'antiappannamento. La batteria non viene riscaldata: la carica è inibita sotto
  0 °C (Q4).
- **PCF85063A** mantiene l'ora locale durante i blackout; sincronizzazione NTP
  quando la rete è disponibile.
- **Tamper switch** sul coperchio: apertura non autorizzata = allarme e blocco
  delle funzioni di apertura porta.

### 3.6 Sicurezza hardware

- Secure boot v2 e flash encryption su P4 e C6, con chiavi in eFuse e debug
  disabilitato in produzione.
- ATECC608B custodisce la chiave privata del certificato X.509 del dispositivo e
  il segreto di pairing; il certificato è firmato dalla CA del condominio e usato
  per mTLS verso il nodo servizi.
- Firmware di produzione firmato ECDSA P-256; catena di fiducia verificata a ogni
  boot; anti-rollback dei contatori di sicurezza.
- Antenne LTE e WiFi/BLE separate, con distanza e schermatura per rispettare i
  limiti EMC; connettori SMA sul fondo per l'antenna LTE esterna.
- Nessun segreto in repository, log o interfaccia web; le credenziali di
  provisioning sono monouso e scadono.

## 4. Alimentazione, backup e serratura

### 4.1 Topologia di alimentazione

```mermaid
flowchart LR
  IN["12 V DC<br/>bus condominiale o PSU locale<br/>9–15 V, 3,5 A"]
  PROT["Protezioni<br/>fusibile 4 A, TVS,<br/>inversione polarità, soft-start"]
  CHG["Caricatore power path<br/>2 celle LiFePO4, JEITA<br/>BQ25798 o equivalente"]
  BAT["Batteria LiFePO4 2S1P<br/>6,4 V nominali, 3,0 Ah<br/>BMS + NTC"]
  BB["Buck-boost 5 V / 6 A"]
  R5["Rail 5 V"]
  R33["Buck 3,3 V / 2 A"]
  R18["Buck 1,8 V / 1,5 A"]
  R38["Buck 3,8 V / 2,5 A"]
  R12["Boost 12 V / 1,5 A<br/>con supercondensatore"]
  LTE["SIM7600E-H"]
  LOGIC["P4 · C6 · NFC · display · camera<br/>audio · radar · flash · eMMC"]
  LOCK["Serratura"]
  CTRL["ESP32-P4<br/>telemetria batteria"]

  IN --> PROT
  PROT --> CHG
  CHG <--> BAT
  CHG <-->|I2C| CTRL
  CHG --> BB
  BB --> R5
  R5 --> R33
  R5 --> R18
  R5 --> R38
  R38 --> LTE
  R5 --> LOGIC
  R5 --> R12
  R5 --> CTRL
  R12 --> LOCK
```

La batteria è sempre nel percorso di alimentazione: il caricatore con power path
alimenta il sistema e carica la batteria quando i 12 V sono presenti; in assenza
dei 12 V la batteria mantiene il rail 5 V attraverso il buck-boost. La commutazione
è senza interruzione, senza relay e senza tempi di cambio percepibili.

Scelte di dettaglio:

- **Ingresso 12 V** con fusibile elettronico o PTC 4 A, TVS, protezione inversione a
  MOSFET e limitazione di spunto. Il range 9–15 V copre bus condominiali reali e
  alimentatori lineari; la taglia 3,5 A copre chiamata, serratura, carica e
  riscaldamento con margine.
- **Rail 5 V** derivato da un buck-boost 6 A: la tensione batteria varia tra 5,0 V e
  7,3 V, quindi un buck semplice non basta; il rail alimenta logica, audio, modem
  (tramite buck 3,8 V), boost serratura e riscaldamento.
- **Rail 3,8 V dedicato** al modem: SIM7600 assorbe picchi di 2 A durante la
  trasmissione; il buck è locale al modulo, con 1000 µF di bulk e piazzole corte.
- **Telemetria batteria**: il caricatore è collegato al P4 via I2C (stato di carica,
  corrente, tensione per cella, temperatura); il BMS della batteria è dimensionato
  per i picchi di 5 A del rail 5 V.
- **Rail 12 V per la serratura** generato da boost con supercondensatore, così la
  serratura fail-secure può essere azionata anche in blackout; la configurazione
  fail-safe usa il contatto normalmente chiuso e apre per assenza di alimentazione.
- **Separazione** tra rail rumorosi (LTE, serratura, classe D) e rail analogici
  (codec, microfoni), con ferrite e star ground sul connettore di ingresso.

### 4.2 Bilancio di potenza

| Modalità | Potenza tipica | Picco | Note |
| --- | --- | --- | --- |
| Standby (display off, radar attivo, WiFi associato, LTE in attach) | 2,5 W | 4 W | Il modem resta registrato ma senza contesto dati attivo |
| Riposo con display (animazione, retroilluminazione al 40 %) | 4,5 W | 6 W | Il display è la voce dominante |
| Chiamata video su LTE (display acceso, encoder, audio, modem) | 9 W | 12 W | Picchi LTE durante l'invio video |
| Apertura serratura (0,5–1 s) | — | +12 W | Solo per la durata dell'impulso |
| Riscaldamento vetro camera | +1,5 W | +1,5 W | Solo sotto 5 °C |
| Carica batteria | +5 W | +5 W | Limitata nel tempo e in temperatura |

L'alimentatore da 12 V/3,5 A (42 W) copre il caso peggiore di chiamata, serratura,
carica e riscaldamento (circa 34 W) con un margine del 20 %. La dissipazione
termica nel volume sigillato è il vincolo vero: il modem e il display sono
accoppiati termicamente alla piastra frontale in alluminio, che funge da
dissipatore; la validazione in camera climatica a +55 °C è obbligatoria prima del
rilascio (Q12).

### 4.3 Backup e funzionamento degradato

- Batteria **LiFePO4 2S1P 3,0 Ah, 6,4 V nominali**, circa 19 Wh, profondità di
  scarica massima 80 % → 15 Wh utilizzabili.
- In blackout il sistema entra in **modalità degradata entro 1 s**: display e
  camera spenti, radar attivo, LTE registrato, connessione MQTT/WSS mantenuta,
  serratura armata, evento di mancanza rete inviato al nodo servizi e all'app.
- Consumo in modalità degradata circa 2,5 W → **autonomia calcolata 15 Wh / 2,5 W
  ≈ 6 h**, obiettivo dichiarato ≥ 4 h per margine su invecchiamento e basse
  temperature; spegnimento controllato a 2,8 V/cellula e ultimo messaggio di stato.
- **Carica** tra 0 °C e 45 °C (JEITA), inibita sotto 0 °C e sopra 45 °C; in
  condizioni artiche la batteria si scarica ma non si carica finché la temperatura
  non risale. A −20 °C la capacità disponibile scende a circa il 70 % (≈ 4,2 h
  calcolate): l'obiettivo dichiarato resta ≥ 2 h (Q4).
- **Diagnostica batteria**: coulomb counter del caricatore, stima dello stato di
  salute, conteggio dei cicli e allarme quando la capacità scende sotto l'80 %.
- **Nessun dato critico** vive solo nella RAM: mappa numerazioni e configurazione
  sono in NVS replicata su eMMC, così un riavvio durante il blackout non le perde.

### 4.4 Serratura

| Aspetto | Scelta | Motivazione |
| --- | --- | --- |
| Configurazione | Fail-safe (default) o fail-secure, selezionabile in installazione | Requisiti di sicurezza e di evacuazione diversi per edificio |
| Azionamento | Impulso 0,5–1 s, corrente limitata a 1 A, flyback | Protegge driver e bobina, evita surriscaldamento (12 W di picco) |
| Feedback | Senso corrente + contatto ausiliario serratura (aperta/chiusa) | R3 richiede stato reale, non solo comando inviato |
| Backup | Boost 12 V da batteria + supercondensatore | Permette apertura anche in blackout in configurazione fail-secure |
| Sicurezza | Comando firmato, token breve, audit log, auto-relock | Nessun comando aperto in chiaro, tracciabilità degli accessi |
| Emergenza | Apertura meccanica con chiave o pulsante locale secondo EN 50133-1 | Requisito normativo e di sicurezza delle persone |

Il driver è optoisolato dal P4 per evitare disturbi sul rail logico durante
l'impulso. Il contatto ausiliario è letto dal P4 e riportato al nodo servizi; uno
stato incoerente (comando inviato, serratura non aperta) genera un allarme.

### 4.5 Protezioni, EMC e conformità

- Ingresso protetto contro inversione, sovratensione transitoria, corto e
  sovracorrente; ogni rail ha TVS e fusibile o limitatore.
- Separazione tra parti in tensione di rete (alimentatore esterno) e dispositivo
  SELV: l'alimentatore è certificato EN 62368-1 e marcato CE.
- Moduli radio pre-certificati (SIM7600E-H, ESP32-C6) con dichiarazione del
  costruttore; la marcatura finale resta a carico del prodotto.
- Requisiti applicabili: RED 2014/53/EU, EMC 2014/30/EU, LVD 2014/35/EU (lato
  alimentatore), EN 50133-1 per il controllo accessi, EN 50471 dove applicabile,
  GDPR per video e log. Batteria: UN38.3 per il trasporto, IEC 62133 per la
  sicurezza.
- Piano di prova e documentazione di conformità: `docs/05-test-plan.md`.

## 5. Architettura software

### 5.1 Firmware ESP32-P4

```mermaid
flowchart TB
  subgraph P4["ESP32-P4 — ESP-IDF 5.x, FreeRTOS"]
    APP["app_core<br/>macchina a stati, configurazione,<br/>mappa numerazioni, policy locale"]
    UI["ui_lvgl<br/>schermate, tastierino,<br/>accessibilità, standby"]
    MEDIA["media_pipeline<br/>camera → ISP → H.264/JPEG<br/>snapshot e registrazione"]
    AUDIO["audio_pipeline<br/>I2S → AEC/NS/AGC → Opus<br/>jitter buffer, PLC"]
    NET["net_manager<br/>WiFi/LTE failover,<br/>SIP/TLS, SRTP, MQTT, HTTPS"]
    SEC["security<br/>mTLS, firma comandi,<br/>secure boot, key store"]
    OTA["ota_manager<br/>A/B, firma, rollback"]
    STORE["storage_manager<br/>eMMC cifrata, retention,<br/>coda upload"]
    DIAG["diagnostica<br/>log, metriche, watchdog"]
  end

  subgraph C6["ESP32-C6 — esp_hosted"]
    RADIO["WiFi 6 STA<br/>802.15.4 / Thread<br/>BLE provisioning"]
  end

  CAM["Camera"] --> MEDIA
  MEDIA --> NET
  MIC["Microfoni"] --> AUDIO
  AUDIO --> SPK["Altoparlante"]
  UI <--> APP
  APP <--> AUDIO
  APP <--> MEDIA
  APP <--> NET
  APP <--> SEC
  APP <--> OTA
  APP <--> STORE
  APP <--> DIAG
  NET <-->|SDIO| RADIO
  LTE["Modem LTE"] <-->|USB| NET
```

Organizzazione in componenti ESP-IDF con dipendenze esplicite:

- `app_core` è l'unico proprietario della macchina a stati e della configurazione;
  gli altri componenti espongono API e code di eventi, non si chiamano a vicenda.
- `media_pipeline` e `audio_pipeline` girano su core dedicati quando la chiamata è
  attiva; UI e rete restano reattive.
- `net_manager` astrae il trasporto (WiFi o LTE) e offre un'unica interfaccia a
  SIP, MQTT e HTTPS; il failover è trasparente ai componenti superiori.
- `storage_manager` espone un file system con cifratura per-file AES-GCM e policy
  di retention; le registrazioni non vengono mai scritte in chiaro.
- `security` verifica firma e freschezza dei comandi di apertura porta e gestisce
  il ciclo di vita del certificato.
- `ota_manager` coordina l'aggiornamento P4 e C6: prima il C6 (radio) con immagine
  firmata, poi il P4, con commit solo dopo il self-test.

### 5.2 Macchina a stati

```mermaid
stateDiagram-v2
  direction LR
  [*] --> BOOT
  BOOT --> SELF_TEST
  SELF_TEST --> FAULT: errore critico
  SELF_TEST --> PROVISIONING: non configurato
  SELF_TEST --> IDLE: configurazione valida
  PROVISIONING --> IDLE: configurazione completata
  IDLE --> RINGING: chiamata in uscita
  RINGING --> IN_CALL: 200 OK
  RINGING --> IDLE: timeout o rifiuto
  IN_CALL --> IDLE: BYE
  RINGING --> DEGRADED: blackout
  IN_CALL --> DEGRADED: blackout
  IDLE --> OTA: aggiornamento richiesto
  OTA --> BOOT: riavvio
  IDLE --> DEGRADED: blackout o rete assente
  DEGRADED --> IDLE: ripristino
  FAULT --> BOOT: riavvio supervisionato
```

Stati e regole:

| Stato | Comportamento | Uscita sicura |
| --- | --- | --- |
| `SELF_TEST` | Verifica display, camera, audio, NFC, modem, storage, sensori | `FAULT` se un componente critico non risponde |
| `PROVISIONING` | AP/BLE di configurazione con timeout di 15 min | Riavvio se non completata |
| `IDLE` | Standby display, radar attivo, registrazione SIP/MQTT | — |
| `RINGING` | Chiamata in uscita, audio e video pronti ma non trasmessi | Timeout 30 s |
| `IN_CALL` | Media full-duplex, priorità a audio e rete | Chiusura su perdita rete > 5 s o blackout |
| `DEGRADED` | Display e camera spenti, LTE e serratura attivi; le chiamate in corso terminano | Ripristino alimentazione |
| `OTA` | Download, verifica, scrittura, reboot | Rollback su boot fallito |
| `FAULT` | Serratura in stato sicuro, log e segnalazione | Riavvio supervisionato o intervento |

L'inoltro di una chiamata dalla portineria è gestito dal nodo (nuova gamba di
chiamata) e non introduce uno stato aggiuntivo sul dispositivo, che resta in
`IN_CALL`.

Un watchdog hardware e uno di task sorvegliano `app_core`; un blocco di oltre 10 s
forza il riavvio. Lo stato `FAULT` non abilita mai l'apertura porta.

### 5.3 Connettività e failover

- **WiFi 6 primario** (C6): costo zero, banda elevata, latenza bassa. La postazione
  si associa a un SSID dedicato con credenziali provisionate.
- **LTE Cat-4 secondario** (SIM7600): sempre in attach, contesto dati attivato solo
  quando serve. È il percorso per video 720p fluido quando il WiFi del condominio
  non basta o non c'è (requisito di progetto).
- **Politica di scelta**: preferenza al WiFi; probe periodico (DNS + endpoint di
  salute del nodo) ogni 30 s; commutazione su LTE dopo 3 probe falliti, ritorno al
  WiFi dopo 60 s di stabilità. Isteresi per evitare rimbalzi.
- **Chiamate in corso**: nessuna migrazione trasparente tra WiFi e LTE nella v1;
  se la rete cade per più di 5 s la chiamata termina con notifica all'app. La
  migrazione (MPTCP o ICE restart) è una questione aperta (Q2).
- **NAT e LTE**: il dispositivo apre sempre le connessioni verso il nodo servizi
  (SIP, MQTT/WSS); non sono richieste porte in ascolto. Il nodo servizi fa da
  rendez-vous per le chiamate in ingresso.
- **Qualità**: istogrammi di RSSI, perdita, jitter e RTT; il nodo può richiedere al
  dispositivo di degradare il video a 480p15 quando la banda stimata scende sotto
  1,5 Mbit/s.
- **Provisioning (R12)**: QR con identificativo dispositivo, BLE o AP temporaneo,
  credenziali WiFi e associazione al nodo; la finestra di configurazione scade
  dopo 15 minuti.

### 5.4 Media e codec

| Flusso | Codec | Parametri | Motivazione |
| --- | --- | --- | --- |
| Audio chiamata | Opus | 16 kHz mono, 20 ms, 24 kbit/s VBR, FEC, DTX | Bassa latenza, robusto alla perdita, supportato da WebRTC |
| Video esterna→inquilino | H.264 | 720p30, baseline/main, 2,5 Mbit/s CBR, GOP 30, no B-frame | Encoder hardware P4, compatibilità WebRTC, latenza contenuta |
| Video inquilino→esterna | MJPEG | 480p10, qualità 70, canale WSS autenticato, attivo per default | P4 decodifica JPEG in hardware; privacy e banda controllate |
| Snapshot | JPEG | 1080p, qualità 80 | Notifiche, segreteria video, allarmi |
| Registrazione | H.264 + Opus in Matroska | 720p30, audio 16 kHz | Container aperto, nessuna licenza, riproduzione su web/app |
| Segnalazione | SIP over TLS | 5061/tcp, SRTP | Standard telefonico, interoperabilità portineria |
| App | WebRTC (DTLS-SRTP) | ICE/TURN, Opus + H.264 | SDK maturi, NAT traversal, CallKit |

Latenza obiettivo: **< 150 ms** di ritardo audio unidirezionale e **< 400 ms**
glass-to-glass su rete con perdita < 1 % e RTT < 50 ms; la misura è definita in
`docs/05-test-plan.md` e dipende dalla validazione AEC (Q11) e termica (Q12). Il
jitter buffer parte da 60 ms e si adatta tra 40 e 120 ms.

Da validare con uno spike prima della v1: la compatibilità tra il packetization
mode 1 dell'encoder H.264 del P4 e i client WebRTC/LiveKit. Se non è diretta, il
nodo servizi transcodifica il video (costo CPU) oppure si passa a un profilo
diverso concordato con i client.

### 5.5 Servizi e flusso di chiamata

L'impianto è **local-first**: i servizi che gestiscono utenti, numerazioni, log e
media vivono nel nodo condominiale, non nel cloud. Il cloud serve solo a rendere
raggiungibile il nodo da fuori; le notifiche push partono dal nodo verso APNs/FCM.

```mermaid
flowchart TB
  subgraph CLIENTI["Clienti"]
    EXT["Postazione esterna<br/>SIP + MQTT"]
    APP["App mobile<br/>inquilino / portineria"]
    WEB["Web app<br/>React + Vite"]
  end

  subgraph NODO["Nodo servizi condominiale — Docker su mini PC / ARM"]
    PROXY["Reverse proxy TLS<br/>Caddy"]
    API["API e backend<br/>Node.js + TypeScript<br/>Fastify + PostgreSQL"]
    LK["LiveKit<br/>SFU WebRTC + TURN"]
    SIP["Gateway SIP<br/>LiveKit SIP"]
    MQTT["Broker MQTT<br/>Mosquitto"]
    OBJ["Storage oggetti<br/>registrazioni e snapshot"]
    PUSH["Push<br/>APNs / FCM"]
  end

  subgraph CLOUD["Cloud minimo — solo raggiungibilità"]
    RELAY["Relay WireGuard<br/>VPS"]
  end

  EXT -->|SIP/TLS + MQTT/TLS| PROXY
  APP <-->|WebRTC / HTTPS| RELAY
  WEB <-->|HTTPS| RELAY
  RELAY <-->|tunnel| PROXY
  PROXY -->|HTTPS| API
  PROXY -->|SIP| SIP
  PROXY -->|MQTT| MQTT
  PROXY -->|WebRTC| LK
  API <--> LK
  API <--> MQTT
  API <--> OBJ
  API --> PUSH
  SIP <--> LK
  PUSH -.->|APNs / FCM| APP
```

Il flusso di una chiamata dal visitatore all'inquilino:

```mermaid
sequenceDiagram
  participant V as Visitatore
  participant E as Postazione esterna
  participant S as Nodo servizi
  participant A as App inquilino

  V->>E: seleziona numero 301
  E->>S: INVITE SIP/TLS (audio Opus, video H.264)
  S->>S: risolve 301 → dispositivo e profilo
  S->>E: 180 Ringing
  S->>A: push VoIP (APNs/FCM) con identificativo chiamata
  A->>S: registrazione alla stanza WebRTC
  A->>S: 200 OK (accetta)
  S->>E: 200 OK
  E->>S: media SRTP (audio bidirezionale, video esterna→nodo)
  S->>A: media WebRTC (ponte SRTP ↔ DTLS-SRTP)
  Note over E,A: video bidirezionale: H.264 esterna→app, MJPEG app→esterna
  Note over E,A: AEC sul P4, jitter buffer 40–120 ms
  A->>S: comando apertura porta firmato (HTTPS)
  S->>E: comando autenticato (MQTT/TLS)
  E->>E: impulso serratura, feedback di stato
  V->>E: fine chiamata
  E->>S: BYE
  S->>A: chiusura stanza
```

Punti fermi:

- **La postazione esterna non fa da server**: apre SIP verso il nodo e mantiene una
  connessione MQTT/WSS persistente per comandi e telemetria. È compatibile con NAT
  e con LTE senza IP pubblico.
- **Push VoIP** (PushKit su iOS, FCM high priority + full-screen intent su Android)
  sveglia l'app; senza push la chiamata non suonerebbe a schermo bloccato.
- **Apertura porta** mai nel canale media: comando separato, firmato, con scadenza
  e audit. Un errore nel media plane non può aprire il portone.
- **Segreteria e assenza (R4)**: se l'inquilino non risponde o è indisponibile, il
  visitatore registra un messaggio video/audio sulla postazione; il file cifrato
  viene caricato al nodo appena la rete lo consente e l'app riceve una notifica.
- **Portineria**: stessa app con profilo portineria; può ricevere dalle postazioni,
  chiamare gli appartamenti e inoltrare una chiamata. L'inoltro è una nuova gamba
  di chiamata gestita dal nodo, non un redirect SIP (per non perdere il contesto).
- **Numerazione**: la mappa `numerazione → device → profilo` è autoritativa sul
  nodo e in cache sul dispositivo; il dispositivo la usa per la ricerca locale
  (R1) e per il display, il nodo per l'instradamento.
- **Profili**: Admin, Inquilino e Portineria sono autorizzati dal nodo; il
  dispositivo non prende decisioni di permesso, esegue solo comandi firmati e
  verificati. L'Admin usa la web app; Inquilino e Portineria usano app e web.
- **Percorso di rete**: in LAN la postazione raggiunge il nodo via WiFi; su LTE
  passa da internet e dal relay WireGuard. In entrambi i casi apre le connessioni
  verso il nodo, quindi funziona dietro NAT.

Dimensionamento di riferimento del nodo: 4 vCPU, 8 GB di RAM, 256 GB di SSD (1 TB
se si conservano le registrazioni), UPS da almeno 30 minuti; copre un edificio
fino a circa 100 unità e 10 chiamate 720p concorrenti. Il relay WireGuard deve
avere banda almeno pari a 3 Mbit/s per chiamata remota e non ispeziona il media.
Il dimensionamento fine e la responsabilità di manutenzione sono Q21.

### 5.6 Storage, log e privacy

- Flash NOR 16 MB partizionata A/B: bootloader, applicazione e OTA firmato; eMMC
  8 GB per dati applicativi e archivio cifrato.
- Registrazioni audio/video e snapshot cifrati AES-GCM con chiave derivata dalla
  chiave dispositivo (ATECC608B); nessun file in chiaro sul dispositivo.
- Le registrazioni sono **su evento** (messaggi di assenza, allarmi, snapshot), non
  continue: con 2,5 Mbit/s, 6 GB utili di eMMC coprono circa 5 h di video, quindi
  centinaia di messaggi brevi; oltre la capienza si cancellano prima i file più
  vecchi.
- Retention predefinita: 30 giorni per le registrazioni, 12 mesi per i log di
  accesso, configurabile dall'Admin; cancellazione su richiesta dell'interessato.
- I log non contengono immagini, audio, nomi o numeri di telefono completi; gli
  identificativi sono pseudonimizzati.
- I backup del nodo restano nel condominio; il relay cloud non memorizza media né
  metadati oltre il tempo della sessione.

### 5.7 OTA, diagnostica e manutenzione

- Aggiornamento **A/B firmato** su P4 e C6, con rollback automatico al primo boot
  fallito e anti-rollback dei contatori di sicurezza (R11).
- Rilascio graduale per edificio (canary su una postazione, poi tutte), finestra
  notturna configurabile, nessun aggiornamento durante una chiamata.
- Diagnostica locale: uptime, temperatura, stato batteria, RSSI, perdita pacchetti,
  stato serratura, versione firmware, ultimi errori. Esposizione in sola lettura
  all'Admin e alla portineria.
- Log strutturati con livello configurabile e download su richiesta; nessun log
  permanente sul cloud.

## 6. Stack mobile

### 6.1 Requisiti dell'app

| Requisito | Dettaglio |
| --- | --- |
| Piattaforme | iOS 16+ e Android 10+ |
| Chiamate | Audio e video bidirezionali, apertura porta, inoltro portineria |
| Background | Squillo a schermo bloccato, CallKit / ConnectionService, notifiche affidabili |
| Rete | WebRTC con ICE/TURN, commutazione WiFi/LTE del telefono |
| Profili | Inquilino, portineria; Admin su web |
| Competenze | Team piccolo con esperienza React/TypeScript |
| Manutenzione | Un solo codice per due piattaforme, aggiornamenti frequenti |

### 6.2 Opzioni e criteri

Pesi: riuso competenze 20 %, real-time/WebRTC 25 %, integrazione chiamate native
20 %, costo e manutenzione 20 %, maturità dell'ecosistema 15 %. Punteggio 1–5.

| Criterio | PWA | React Native | Flutter | Nativo |
| --- | --- | --- | --- | --- |
| Riuso competenze web/TS | 5 | 5 | 2 | 1 |
| WebRTC e media in tempo reale | 2 | 4 | 4 | 5 |
| CallKit / ConnectionService / push VoIP | 1 | 4 | 4 | 5 |
| Costo e manutenzione | 4 | 4 | 3 | 1 |
| Maturità dell'ecosistema | 4 | 4 | 4 | 5 |
| **Totale ponderato** | **3,1** | **4,2** | **3,4** | **3,4** |

### 6.3 Decisione: React Native con TypeScript

**Scelta D18**: React Native (bare workflow) con TypeScript, SDK LiveKit per React
Native, `react-native-callkeep` per CallKit/ConnectionService, `@notifee/react-native`
per le notifiche locali, MMKV per lo stato persistente e React Query per le API.

Motivazioni:

1. Il team ha già competenza React/TypeScript: il costo di apprendimento è quasi
   nullo e i tipi condivisi con la web app riducono gli errori di contratto API.
2. Il modulo WebRTC di LiveKit per React Native è maturo e copre audio/video,
   gestione della stanza e riconnessione; evita di scrivere signaling e media
   negotiation a mano.
3. CallKit e ConnectionService sono disponibili tramite moduli nativi collaudati;
   il caso d'uso (squillo affidabile a schermo bloccato) è il criterio che elimina
   la PWA.
4. Un solo codice per iOS e Android è sostenibile per un team piccolo; i moduli
   nativi necessari sono pochi e isolati dietro un'interfaccia `CallService`.

L'app è organizzata in: `auth` (OIDC), `directory` (rubrica e numerazioni),
`call` (stanza LiveKit, CallKit, audio session), `door` (comandi firmati),
`history` (log), `settings`. Il design system è condiviso con la web app tramite
token; i test end-to-end su dispositivi reali coprono squillo, risposta, apertura
porta e perdita di rete.

### 6.4 Rischi e mitigazioni

| Rischio | Impatto | Mitigazione |
| --- | --- | --- |
| Push VoIP iOS non consegnata (app terminata, permessi) | Chiamata persa | PushKit + CallKit, test su dispositivi reali, fallback a notifica standard |
| Doze/restrizioni Android uccidono il processo | Chiamata persa | FCM high priority + full-screen intent, batteria esente, test su OEM principali |
| `react-native-webrtc` cambia API o manutenzione cala | Blocco aggiornamenti | Versione pinnata, wrapper `CallService`, piano di migrazione a modulo nativo |
| Audio session iOS in conflitto (musica, altre chiamate) | Audio assente/eco | Configurazione AVAudioSession dedicata, test con chiamate concorrenti |
| Revisione store per CallKit/full-screen intent | Ritardo rilascio | Documentare il caso d'uso, rispettare le linee guida, test in TestFlight/internal track |

## 7. Decisioni architetturali

| ID | Decisione | Motivazione | Alternative (vedi § 8) |
| --- | --- | --- | --- |
| D1 | ESP32-P4 come SoC applicativo, 32 MB PSRAM | Display MIPI-DSI, camera MIPI-CSI, H.264 e JPEG hardware, I2S, USB HS | S3, i.MX RT1170, CM4 |
| D2 | ESP32-C6 via SDIO con `esp_hosted` | WiFi 6 + 802.15.4 + BLE con coesistenza certificata; SDIO per banda video | SPI, UART, radio integrata |
| D3 | SIM7600E-H su USB 2.0 HS | Modulo certificato, Cat-4 sufficiente per 720p, driver `esp_modem` | EC25, 5G, solo WiFi |
| D4 | ST25R3916B con antenna accordata | Portata e robustezza outdoor, ISO 14443 e 15693 | PN532 |
| D5 | Display 5" MIPI-DSI 720×1280 + GT911 | Touch capacitivo, risoluzione adeguata, vetro IK09 | RGB parallelo, 4" |
| D6 | Camera 2 MP MIPI-CSI + IR-cut + IR 850 nm | Visione diurna e notturna, encoder hardware | Camera USB, sensore 5 MP |
| D7 | AEC software sul P4 con ES7210 + ES8311, implementazione della decisione «codec I2S con AEC» | Nessun DSP chiuso, taratura nel firmware, costo contenuto | Codec con AEC hardware |
| D8 | LD2410C come sensore di presenza | Presenza statica e di movimento, nessuna immagine, UART semplice | PIR, CV su camera, LD2450 |
| D9 | Ingresso 12 V, rail 5/3,3/1,8/3,8 V, batteria LiFePO4 2S | Compatibile con bus condominiale, backup senza interruzioni, LTE locale | PoE, 5 V USB, SLA |
| D10 | Serratura fail-safe di default, fail-secure opzionale con boost 12 V | Sicurezza delle persone e requisiti diversi per edificio | Solo fail-safe, solo fail-secure |
| D11 | eMMC 8 GB cifrata per i dati; flash NOR 16 MB per il boot | Affidabilità in ambiente outdoor, nessun accesso fisico alla scheda; A/B su NOR | microSD rimovibile, sistema su eMMC |
| D12 | ATECC608B per identità e chiavi | Chiave privata non estraibile, mTLS per dispositivo | Solo eFuse del P4 |
| D13 | ESP-IDF 5.x + LVGL | Supporto ufficiale P4/C6, UI dichiarativa | Zephyr, bare metal |
| D14 | Audio Opus 16 kHz; video bidirezionale: H.264 720p esterna→app, MJPEG 480p10 app→esterna attivo per default | Latenza e interoperabilità WebRTC; limite hardware del decoder P4 | Video bidirezionale H.264, VP8 |
| D15 | SIP/TLS per la postazione, WebRTC per le app, LiveKit self-hosted + gateway SIP | Standard telefonico sul device, SDK maturi sulle app, media nel condominio | SIP puro, WebRTC sul device, cloud SFU |
| D16 | WiFi 6 primario, LTE secondario con failover | Costo e banda del WiFi, resilienza LTE | Solo LTE, solo WiFi |
| D17 | Local-first: servizi nel condominio, cloud solo relay | Privacy, nessun costo ricorrente obbligatorio, latenza bassa | Tutto cloud, tutto locale senza relay |
| D18 | App React Native + TypeScript + LiveKit RN | Riuso competenze, un solo codice, CallKit maturo | PWA, Flutter, nativo |
| D19 | OTA A/B firmato su flash NOR del P4 e su C6, anti-rollback | R11, sicurezza della filiera, ripristino automatico | OTA singola partizione |
| D20 | Secure boot, flash encryption, TLS 1.3, mTLS, comandi firmati | Superficie di attacco ridotta, requisiti di sicurezza del brief | Solo TLS lato applicazione |
| D21 | Backend Node.js + TypeScript (Fastify), PostgreSQL, Mosquitto, Caddy in Docker | Contratti condivisi con web e app, ecosistema maturo, deploy riproducibile | Python/FastAPI, Go, SQLite |

## 8. Alternative scartate

| Ambito | Alternativa scartata | Perché |
| --- | --- | --- |
| SoC | ESP32-S3 | Nessun MIPI-DSI/CSI, H.264 assente: display e camera richiederebbero bridge esterni con costo e complessità maggiori |
| SoC | i.MX RT1170 | Più potente ma ecosistema e toolchain meno integrati con ESP-IDF; costo e consumo superiori senza vantaggio per i codec richiesti |
| SoC | Raspberry Pi CM4 | Consumi e ingombri da computer, boot e manutenzione più complessi, overkill per H.264 720p e audio |
| Radio | Solo ESP32-C6 | Il C6 non ha MIPI/USB/encoder: non può fare da SoC applicativo |
| Radio | ESP32-C5 o modulo WiFi 5 GHz esterno | Non aggiunge 5 GHz al C6 (WiFi 6 solo 2,4 GHz); il 5 GHz resta un requisito da valutare con la rete condominiale (Q16) |
| Link P4–C6 | SPI | Banda inferiore e latenza più alta per il video; SDIO 4 bit è più adatto |
| WAN | Quectel EC25 | Valido, ma SIM7600E-H è già pre-certificato e supportato da `esp_modem` su USB; la scelta è di continuità di fornitura |
| WAN | Modulo 5G | Costo, consumo e dissipazione non giustificati per 720p; LTE Cat-4 basta al fabbisogno |
| WAN | Solo WiFi condominiale | Il brief richiede video fluido anche senza rete del condominio; il LTE è il percorso di riserva |
| WAN | LTE Cat-1bis | Banda e latenza con margine ridotto per video 720p e più flussi; Cat-4 è più sicuro per il caso d'uso. Cat-1bis valutabile per una variante economica |
| Backhaul | Ethernet / HaLow | Non disponibile nella maggior parte degli impianti senza cablaggio dedicato; WiFi 6 + LTE coprono il retrofit |
| NFC | PN532 | Portata e robustezza inferiori, interfaccia meno adatta all'outdoor; resta alternativa economica |
| Display | RGB parallelo | Troppi pin, EMI e flessibilità limitata; MIPI-DSI è lo standard del P4 |
| Display | 4" | Area insufficiente per tastierino, video e accessibilità |
| Camera | Camera USB | Niente ISP integrato, consumo e latenza superiori, cablaggio meno robusto |
| Audio | Codec con AEC hardware | Costo, lock-in e taratura non trasparente; D7 implementa l'AEC nella catena I2S e questa alternativa resta valida solo se Q19 richiede l'AEC nel codec |
| Audio | AEC solo lato app | Non protegge il visitatore dall'eco del proprio altoparlante e non è full-duplex |
| Presenza | PIR | Non rileva persone ferme; il display si spegnerebbe durante la lettura |
| Presenza | Computer vision sulla camera | Privacy, consumo e complessità; il radar è più semplice e non acquisisce immagini |
| Presenza | LD2450 con tracking multi-target | Il tracking non serve al risveglio e richiede più taratura; LD2410C copre la presenza statica con meno complessità |
| Alimentazione | PoE | Il condominio non garantisce switch PoE; 12 V è più diffuso nei citofoni esistenti |
| Alimentazione | Ingresso 5 V USB | Cadute e rumore con il modem; 12 V con buck locale è più robusto |
| Backup | Solo supercondensatori | Coprono un impulso di serratura, non ore di funzionamento degradato |
| Backup | Batteria al piombo | Ingombro e peso eccessivi per la postazione a parete; LiFePO4 ha più cicli e densità |
| Storage | microSD rimovibile | Accessibile dall'esterno, rischio manomissione e usura; eMMC saldata è più adatta |
| Storage | Registrazione continua | 8 GB non bastano per 30 giorni e la retention continua aumenta i rischi privacy; si registra su evento |
| Identità | Solo eFuse del P4 | La chiave resta nel SoC; l'elemento sicuro separato limita l'esposizione e semplifica la rotazione |
| Firmware | Zephyr | Supporto P4/C6 e driver media meno maturi di ESP-IDF; il team usa ESP-IDF |
| Audio | G.711 | Qualità inferiore e larghezza di banda maggiore a parità di intelligibilità; Opus è lo standard WebRTC |
| Video | MJPEG anche esterna→app | Banda 5–10× superiore e latenza variabile; H.264 hardware è disponibile sul P4 |
| Video | H.264 bidirezionale | Il P4 non ha decoder H.264: servirebbe un transcoder o un SoC diverso; per l'app→esterna si usa MJPEG |
| Video | VP8/VP9 software sul P4 | Decodifica software non sostenibile a 720p; il P4 non ha decoder VP8 |
| Chiamata | SIP puro anche sulle app | NAT traversal, background e CallKit richiedono WebRTC; il gateway interconnette i due mondi |
| Chiamata | WebRTC sul P4 | Stack troppo pesante per il firmware e per il team; SIP è più adatto al dispositivo |
| Segnalazione | MQTT-only per chiamata e media | Nessuno standard per media real-time, CallKit e interoperabilità SIP; WebRTC è più solido |
| Servizi | Cloud SFU (LiveKit Cloud, Twilio) | Costo ricorrente, media fuori dal condominio e dipendenza dalla rete; il local-first è preferito |
| Servizi | Port forwarding sul router del condominio | Fragile, espone il nodo, richiede IP pubblico; il relay WireGuard è più sicuro |
| App | PWA | iOS non consente push VoIP in background e CallKit; lo squillo a schermo bloccato non è affidabile |
| App | Flutter | Team senza competenze Dart; i moduli WebRTC/CallKit sono buoni ma non compensano il cambio di stack |
| App | Nativo iOS + Android | Due basi di codice e due team per un'app di dimensioni contenute; costo non giustificato |
| Backend | Python / FastAPI | Ottimo ecosistema, ma niente riuso dei tipi TypeScript con web e app; il team è già su Node |
| Backend | Go | Prestazioni elevate non necessarie per il carico di un condominio; competenze e riuso inferiori |
| Database | SQLite | Semplice ma limitato su concorrenza, backup e crescita multi-edificio; PostgreSQL è più adatto |
| Aggiornamento | OTA a partizione singola | Nessun rollback automatico in caso di boot fallito; R11 richiede rollback |

## 9. Questioni aperte

| ID | Questione | Impatto | Chi/come si chiude |
| --- | --- | --- | --- |
| Q1 | Provider SIP e piano di numerazione del condominio: numeri interni, URI, portineria | Instradamento e interoperabilità | `docs/04-protocols-security.md` con l'operatore |
| Q2 | Migrazione di una chiamata attiva tra WiFi e LTE (MPTCP, ICE restart o riconnessione) | Continuità delle chiamate mobili | Spike tecnico prima della v1 |
| Q3 | Il video inquilino→esterna deve essere attivo per default (R2) o opt-in per privacy? 480p10 è una qualità accettabile? | Default e carico di banda del video bidirezionale | Operatore e `docs/02-requirements.md` |
| Q4 | Politica batteria a basse temperature e posizione del pacchetto (interno/esterno) | Autonomia e durata in climi freddi | Test climatici e decisione meccanica |
| Q5 | Tipo di serratura per edificio (fail-safe/fail-secure), tensione e cablaggio del feedback | Sicurezza e installazione | `hardware/bom.md` e sopralluogo |
| Q6 | Sensore camera definitivo (sensibilità, WDR, grandangolo) | Qualità notturna | Benchmark con 2–3 campioni |
| Q7 | Piano dati SIM, APN, eSIM, roaming, profilo USB del modem e certificazione dell'antenna LTE | Costi, driver e conformità | Contratto operatore e test |
| Q8 | Provider del relay cloud e residenza dei dati | Privacy e conformità | `docs/04-protocols-security.md` |
| Q9 | Retention predefinita e dimensione eMMC definitiva | Privacy e usura | `docs/02-requirements.md` |
| Q10 | Conformità store per CallKit e full-screen intent | Tempi di rilascio | Revisione con Apple/Google |
| Q11 | Prestazioni AEC su P4 e supporto ESP-SR | Qualità full-duplex | Spike audio con misure di ERLE |
| Q12 | Validazione termica a +55 °C e certificazione RED/EMC | Rilascio | `docs/05-test-plan.md` |
| Q13 | Costo BOM e target di prezzo | Fattibilità commerciale | `hardware/bom.md` |
| Q14 | Alimentazione PoE come variante | Flessibilità di installazione | Valutazione con l'operatore |
| Q15 | Luminosità display, vetro IK09 e fornitori | Leggibilità outdoor | Campioni e test |
| Q16 | Il WiFi 6 del C6 è solo 2,4 GHz: serve il 5 GHz in condominio? | Congestione e banda | Misure sul campo |
| Q17 | Validazione del consumo reale e autonomia dichiarata | Backup | Test strumentato |
| Q18 | Ambito delle funzioni aggiuntive (Matter, accessibilità, QR temporaneo) | Architettura software e tempi | `docs/02-requirements.md` |
| Q19 | Interpretazione di «codec I2S con AEC»: AEC nella catena (D7) o dentro il codec? | Conformità al brief e BOM audio | Approvazione esplicita dell'operatore prima del rilascio |
| Q20 | Consenso del visitatore alla registrazione del messaggio di assenza e retention | GDPR e fiducia | `docs/02-requirements.md` e `docs/04-protocols-security.md` |
| Q21 | Dimensionamento del nodo e del relay (unità, chiamate concorrenti, banda TURN, storage, manutenzione) | Costi operativi e prestazioni | `docs/04-protocols-security.md` e test di carico |

## 10. Tracciabilità dei requisiti

| Requisito | Componenti e decisioni |
| --- | --- |
| R1 — Chiamata dal visitatore | UI LVGL, mappa numerazioni (D1, D5), SIP (D15) |
| R2 — Videochiamata bidirezionale | Camera + ISP + H.264 (D6, D14), MJPEG app→esterna (D14), audio AEC (D7), LiveKit (D15) |
| R3 — Apertura serratura | Driver serratura (D10), comandi firmati (D20), NFC (D4) |
| R4 — Messaggio di assenza | Storage cifrato (D11), upload differito, push, API (D21) |
| R5 — Disponibilità e orari | Backend autoritativo, app e web (D17, D18, D21) |
| R6 — Portineria | App portineria (D18), inoltro lato nodo (D15, D21) |
| R7 — Standby e risveglio | Radar LD2410C (D8), display e retroilluminazione (D5) |
| R8 — Interfaccia web | React + TypeScript + Vite (decisione di progetto), API (D21) |
| R9 — App mobile | React Native (D18) |
| R10 — Log accessi e chiamate | PostgreSQL, storage oggetti, retention (D17, D21) |
| R11 — OTA firmato con rollback | `ota_manager`, A/B, anti-rollback (D19) |
| R12 — Configurazione guidata | BLE/WiFi provisioning, UI setup, QR (D2, D13, D21) |

## 11. Riferimenti

- `AGENTS.md` — costituzione di progetto, decisioni già prese, convenzioni.
- `docs/02-requirements.md` — requisiti, profili, numerazione, casi d'uso.
- `hardware/bom.md` — BOM, costi, alternative commerciali, serratura.
- `docs/04-protocols-security.md` — SIP/WebRTC, MQTT, provisioning, sicurezza.
- `docs/05-test-plan.md` — piano di test, conformità, validazione termica e audio.

Le scelte di questo documento sono vincolanti per i documenti successivi; ogni
modifica va registrata come nuova decisione (D22, D23, …) con la relativa
alternativa scartata.

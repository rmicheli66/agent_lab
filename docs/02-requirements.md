# 02 — Requisiti e casi d'uso

| Campo | Valore |
| --- | --- |
| **Progetto** | Citofono multifunzione wireless per condomini |
| **Documento** | `docs/02-requirements.md` |
| **Versione** | 1.0 |
| **Data** | 2026-12-12 |
| **Stato** | Completo, in attesa di revisione |
| **Riferimenti** | `AGENTS.md` (costituzione del progetto), `docs/01-architecture.md` (in preparazione), `docs/04-protocols-security.md` (da produrre), `docs/05-test-plan.md` (da produrre) |

Questo documento traduce il brief di progetto in requisiti verificabili. Definisce **che cosa** il sistema deve fare, per **chi** e con quali **criteri di accettazione**; non sceglie l'architettura realizzativa, che è demandata a `docs/01-architecture.md`, né il protocollo di comunicazione, demandato a `docs/04-protocols-security.md`.

Il documento è organizzato per non lasciare scelte implicite: le decisioni prese sono raccolte in §8, le scelte ancora aperte in §9. I requisiti sono numerati `R1`–`R12`, le funzioni aggiuntive `AF-01`–`AF-10`, i casi d'uso `UC-*`, le decisioni `D-*` e le questioni aperte `Q-*`.

---

## 1. Scopo e perimetro

### 1.1 Scopo

Il sistema è un citofono di nuova generazione per condomini composto da:

- una **postazione esterna** con display touch, telecamera, lettore NFC ed elettroserratura, resistente agli atti vandalici;
- una **interfaccia web** per gli inquilini;
- una **app mobile** per ricevere le chiamate;
- una **postazione portineria**;
- un **servizio** di supporto per registrazione, configurazione, notifiche e sincronizzazione.

Il sistema serve tre profili — **Admin**, **Inquilino**, **Portineria** — e un visitatore non autenticato che interagisce con la postazione esterna.

### 1.2 Perimetro della release 1.0

Sono vincolanti per la release 1.0 tutti i requisiti `R1`–`R12`. Delle dieci funzioni aggiuntive proposte, entrano nella 1.0:

- `AF-04` — modalità non disturbare e fasce orarie, integrata con `R5`;
- `AF-07` — accessibilità di base (font grandi e alto contrasto);
- `AF-08` — privacy by design, obbligatoria per legge e per progetto;
- `AF-09` — diagnostica remota nella versione minima;
- `AF-10` — tampone batteria e funzionamento degradato.

Le altre funzioni sono pianificate, rinviate o escluse secondo la valutazione di §5. La scansione per release è una proposta di pianificazione: il brief non fissa le release, quindi il committente può riallocare le funzioni senza modificare i requisiti.

### 1.3 Fuori perimetro e rinvii

Non fanno parte della release 1.0:

- `AF-01` QR/NFC temporaneo per ospiti e corrieri (release 1.1);
- `AF-02` squillo in parallelo su più device (release 1.1);
- `AF-03` segreteria video con notifica push e snapshot (valutazione successiva, non prima della 2.0);
- `AF-05` rilevamento atti vandalici (release 1.1, condizionato all'hardware);
- `AF-06` integrazione Matter / Home Assistant (non in perimetro 1.x);
- la parte avanzata di `AF-07` (sintesi vocale e ulteriori lingue, release 1.1);
- la parte avanzata di `AF-09` (diagnostica remota completa, release 1.1).

Non sono inoltre requisiti della 1.0, e sono trattati come questioni aperte in §9:

- compatibilità con impianti citofonici analogici preesistenti (`Q-13`);
- gestione di più edifici o più amministratori per edificio (`Q-14`);
- più di 99 appartamenti o numerazioni alfanumeriche (`Q-05`);
- più di nove numerazioni per appartamento (`Q-06`).

### 1.4 Come leggere i requisiti

- **Deve** indica un requisito vincolante; **dovrebbe** un obiettivo forte ma non bloccante per la 1.0; **può** una possibilità opzionale.
- Ogni requisito funzionale ha criteri di accettazione identificati con `CA-R<n>.<m>`: sono la base dei test in `docs/05-test-plan.md`.
- La priorità usa MoSCoW. Tutti gli `R1`–`R12` sono **Must** per la release 1.0; la distinzione tra requisito core e requisito abilitante è solo un ordine di realizzazione, non un perimetro diverso.
- I riferimenti a “device” indicano un endpoint registrato: un'installazione dell'app, un browser autorizzato, una postazione portineria o un dispositivo fisico equivalente. Un device può appartenere a un solo appartamento; i device di Portineria e Admin non appartengono a un appartamento.
- I riferimenti al “servizio” indicano l'infrastruttura di supporto, indipendentemente dalla sua collocazione (cloud, on-premise o ibrida), che resta una questione aperta (`Q-02`).

### 1.5 Glossario

| Termine | Significato |
| --- | --- |
| **Appartamento** | Unità abitativa del condominio, identificata da un numero da 1 a 99. |
| **Numerazione** | Numero componibile che identifica una persona o un device di un appartamento; è composta dal numero dell'appartamento e da un progressivo. |
| **Device** | Endpoint registrato che può ricevere una chiamata e, se autorizzato, aprire la serratura. |
| **Device primario** | Device dell'appartamento che squilla quando si chiama l'appartamento o quando una numerazione ricade sull'appartamento. |
| **Profilo** | Ruolo autorizzativo: Admin, Inquilino, Portineria. |
| **Disponibilità** | Stato che determina se e come un inquilino può essere chiamato: disponibile, non disponibile, non disturbare. |
| **Visitatore** | Persona non autenticata che usa la postazione esterna per chiamare un appartamento. |
| **Inoltro** | Trasferimento di una chiamata attiva tra portineria e inquilino. |
| **Segreteria** | Registrazione di un messaggio di assenza quando l'inquilino non è raggiungibile. |

---

## 2. Profili, attori e permessi

### 2.1 Profili

**Admin** — amministra l'impianto e il condominio. Configura device, utenti, numerazioni, policy di accesso, log e aggiornamenti. È l'unico profilo che può modificare la configurazione dell'impianto. Deve esistere almeno un Admin per edificio.

**Inquilino** — persona associata a un appartamento. Gestisce la propria disponibilità, i propri messaggi di assenza, l'apertura della porta e lo storico dei propri accessi; riceve le chiamate e partecipa alle videochiamate. Non vede i dati di altri appartamenti.

**Portineria** — opera la postazione di portineria. Chiama gli inquilini, riceve le chiamate dalle postazioni esterne, inoltra le chiamate, apre il portone e consulta log e stato dell'impianto in sola lettura. Non modifica la configurazione.

### 2.2 Attori non autenticati e attori di sistema

**Visitatore** — non ha un account. Può avviare una chiamata verso un appartamento o una numerazione e, se autorizzato da una credenziale NFC valida, aprire la serratura. Non può consultare dati, log o configurazioni.

**Servizio** — attore di sistema che registra gli eventi, sincronizza configurazioni e credenziali, invia notifiche e coordina le chiamate. Non prende decisioni di prodotto: applica le regole definite in questo documento.

### 2.3 Matrice dei permessi

| Capacità | Admin | Inquilino | Portineria | Visitatore |
| --- | --- | --- | --- | --- |
| Configurare impianto e device | Sì | No | No | No |
| Gestire utenti e profili | Sì | No | No | No |
| Gestire numerazioni e associazioni | Sì | No | No | No |
| Gestire credenziali NFC e policy di accesso | Sì | No | No | No |
| Chiamare un appartamento | Sì | No | Sì | Sì, dalla postazione esterna |
| Ricevere una chiamata | Sì | Sì | Sì | No |
| Videochiamata bidirezionale | Sì | Sì | Sì | Sì, come chiamante |
| Aprire la serratura | Sì | Solo per il proprio appartamento | Sì | Solo con NFC autorizzato |
| Impostare la disponibilità e DND | Sì, per gli inquilini | Solo per sé | No | No |
| Impostare la disponibilità di altri | Sì | No | No | No |
| Consultare i messaggi di assenza | Solo metadati | Solo i propri | No | No |
| Consultare lo storico dei propri accessi | Sì | Sì | No | No |
| Consultare log e audit completi | Sì | No | Sì, sola lettura operativa | No |
| Aggiornare il firmware | Sì | No | No | No |
| Consultare diagnostica e stato impianto | Sì | No | Sì, sola lettura | No |
| Configurare privacy e retention | Sì | No | No | No |

### 2.4 Regole di autorizzazione

- **AA-01** — Ogni richiesta autenticata è autorizzata lato servizio in base a profilo, appartamento e azione; il controllo non può essere solo nell'interfaccia.
- **AA-02** — Un Inquilino può accedere solo ai dati del proprio appartamento e ai device a esso associati.
- **AA-03** — Un Admin non può rimuovere l'ultimo Admin attivo dell'edificio.
- **AA-04** — Le azioni di Admin, Portineria e Inquilino su serratura, disponibilità, numerazioni, credenziali, OTA e privacy sono registrate in `R10`.
- **AA-05** — Le sessioni scadono per inattività; il logout invalida il token. La durata e la politica di autenticazione forte per l'Admin sono aperte (`Q-21`).
- **AA-06** — Un utente ha un solo profilo per edificio; l'eventuale appartenenza a più appartamenti è una questione aperta (`Q-14`).

---

## 3. Requisiti funzionali

### 3.1 Sintesi

| ID | Requisito | Priorità | Attori coinvolti | Release |
| --- | --- | --- | --- | --- |
| R1 | Chiamata dal visitatore: tastierino, ricerca per nome o numero | Must | Visitatore, Inquilino, Portineria | 1.0 |
| R2 | Videochiamata bidirezionale audio+video | Must | Visitatore, Inquilino, Portineria | 1.0 |
| R3 | Apertura elettroserratura da app, portineria e NFC autorizzato | Must | Inquilino, Portineria, Admin, Visitatore | 1.0 |
| R4 | Messaggio di assenza registrato dal visitatore | Must | Visitatore, Inquilino | 1.0 |
| R5 | Disponibilità/indisponibilità per profilo, con orari programmabili | Must | Inquilino, Admin | 1.0 |
| R6 | Portineria: chiamata diretta, inoltro, apertura portone | Must | Portineria, Inquilino | 1.0 |
| R7 | Standby del display esterno con animazione e risveglio su presenza | Must | Sistema, Visitatore | 1.0 |
| R8 | Interfaccia web per inquilini con le funzioni del profilo | Must | Inquilino, Portineria, Admin | 1.0 |
| R9 | App mobile per ricevere chiamate e video in tempo reale | Must | Inquilino | 1.0 |
| R10 | Log accessi e chiamate per Admin e Portineria | Must | Admin, Portineria, Inquilino | 1.0 |
| R11 | Aggiornamento firmware OTA firmato con rollback | Must | Admin | 1.0 |
| R12 | Configurazione iniziale guidata | Must | Admin | 1.0 |

### 3.2 R1 — Chiamata dal visitatore

**Descrizione.** Il visitatore deve poter chiamare un appartamento o una specifica numerazione dalla postazione esterna, sia componendo il numero sia cercando per nome o numero nell'elenco del condominio.

**Criteri di accettazione**

- **CA-R1.1** — La postazione esterna mostra un tastierino numerico con cifre `0`–`9`, comando di chiamata e comando di cancellazione. Sono accettati da 1 a 3 caratteri: `0` chiama la portineria; 1–2 cifre diverse da `0` identificano un appartamento (normalizzato a due cifre, per esempio `5` → `05`); 3 cifre identificano una numerazione valida.
- **CA-R1.2** — La ricerca per nome o cognome restituisce solo risultati dell'edificio configurato e mostra appartamento, nome visualizzato e numerazione; la ricerca per numero accetta appartamento o numerazione.
- **CA-R1.3** — La selezione di un risultato avvia la chiamata secondo `R2` e l'instradamento di §6.
- **CA-R1.4** — Durante la chiamata il visitatore vede almeno gli stati “chiamata in corso”, “squillo”, “occupato”, “non disponibile”, “nessuna risposta” ed “errore”; lo squillo scade dopo 30 secondi, valore configurabile tra 10 e 60 secondi.
- **CA-R1.5** — Un numero non valido o non assegnato produce un messaggio esplicito e segue la tabella di fallback di §6.5; non è mai un fallimento silenzioso.
- **CA-R1.6** — L'elenco e i nomi visualizzati sono configurabili dall'Admin e non contengono dati personali ulteriori rispetto a nome visualizzato, appartamento e numerazione.
- **CA-R1.7** — Ogni tentativo di chiamata è registrato come metadato secondo `R10`; il contenuto della chiamata non è registrato.

**Dipendenze.** `R2`, `R5`, `R12`, §6.

### 3.3 R2 — Videochiamata bidirezionale

**Descrizione.** La chiamata tra postazione esterna e device dell'inquilino deve essere una videochiamata bidirezionale con audio e video in tempo reale, con cancellazione d'eco per il full-duplex.

**Criteri di accettazione**

- **CA-R2.1** — Dopo la risposta, audio e video sono trasmessi in entrambe le direzioni tra postazione esterna e device dell'inquilino (app, web o postazione portineria).
- **CA-R2.2** — Il video ha come obiettivo 720p a 30 fps, con adattamento alla banda disponibile; se il video non è sostenibile, la chiamata continua in solo audio senza interruzione.
- **CA-R2.3** — L'audio usa cancellazione d'eco e consente il parlato simultaneo; sono disponibili mute audio, disattivazione video e chiusura della chiamata da entrambi i lati.
- **CA-R2.4** — In caso di più device che squillano per la stessa chiamata, la prima risposta vince e gli altri smettono di squillare; nella 1.0 il comportamento predefinito è il solo device primario, salvo `AF-02`.
- **CA-R2.5** — La chiamata non è registrata per impostazione predefinita; sono registrati solo i metadati previsti da `R10`.
- **CA-R2.6** — La chiamata termina per chiusura di una delle parti, per timeout di squillo o per perdita di connettività; lo stato è coerente su tutti i partecipanti e le risorse media sono rilasciate.
- **CA-R2.7** — Il sistema raccoglie metriche di qualità (latenza, jitter, perdita pacchetti) senza contenuti, per la diagnostica di `AF-09`.

**Dipendenze.** `R1`, `R5`, `R8`, `R9`, architettura di chiamata (`Q-03`).

### 3.4 R3 — Apertura elettroserratura

**Descrizione.** La serratura comandata dalla postazione esterna deve poter essere aperta da app, da web, dalla postazione portineria e da NFC autorizzato.

**Criteri di accettazione**

- **CA-R3.1** — L'Inquilino autenticato apre da app o web la serratura comandata dalla postazione esterna per il proprio appartamento; la Portineria apre il portone dalla propria postazione e l'Admin dalla propria interfaccia; il Visitatore apre con una credenziale NFC valida e non scaduta.
- **CA-R3.2** — L'autorizzazione è verificata al momento del comando, non solo al login: un Inquilino non può aprire per un altro appartamento, una credenziale revocata non apre e un device non associato non apre.
- **CA-R3.3** — Il comando di apertura produce un esito verificabile (inviato, eseguito, fallito) entro 2 secondi come obiettivo; se è disponibile un sensore di stato, l'interfaccia mostra lo stato aperto/chiuso.
- **CA-R3.4** — Il comportamento della serratura in assenza di alimentazione è configurato come fail-safe o fail-secure in fase di installazione, con indicazione esplicita all'Admin.
- **CA-R3.5** — Ogni apertura e ogni tentativo fallito sono registrati con attore, canale, appartamento, data/ora ed esito, senza credenziali o segreti (`R10`).
- **CA-R3.6** — L'apertura NFC usa una lista di credenziali memorizzata localmente e funziona senza WAN; quando il servizio è raggiungibile, le revoche si applicano entro 60 secondi. La validità offline e la scadenza delle credenziali sono configurabili.
- **CA-R3.7** — Dopo un numero configurabile di tentativi falliti, il device o la credenziale sono temporaneamente bloccati e l'evento è registrato; lo sblocco avviene per tempo o per azione dell'Admin.
- **CA-R3.8** — L'app richiede una sessione autenticata e, se il device lo supporta, può richiedere biometria o PIN prima di aprire; la configurazione è a cura dell'Inquilino.

**Dipendenze.** `R10`, `R11`, `AF-08`, `AF-10`, `Q-04`.

### 3.5 R4 — Messaggio di assenza

**Descrizione.** Se l'inquilino è indisponibile o non risponde, il visitatore deve poter registrare un breve messaggio di assenza che l'inquilino può ascoltare successivamente.

**Criteri di accettazione**

- **CA-R4.1** — La possibilità di registrare il messaggio è offerta quando l'inquilino è “non disponibile”, quando la chiamata è in “non disturbare” secondo la policy e quando la chiamata non riceve risposta entro il timeout.
- **CA-R4.2** — Il visitatore registra un messaggio audio di durata massima di 30 secondi, con possibilità di ascolto di anteprima, ripetizione e annullamento prima dell'invio.
- **CA-R4.3** — Il messaggio è memorizzato cifrato, associato all'appartamento e alla chiamata, ed è accessibile solo all'Inquilino e, per i metadati, all'Admin; la Portineria non accede al contenuto. Un eventuale accesso per obbligo legale è disciplinato da `Q-22`.
- **CA-R4.4** — L'Inquilino riceve una notifica sull'app e vede il messaggio nell'interfaccia web; la notifica non contiene il contenuto audio.
- **CA-R4.5** — La conservazione predefinita è di 30 giorni, configurabile dall'Admin; alla scadenza il messaggio è cancellato automaticamente. L'Inquilino può cancellarlo prima.
- **CA-R4.6** — Prima della registrazione il visitatore riceve un'informativa breve sul trattamento; se l'archiviazione non è disponibile, il sistema lo informa e non simula un invio riuscito.
- **CA-R4.7** — La versione 1.0 registra solo audio. La segreteria video con snapshot è `AF-03` e non è inclusa nella 1.0.
- **CA-R4.8** — Ogni registrazione, accesso e cancellazione è registrato come metadato in `R10`.

**Dipendenze.** `R5`, `R9`, `R10`, `AF-08`, `Q-04`.

### 3.6 R5 — Disponibilità e indisponibilità

**Descrizione.** Ogni profilo Inquilino deve poter dichiarare la propria disponibilità, con stato immediato e fasce orarie programmabili; lo stato determina il comportamento delle chiamate.

**Criteri di accettazione**

- **CA-R5.1** — Gli stati disponibili sono: **Disponibile**, **Non disponibile**, **Non disturbare**. Lo stato è per inquilino e per device, con precedenza al device quando è specificato.
- **CA-R5.2** — L'Inquilino può definire fasce settimanali (giorno e ora di inizio/fine) ed eccezioni puntuali per data; il fuso orario è quello dell'edificio.
- **CA-R5.3** — L'Inquilino può attivare un override immediato con durata (per esempio fino a fine giornata) e ritorno automatico alla programmazione.
- **CA-R5.4** — Lo stato è applicato dall'instradamento delle chiamate: “Non disponibile” attiva `R4`; “Non disturbare” attiva la policy configurata, che per impostazione predefinita non blocca le chiamate della Portineria (`D-10`).
- **CA-R5.5** — Lo stato e la programmazione sopravvivono al riavvio e alla sincronizzazione; l'Admin può modificarli per un inquilino, l'Inquilino solo per sé.
- **CA-R5.6** — La Portineria vede lo stato di disponibilità (non il motivo) per instradare la chiamata; gli altri inquilini non lo vedono.
- **CA-R5.7** — Ogni modifica di disponibilità è registrata in `R10` con attore, appartamento, stato precedente e nuovo stato.

**Dipendenze.** `R4`, `R6`, `R8`, `R9`, `AF-04`.

### 3.7 R6 — Funzioni di portineria

**Descrizione.** La postazione portineria deve poter ricevere le chiamate dalle postazioni esterne, chiamare gli appartamenti, inoltrare le chiamate e aprire il portone.

**Criteri di accettazione**

- **CA-R6.1** — La Portineria riceve le chiamate dalle postazioni esterne e vede la postazione chiamante e l'appartamento o la numerazione richiesti.
- **CA-R6.2** — La Portineria può chiamare un appartamento o una numerazione tramite ricerca o tastierino, con gli stessi stati di chiamata di `R1`.
- **CA-R6.3** — La Portineria può inoltrare una chiamata attiva a un inquilino e l'inquilino può chiedere di essere messo in contatto con la Portineria; l'inoltro è assistito (`D-15`) e, se l'inquilino non risponde, la chiamata torna alla Portineria.
- **CA-R6.4** — La Portineria apre il portone durante o dopo la chiamata, con esito e registrazione come in `R3`.
- **CA-R6.5** — Se più postazioni esterne chiamano contemporaneamente, la Portineria vede le chiamate in attesa e può rispondere in ordine; una chiamata non può essere persa silenziosamente.
- **CA-R6.6** — Se la Portineria non è presidiata, il sistema applica la policy configurata (inoltro, messaggio di assenza o risposta automatica); la policy è una questione aperta (`Q-08`).
- **CA-R6.7** — Le azioni della Portineria sono registrate in `R10`.

**Dipendenze.** `R2`, `R3`, `R5`, `R10`.

### 3.8 R7 — Standby e risveglio del display esterno

**Descrizione.** Il display della postazione esterna deve essere in standby con un'animazione a campo libero e deve risvegliarsi al rilevamento di una persona o al tocco.

**Criteri di accettazione**

- **CA-R7.1** — Dopo un periodo di inattività configurabile, il display mostra un'animazione a campo libero, non un'immagine statica, per ridurre il rischio di burn-in.
- **CA-R7.2** — Il display si risveglia al rilevamento di una persona nel raggio di rilevamento e al tocco dello schermo; il tempo di risveglio è un obiettivo di 500 ms.
- **CA-R7.3** — Luminosità e contrasto si adattano alla fascia giorno/notte; la modalità notturna non abbaglia e non perde leggibilità.
- **CA-R7.4** — Il sensore di presenza non memorizza immagini e non è usato per identificare le persone; attiva solo il risveglio e la diagnostica.
- **CA-R7.5** — Dopo un timeout di inattività il display torna allo stato di riposo.
- **CA-R7.6** — La tecnologia del sensore di presenza e il comportamento con illuminazione diretta del sole sono demandati a `docs/01-architecture.md`.

**Dipendenze.** Hardware della postazione esterna, `R1`.

### 3.9 R8 — Interfaccia web

**Descrizione.** Gli inquilini, la portineria e gli admin devono disporre di un'interfaccia web con le funzioni del proprio profilo.

**Criteri di accettazione**

- **CA-R8.1** — Il login è autenticato e l'interfaccia mostra solo le funzioni del profilo; un Inquilino non vede dati di altri appartamenti.
- **CA-R8.2** — L'Inquilino dispone di chiamate, apertura porta, disponibilità, messaggi di assenza e storico dei propri accessi; la Portineria dispone di chiamate, inoltro, apertura portone, log e stato; l'Admin dispone di configurazione, utenti, numerazioni, policy, log, OTA e diagnostica.
- **CA-R8.3** — L'interfaccia è responsive per desktop, tablet e smartphone e supporta le ultime due versioni dei browser principali (Chrome, Edge, Firefox, Safari).
- **CA-R8.4** — L'interfaccia web rispetta la base di accessibilità `NFR-06`: contrasto, navigazione da tastiera, etichette e ridimensionamento del testo.
- **CA-R8.5** — La sessione scade per inattività, il logout è esplicito e i token non sono esposti a script di terze parti.
- **CA-R8.6** — Se il browser non ha accesso a microfono o telecamera, la chiamata non parte e l'utente riceve istruzioni chiare; le altre funzioni restano disponibili.

**Dipendenze.** `R2`, `R3`, `R5`, `R10`, `R9`, `NFR-06`.

### 3.10 R9 — App mobile

**Descrizione.** L'app mobile deve permettere all'inquilino di ricevere le chiamate e il video in tempo reale, oltre alle funzioni del proprio profilo.

**Criteri di accettazione**

- **CA-R9.1** — L'app è disponibile per le versioni correnti di iOS e Android e riceve una notifica di chiamata anche con app in background o schermo bloccato.
- **CA-R9.2** — La notifica apre la schermata di risposta con video; se il sistema operativo supporta l'interfaccia di chiamata nativa, l'app la integra.
- **CA-R9.3** — Dopo la risposta, l'Inquilino vede il video, parla in full-duplex, può disattivare audio/video e chiudere la chiamata.
- **CA-R9.4** — Dall'app l'Inquilino apre la porta, imposta la disponibilità, consulta i messaggi di assenza e lo storico dei propri accessi.
- **CA-R9.5** — Se l'utente nega il permesso alle notifiche, l'app lo avvisa e resta utilizzabile in primo piano; la chiamata non è garantita in background.
- **CA-R9.6** — In 1.0 un account ha un solo device primario per le chiamate; ulteriori device che devono ricevere chiamate sono possibili solo con `AF-02` (`D-16`).
- **CA-R9.7** — Le credenziali sono conservate in modo sicuro e la disconnessione da un device revoca la sessione; la gestione di più device è aperta (`Q-07`).
- **CA-R9.8** — Gli aggiornamenti dell'app seguono i canali degli store; la policy è aperta (`Q-19`).

**Dipendenze.** `R2`, `R3`, `R5`, `R10`, `AF-02`, `Q-01`.

### 3.11 R10 — Log accessi e chiamate

**Descrizione.** Il sistema deve registrare accessi, chiamate, aperture, modifiche di configurazione e eventi di sicurezza, rendendoli consultabili all'Admin e alla Portineria secondo il profilo e all'Inquilino per i propri eventi.

**Criteri di accettazione**

- **CA-R10.1** — Sono registrati almeno: inizio/fine/esito delle chiamate, apertura serratura e tentativi, uso di credenziali NFC, modifiche a utenti/numerazioni/policy, login e logout, aggiornamenti OTA, allarmi e variazioni di disponibilità.
- **CA-R10.2** — Ogni evento contiene data/ora in UTC (visualizzata nel fuso locale), attore o profilo, appartamento, numerazione, device, canale, esito e identificativo di correlazione; non contiene media, password, token o altri segreti.
- **CA-R10.3** — I log sono filtrabili per data, appartamento, attore, tipo ed esito ed esportabili in CSV dall'Admin; la Portineria ha la vista operativa in sola lettura.
- **CA-R10.4** — L'Inquilino vede solo gli eventi che lo riguardano; non vede eventi di altri appartamenti.
- **CA-R10.5** — La conservazione predefinita dei log è di 12 mesi, configurabile dall'Admin; la cancellazione avviene per scadenza o per richiesta legittima dell'interessato (`AF-08`).
- **CA-R10.6** — I log sono protetti da modifica e cancellazione non autorizzate; ogni accesso ai log è a sua volta registrato.
- **CA-R10.7** — Il sistema sincronizza l'orologio via NTP e segnala la perdita di sincronizzazione.

**Dipendenze.** Tutti i requisiti che producono eventi, `AF-08`, `Q-04`.

### 3.12 R11 — Aggiornamento firmware OTA

**Descrizione.** Il firmware della postazione esterna e degli altri device aggiornabili deve poter essere aggiornato da remoto con immagine firmata e possibilità di rollback.

**Criteri di accettazione**

- **CA-R11.1** — L'immagine di aggiornamento è firmata e verificata prima dell'installazione; secure boot e flash encryption sono attivi su P4 e C6.
- **CA-R11.2** — L'Admin vede versione corrente, versione disponibile, note di rilascio e finestra di manutenzione, e approva l'aggiornamento.
- **CA-R11.3** — L'aggiornamento è distribuito a scaglioni; se il nuovo firmware non supera il controllo di salute, il dispositivo torna automaticamente alla versione precedente.
- **CA-R11.4** — Una perdita di alimentazione durante l'aggiornamento non rende il device inutilizzabile; l'aggiornamento riprende o il device resta sulla versione precedente.
- **CA-R11.5** — Non sono accettati firmware non firmati o downgrade non autorizzati; ogni aggiornamento è registrato in `R10`.
- **CA-R11.6** — App mobile e interfaccia web hanno canali di aggiornamento indipendenti dal firmware.

**Dipendenze.** `NFR-01`, `R10`, `R12`, `AF-09`.

### 3.13 R12 — Configurazione iniziale guidata

**Descrizione.** L'installatore o l'Admin deve essere guidato nella configurazione iniziale di connettività, numerazioni e utenti, con verifiche funzionali.

**Criteri di accettazione**

- **CA-R12.1** — La procedura guidata copre: lingua e fuso orario, connessione WiFi, SIM e APN LTE, registrazione al servizio, creazione o importazione degli appartamenti, creazione degli utenti, assegnazione delle numerazioni, test serratura, test chiamata e test NFC.
- **CA-R12.2** — Ogni passo valida i dati e non consente di proseguire con una configurazione incompleta, salvo modalità locale esplicita.
- **CA-R12.3** — La procedura è riprendibile dopo un'interruzione e può funzionare in locale, sincronizzando in seguito quando la connettività è disponibile.
- **CA-R12.4** — L'accesso alla configurazione richiede autenticazione Admin; il reset di fabbrica è protetto e richiede una conferma esplicita.
- **CA-R12.5** — La configurazione è esportabile e importabile per backup e ripristino; i segreti sono protetti e non compaiono in chiaro nell'export.
- **CA-R12.6** — Al termine la procedura mostra un riepilogo con esito dei test e le eventuali azioni mancanti.

**Dipendenze.** `R1`–`R11`, `NFR-01`, `NFR-03`.

---

## 4. Requisiti non funzionali e vincoli

I requisiti non funzionali derivano dai vincoli della costituzione di progetto. Non introducono decisioni di prodotto ulteriori; i valori numerici sono obiettivi da validare nel piano di test e, dove indicato, in architettura.

| ID | Area | Requisito | Verifica |
| --- | --- | --- | --- |
| NFR-01 | Sicurezza | Secure boot e flash encryption su P4 e C6; OTA firmato; TLS 1.3 su ogni canale; nessuna porta in ascolto non necessaria; credenziali mai nel repository o nei log. | Revisione di sicurezza, test di penetrazione, test OTA. |
| NFR-02 | Privacy e GDPR | Base giuridica del trattamento video, informativa, minimizzazione, retention configurabile, diritti dell'interessato, DPIA dove necessaria; nessun contenuto multimediale nei log. | Revisione legale, test di cancellazione ed esportazione. |
| NFR-03 | Disponibilità e continuità | L'apertura NFC e le funzioni locali essenziali funzionano senza WAN; LTE Cat-4 è il WAN principale; il tampone batteria garantisce le funzioni minime durante un blackout (`AF-10`). | Test di rete degradata e blackout. |
| NFR-04 | Prestazioni | Avvio chiamata ≤ 3 s al 95° percentile; latenza audio ≤ 200 ms; video 720p30 adattivo; risposta UI ≤ 200 ms; risveglio display ≤ 500 ms; comando serratura ≤ 2 s. | Test di carico e misura in campo. |
| NFR-05 | Ambiente e meccanica | Involucro AISI 316L da 3 mm, IP54, IK09, range -20 °C … +55 °C, viti non visibili, fissaggio antivandalo, anti-appannamento della telecamera. | Test di laboratorio e certificazione. |
| NFR-06 | Accessibilità | Web conforme WCAG 2.1 AA come base; font ingrandibili fino al 200%; contrasto ≥ 4,5:1; navigazione da tastiera; etichette leggibili. TTS e ulteriori lingue in `AF-07`. | Audit di accessibilità e test con utenti. |
| NFR-07 | Compatibilità | Ultime due versioni di Chrome, Edge, Firefox e Safari; versioni correnti di iOS e Android. | Matrice di test browser e device. |
| NFR-08 | Capacità | Fino a 99 appartamenti e 9 numerazioni per appartamento nella 1.0, coerentemente con §6; numero di postazioni esterne e chiamate concorrenti da definire (`Q-14`). | Test di configurazione massiva. |
| NFR-09 | Manutenibilità | Firmware modulare con componenti condivisi P4/C6; diagnostica, log, export/import della configurazione; aggiornamenti con rollback. | Revisione architetturale e test di ripristino. |
| NFR-10 | Conformità normativa | Marcatura CE: RED 2014/53/EU, EMC 2014/30/EU, LVD 2014/35/EU; EN 50133-1 per il controllo accessi; EN 50471 dove applicabile; GDPR. | Fascicolo tecnico e prove di conformità. |
| NFR-11 | Usabilità | Interfaccia in italiano; un visitatore avvia una chiamata in non più di tre azioni dalla schermata di riposo; messaggi di errore comprensibili e azionabili. | Test di usabilità. |
| NFR-12 | Alimentazione | Alimentazione da bus condominiale o alimentatore locale, con protezione e backup; pilota elettroserratura fail-safe e fail-secure con feedback di stato. | Test elettrici e di continuità. |

---

## 5. Valutazione delle dieci funzioni aggiuntive

### 5.1 Criteri di valutazione

Ogni funzione è valutata rispetto a:

- **valore per l'utente o per l'esercizio** — riduce attrito, aumenta sicurezza o differenzia il prodotto;
- **dimensionamento** — `S` (piccola, poche aree e nessun nuovo hardware), `M` (media, più aree o un nuovo modello dati), `L` (grande, nuovo hardware, certificazione o impatto legale rilevante);
- **rischio** — privacy, sicurezza, hardware, certificazione, costi ricorrenti;
- **dipendenze** — requisiti e documenti da cui dipende;
- **decisione** — adotta in 1.0, adotta in 1.1, rinvia, non adotta in 1.x.

La decisione complessiva è coerente con il principio di non lasciare scelte implicite: ogni funzione ha una collocazione esplicita.

### 5.2 Sintesi

| ID | Funzione | Valore | Dimensionamento | Rischio principale | Decisione | Release |
| --- | --- | --- | --- | --- | --- | --- |
| AF-01 | QR/NFC temporaneo per ospiti e corrieri | Alto | M | Revoca offline e condivisione del codice | Adotta | 1.1 |
| AF-02 | Squillo in parallelo su più device | Medio | S | Privacy e carico notifiche | Adotta | 1.1 |
| AF-03 | Segreteria video con notifica push e snapshot | Alto | L | Privacy, storage, retention | Rinvia | 2.0 |
| AF-04 | Modalità non disturbare e fasce orarie | Alto | S | Chiamate urgenti bloccate | Adotta | 1.0 |
| AF-05 | Rilevamento atti vandalici con allarme e snapshot | Medio | M | Hardware assente e falsi positivi | Adotta con condizioni | 1.1 |
| AF-06 | Integrazione Matter / Home Assistant | Medio | L | Certificazione e superficie d'attacco | Non adotta in 1.x | — |
| AF-07 | Accessibilità: font, contrasto, TTS, lingue | Alto | M | Qualità traduzioni e TTS cloud | Adotta per gradi | 1.0 / 1.1 |
| AF-08 | Privacy by design | Obbligatorio | M | Non conformità GDPR | Adotta | 1.0 |
| AF-09 | Diagnostica remota e stato impianto | Alto | M | Accesso remoto non sicuro | Adotta per gradi | 1.0 / 1.1 |
| AF-10 | Tampone batteria e funzionamento degradato | Alto | L | Costo, ingombro, invecchiamento | Adotta | 1.0 |

### 5.3 AF-01 — QR/NFC temporaneo per ospiti e corrieri

**Descrizione.** L'Inquilino o l'Admin emette un permesso temporaneo, sotto forma di QR o credenziale NFC, con scadenza e numero di utilizzi; il permesso è revocabile e viene validato dalla postazione esterna.

**Valore.** Riduce il carico della portineria per corrieri e ospiti, evita la condivisione di un codice permanente e lascia una traccia verificabile. È particolarmente utile per le consegne e per gli ospiti di breve durata.

**Dimensionamento.** `M`. Richiede un nuovo modello di permesso (identificativo, appartamento, validità, utilizzi, stato), l'emissione da web/app, la validazione locale sulla postazione, la sincronizzazione delle revoche e l'audit. Dipende da `R3`, `R10`, `R8`/`R9`.

**Rischi e mitigazioni.** Il QR può essere fotografato e condiviso: mitigare con scadenza breve, uso singolo o limite di utilizzi, revoca e audit. La revoca offline può arrivare in ritardo: la postazione usa l'ultima lista sincronizzata e rifiuta i permessi scaduti. Il permesso non deve contenere dati personali non necessari.

**Decisione.** **Adotta in 1.1.** La 1.0 copre il caso con l'apertura manuale della portineria; la funzione è ad alto valore ma non è necessaria per il primo impianto e richiede il modello di revoca già collaudato con `R3`.

**Requisiti impattati.** `R3`, `R10`, `R8`, `R9`, `AF-08`.

### 5.4 AF-02 — Squillo in parallelo su più device

**Descrizione.** Una chiamata a un appartamento o a una numerazione fa squillare in parallelo tutti i device associati e disponibili; la prima risposta vince e gli altri smettono.

**Valore.** Aumenta la probabilità di risposta per famiglie con più persone e più device, senza costringere a ricordare quale device è “primario”.

**Dimensionamento.** `S`. Richiede un modello di gruppo di squillo, l'invio della notifica a più device, l'arbitraggio della prima risposta e l'aggiornamento dello stato di disponibilità. Dipende da `R2`, `R5`, `R9`.

**Rischi e mitigazioni.** Tutti i device dell'appartamento vedono la chiamata: è accettabile perché appartengono allo stesso nucleo, ma deve essere attivabile per singolo device. Un carico eccessivo di notifiche può consumare batteria: limitare ai device disponibili e rispettare `R5`. La corsa tra risposte è risolta lato servizio con un identificativo di chiamata.

**Decisione.** **Adotta in 1.1.** La 1.0 usa il device primario e il fallback di §6.5; lo squillo parallelo è un miglioramento a basso costo ma non necessario per il primo rilascio.

**Requisiti impattati.** `R2`, `R5`, `R9`, `R10`.

### 5.5 AF-03 — Segreteria video con notifica push e snapshot

**Descrizione.** Estende `R4` con un messaggio video, una notifica push con snapshot e la riproduzione della registrazione dall'app o dal web.

**Valore.** Offre al visitatore un canale più ricco e all'inquilino un contesto visivo immediato; utile per consegne e visite. Aumenta la percezione di sicurezza.

**Dimensionamento.** `L`. Richiede storage per video (locale o cloud), cifratura, retention, notifiche push con immagine, riproduzione, cancellazione e un impatto privacy rilevante. Dipende da `R4`, `R9`, `AF-08` e da una decisione legale su base giuridica e retention (`Q-04`, `Q-16`).

**Rischi e mitigazioni.** Il video di persone non coinvolte e la conservazione prolungata sono i rischi principali: mitigare con registrazione opt-in, durata breve, cancellazione automatica, cifratura e accesso limitato. Lo storage cloud aumenta costi e superficie d'attacco: preferire, se possibile, conservazione locale con accesso remoto cifrato.

**Decisione.** **Rinvia alla 2.0.** La 1.0 registra solo audio (`CA-R4.7`), che copre il requisito con un rischio privacy molto inferiore. La segreteria video va ripresa dopo le decisioni legali e dopo aver misurato l'uso reale dei messaggi audio.

**Requisiti impattati.** `R4`, `R9`, `R10`, `AF-08`.

### 5.6 AF-04 — Modalità non disturbare e fasce orarie

**Descrizione.** L'Inquilino imposta fasce orarie e una modalità non disturbare per device o per profilo; le chiamate dei visitatori sono silenziate o deviate secondo la policy, mentre la Portineria può avere un trattamento preferenziale.

**Valore.** Evita molestie e chiamate in ore sgradite, rende `R5` realmente utilizzabile e riduce l'abbandono dell'app. È una funzione attesa in un prodotto domestico.

**Dimensionamento.** `S`. Riusa lo scheduler di `R5`, aggiunge la policy di instradamento e l'interfaccia di configurazione. Dipende da `R5`.

**Rischi e mitigazioni.** Un'emergenza o una chiamata della Portineria non deve essere bloccata per errore: la policy predefinita consente alla Portineria di chiamare anche in DND (`D-10`), con possibilità di disattivare l'eccezione. Le fasce sono visualizzate chiaramente e l'override è immediato.

**Decisione.** **Adotta in 1.0**, integrata con `R5`. Il costo è basso e la funzione è parte dell'esperienza minima dell'inquilino.

**Requisiti impattati.** `R5`, `R4`, `R6`, `R8`, `R9`.

### 5.7 AF-05 — Rilevamento atti vandalici

**Descrizione.** Un accelerometro rileva urti o tentativi di manomissione della postazione esterna; il sistema registra uno snapshot, genera un allarme verso Portineria e Admin e, se previsto, attiva una sirena locale.

**Valore.** Aumenta la deterrenza e fornisce evidenza in caso di danno. È coerente con la vocazione antivandalica dell'involucro.

**Dimensionamento.** `M`, più il costo hardware. L'accelerometro non è elencato nella distinta base della costituzione di progetto: va aggiunto in `hardware/bom.csv` e validato meccanicamente. Richiede soglie di rilevamento, snapshot, instradamento allarme, registrazione e gestione dei falsi positivi. Dipende da `R10`, `AF-09`.

**Rischi e mitigazioni.** Falsi positivi da vento, porte o urti normali: usare soglie configurabili, conferma su più eventi e un periodo di silenzio. Lo snapshot coinvolge persone nel vano scala: trattarlo come dato personale, con retention breve e accesso limitato (`AF-08`). La sirena locale può essere fonte di disturbo: prevederla come opzione.

**Decisione.** **Adotta in 1.1, condizionatamente all'inserimento dell'accelerometro nella BOM.** Se l'hardware non viene aggiunto, la funzione resta in backlog e non blocca la 1.0.

**Requisiti impattati.** `R10`, `AF-09`, `NFR-05`, `AF-08`.

### 5.8 AF-06 — Integrazione Matter / Home Assistant

**Descrizione.** Espone lo stato della serratura, della chiamata e dell'impianto a un ecosistema Matter o a Home Assistant, per scenari domestici (luci, notifiche, automazioni).

**Valore.** Aumenta l'attrattiva per utenti evoluti e consente automazioni con luci e scenari. Non è una funzione richiesta dalla maggioranza degli inquilini.

**Dimensionamento.** `L`. Richiede stack Matter, certificazione, sicurezza, test di interoperabilità e un confine chiaro tra impianto citofonico e domotica. La disponibilità di 802.15.4 sul C6 rende la cosa tecnicamente possibile, ma la certificazione e il mantenimento sono onerosi.

**Rischi e mitigazioni.** La superficie d'attacco cresce e un errore di configurazione domotica può compromettere la sicurezza dell'accesso. Se la funzione viene ripresa, va limitata a stati e comandi non critici, con autorizzazione esplicita e audit. In alternativa, valutare un'API aperta e documentata (`Q-10`), più leggera della certificazione Matter.

**Decisione.** **Non adotta in 1.x.** Il prodotto deve prima consolidare chiamata, accesso e privacy. La funzione è rivalutabile in una release successiva o come integrazione opzionale tramite API.

**Requisiti impattati.** `R3`, `R10`, `NFR-01`, `NFR-09`.

### 5.9 AF-07 — Accessibilità

**Descrizione.** Font grandi, alto contrasto, sintesi vocale e più lingue per display, web e app.

**Valore.** Rende il prodotto utilizzabile da persone anziane, ipovedenti o non italofone; è anche un requisito di qualità e di mercato. In molti condomini la popolazione è più anziana e l'accessibilità è un differenziatore concreto.

**Dimensionamento.** `M`, divisibile in due parti:

- **base 1.0** — font ingrandibili, alto contrasto, etichette chiare, navigazione da tastiera, layout responsive; costo contenuto e riuso del design system;
- **avanzata 1.1** — sintesi vocale, più lingue, sottotitoli e lettura dei messaggi.

Dipende dal design system (`docs/03-ux-ui.md`), dal framework di internazionalizzazione, dal livello di accessibilità e dalle lingue richieste (`Q-20`) e, per il TTS, da una scelta locale/cloud (`Q-11`).

**Rischi e mitigazioni.** Il TTS cloud introduce dipendenza di rete e possibile trattamento di testo; preferire TTS locale dove la qualità è sufficiente. Le traduzioni automatiche vanno riviste. L'accessibilità non deve essere un tema solo web: display e app seguono gli stessi principi.

**Decisione.** **Adotta in 1.0 la parte base; 1.1 la sintesi vocale e le ulteriori lingue.** La base è poco costosa e va progettata subito; la parte avanzata richiede scelte tecniche e non blocca la 1.0.

**Requisiti impattati.** `R8`, `R9`, `R1`, `R7`, `NFR-06`.

### 5.10 AF-08 — Privacy by design

**Descrizione.** Mascheramento selettivo del video (zone private), retention configurabile e cancellazione su richiesta per video, messaggi e log.

**Valore.** Non è un'opzione: è un requisito di conformità GDPR e un elemento di fiducia. Il sistema tratta video di visitatori e inquilini, quindi la privacy va progettata, non aggiunta.

**Dimensionamento.** `M`. Richiede zone di mascheramento nella pipeline video, job di retention, procedura di cancellazione ed esportazione dei dati, audit delle richieste e una DPIA. Dipende da `R4`, `R10`, `R2`, `Q-04`.

**Rischi e mitigazioni.** Una retention mal configurata o un accesso non autorizzato ai contenuti sono i rischi principali. Mitigare con default prudenti, cifratura, accesso per ruolo, log delle consultazioni e revisione legale. Il mascheramento non deve degradare la chiamata: va applicato alla registrazione o alla visualizzazione, non necessariamente al flusso live.

**Decisione.** **Adotta in 1.0 come requisito obbligatorio.** Le singole durate e basi giuridiche restano da validare (`Q-04`), ma il meccanismo deve esistere dal primo rilascio.

**Requisiti impattati.** `R2`, `R4`, `R10`, `NFR-02`.

### 5.11 AF-09 — Diagnostica remota e stato dell'impianto

**Descrizione.** L'Admin e la Portineria vedono stato di alimentazione, rete, serratura, temperatura, versione firmware e ultimi eventi; l'Admin riceve avvisi proattivi e può avviare test diagnostici.

**Valore.** Riduce i tempi di intervento, permette di distinguere un guasto di rete da un guasto hardware e migliora la manutenzione. È un requisito operativo per un prodotto installato in campo.

**Dimensionamento.** `M`. Richiede telemetria, dashboard, soglie di allarme, conservazione dei dati e un accesso remoto sicuro senza porte in ascolto non necessarie. Dipende da `R10`, `R11`, `NFR-01`.

**Rischi e mitigazioni.** L'accesso remoto è una superficie d'attacco: deve essere autenticato, autorizzato, registrato e senza accesso ai contenuti multimediali. I dati di telemetria non devono diventare profiling degli inquilini.

**Decisione.** **Adotta in 1.0 nella versione minima** (stato di rete, alimentazione, serratura, versione firmware e avvisi); **1.1 la versione completa** (log remoti, test guidati, storico). La versione minima è necessaria per gestire gli impianti reali.

**Requisiti impattati.** `R10`, `R11`, `NFR-01`, `NFR-09`.

### 5.12 AF-10 — Tampone batteria e funzionamento degradato

**Descrizione.** Un tampone batteria mantiene operative le funzioni essenziali durante un blackout: apertura serratura, segnalazione di stato e, se la rete lo consente, chiamata di emergenza verso la Portineria.

**Valore.** Un citofono che non apre durante un blackout è inaccettabile per la sicurezza dell'edificio. La funzione ha valore alto, anche se il costo hardware è significativo.

**Dimensionamento.** `L` sul lato hardware. Richiede batteria, circuito di ricarica, gestione della commutazione, monitoraggio della carica e un comportamento software degradato esplicito. Dipende da `docs/01-architecture.md` e dalla BOM. La durata minima e le funzioni da mantenere sono aperte (`Q-12`).

**Rischi e mitigazioni.** Costo, ingombro, calore e invecchiamento della batteria. Mitigare con una chimica adeguata, gestione termica, diagnostica della salute della batteria e un avviso preventivo. Il sistema deve dichiarare chiaramente quali funzioni sono disponibili a batteria e per quanto tempo.

**Decisione.** **Adotta in 1.0**, con obiettivo minimo di 30 minuti per apertura serratura e chiamata di emergenza, da confermare in architettura. Il funzionamento degradato deve essere progettato insieme all'alimentazione, non aggiunto dopo.

**Requisiti impattati.** `R3`, `R6`, `NFR-03`, `NFR-12`, `AF-09`.

---

## 6. Numerazione

### 6.1 Principi

La numerazione deve essere:

- **leggibile e componibile** — un numero breve, senza separatori, che un visitatore possa digitare o dettare;
- **stabile** — il numero di una persona o di un device non cambia senza un'azione esplicita dell'Admin;
- **non ambigua** — un numero identifica un solo bersaglio nel piano di numerazione;
- **persistente** — la mappa sopravvive ai riavvii e ai blackout;
- **configurabile** — l'Admin gestisce appartamenti, utenti, device e associazioni;
- **tracciabile** — ogni modifica è registrata e i log conservano l'associazione valida al momento dell'evento.

### 6.2 Formato

Il piano di numerazione della release 1.0 usa **due cifre per l'appartamento** e **una cifra per il progressivo**:

- **Appartamento (`A`)** — intero da 1 a 99, scritto con due cifre nel piano: `01`, `05`, `30`, `99`.
- **Progressivo (`P`)** — intero da 1 a 9, che identifica una persona o un device dell'appartamento.
- **Numerazione (`N`)** — `N = 10 × A + P`, scritta con tre cifre: `301`, `302`, `051`, `999`.
- **Numero dell'appartamento componibile** — `A` scritto con due cifre: `30`, `05`. Chiamare l'appartamento fa squillare il device primario.
- **Numero riservato** — `0` chiama la Portineria e non è mai una numerazione di appartamento.

La relazione è biunivoca: da `N` si ricava `A = N / 10` (parte intera) e `P = N mod 10`. Poiché `P` è una sola cifra e non può essere `0`, un numero valido di tre cifre è sempre una numerazione e un numero valido di una o due cifre è sempre un appartamento o la Portineria; i numeri di tre cifre che terminano in `0` non sono validi. Questo elimina l'ambiguità tra “appartamento 30” e “numerazione 301”.

**Esempi richiesti**

| Numero | Significato |
| --- | --- |
| **30** | Appartamento 30; chiama il device primario dell'appartamento. |
| **301** | Prima numerazione dell'appartamento 30, per esempio la moglie; chiama il device assegnato. |
| **302** | Seconda numerazione dell'appartamento 30, per esempio la figlia; chiama il device assegnato. |
| **303** | Terza numerazione dell'appartamento 30; se non è assegnata, la chiamata ricade sull'appartamento 30. |
| **051** | Prima numerazione dell'appartamento 05. |
| **011** | Prima numerazione dell'appartamento 01. |
| **999** | Nona numerazione dell'appartamento 99; è il valore massimo del piano 1.0. |
| **0** | Portineria. |

**Regola di digitazione.** La lunghezza del numero decide il namespace: `11` è l'appartamento 11, mentre `011` è la numerazione 1 dell'appartamento 01. La directory e la ricerca per nome evitano l'ambiguità; l'interfaccia mostra sempre il numero completo con lo zero iniziale per le numerazioni degli appartamenti 01–09.

**Esempio completo.** Nel condominio, l'appartamento 30 ha tre numerazioni:

- `301` assegnata alla moglie, sul suo smartphone;
- `302` assegnata alla figlia, sul suo smartphone;
- `303` non assegnata.

Il visitatore digita `301`: squilla lo smartphone della moglie. Se la moglie non risponde, la chiamata non passa automaticamente al device primario: dopo il timeout il visitatore può lasciare un messaggio (`R4`). Se il visitatore digita `30`, squilla il device primario dell'appartamento 30. Se digita `303`, la numerazione non è assegnata e la chiamata ricade sull'appartamento 30, cioè sul device primario. Se il visitatore digita `0`, chiama la Portineria.

### 6.3 Perché due cifre per l'appartamento

La larghezza fissa evita un'ambiguità concreta: con la sola concatenazione variabile, l'appartamento 5 con progressivo 1 produrrebbe `51`, che è anche il numero dell'appartamento 51. Il piano a due cifre normalizza l'appartamento 5 in `05` e produce `051`, distinto da `51` (appartamento 51) e da `511` (numerazione 1 dell'appartamento 51).

La scelta ha un costo: il limite di 99 appartamenti e la necessità di mostrare `05` per l'appartamento 5. Entrambi sono accettabili per la 1.0 e sono dichiarati come limiti espliciti; l'estensione è in `Q-05`.

### 6.4 Regole di assegnazione

- **NA-01** — Ogni numerazione è assegnata a **un solo device** e a **un solo profilo**. Un device può avere al più una numerazione.
- **NA-02** — Ogni appartamento ha un **device primario**, configurabile dall'Admin. Il device primario può avere una propria numerazione (per esempio `301`) e in quel caso sia `30` sia `301` chiamano lo stesso device.
- **NA-03** — Un appartamento può avere da 0 a 9 numerazioni assegnate; le numerazioni non assegnate restano slot liberi e non sono chiamabili come device.
- **NA-04** — La mappa `numerazione → device → profilo` è modificabile solo dall'Admin; l'Inquilino non può riassegnare la propria numerazione.
- **NA-05** — La riassegnazione di una numerazione è consentita con audit; i log conservano l'associazione valida al momento dell'evento, non solo quella corrente.
- **NA-06** — La dismissione di una numerazione non cancella la storia: la numerazione passa a “ritirata” e non è riutilizzabile finché l'Admin non la riapre esplicitamente.
- **NA-07** — Un device può essere rimosso solo dopo aver liberato la numerazione o averla riassegnata.

### 6.5 Instradamento e fallback

La seguente tabella definisce il comportamento per ogni chiamata. È la specifica del principio “una numerazione non assegnata ricade sull'appartamento”.

| Numero chiamato | Stato | Azione |
| --- | --- | --- |
| `30` (appartamento) | Appartamento esistente e device primario raggiungibile | Squilla il device primario. |
| `30` (appartamento) | Appartamento esistente e device primario non raggiungibile | Applica la policy dell'appartamento: `AF-02` se attivo, altrimenti messaggio di assenza (`R4`). |
| `301` (numerazione) | Assegnata, device raggiungibile e disponibile | Squilla il device assegnato. |
| `301` (numerazione) | Assegnata, device raggiungibile ma “non disponibile” o “non disturbare” | Applica `R5`; con “non disponibile” attiva `R4`; con DND segue `D-10`. |
| `301` (numerazione) | Assegnata ma device non raggiungibile | Ricade sull'appartamento 30: squilla il device primario; se non raggiungibile, `R4`. |
| `303` (numerazione) | Non assegnata | Ricade sull'appartamento 30: squilla il device primario; se non raggiungibile, `R4`. |
| `301` (numerazione) | Appartamento 30 inesistente | Errore esplicito, nessuna chiamata. |
| `0` | Portineria raggiungibile | Squilla la postazione portineria. |
| `0` | Portineria non raggiungibile | Messaggio esplicito; nessun fallback automatico a un inquilino. |
| Numero non valido | Qualsiasi | Errore esplicito con possibilità di correggere. |

**Regola di precedenza.** Se la numerazione è assegnata e il device è raggiungibile, la chiamata non “passa” mai all'appartamento per scelta del sistema: solo la mancata raggiungibilità attiva il fallback; l'indisponibilità segue `R5` e porta a `R4`. Questo evita che una chiamata a una persona specifica squilli per errore su un altro device.

### 6.6 Persistenza, ciclo di vita e audit

La mappa è memorizzata localmente sulla postazione esterna e sincronizzata con il servizio. Deve sopravvivere ai riavvii e ai blackout; è inclusa nell'export/import della configurazione (`CA-R12.5`) e nel backup. Ogni modifica è atomica: una configurazione invalida non viene applicata parzialmente.

```mermaid
stateDiagram-v2
    [*] --> Libera
    Libera --> Assegnata: Assegnazione a device e profilo
    Assegnata --> Attiva: Device registrato
    Attiva --> Sospesa: Device offline o sospeso
    Sospesa --> Attiva: Device di nuovo raggiungibile
    Attiva --> Riassegnata: Cambio device o profilo
    Riassegnata --> Attiva: Nuova assegnazione attiva
    Attiva --> Ritirata: Dismissione
    Ritirata --> [*]
```

- **Libera** — slot disponibile, non chiamabile come device.
- **Assegnata** — associazione registrata ma device non ancora attivo.
- **Attiva** — device registrato e chiamabile.
- **Sospesa** — device temporaneamente non raggiungibile o sospeso dall'Admin.
- **Riassegnata** — associazione modificata, in attesa di attivazione.
- **Ritirata** — numerazione dismessa, conservata per storico.

### 6.7 Validazione

L'Admin non può salvare una configurazione che violi una delle seguenti regole:

- **NV-01** — Appartamento tra 1 e 99; progressivo tra 1 e 9; numerazione risultante tra 011 e 999.
- **NV-02** — Numerazione unica nel piano; nessun duplicato.
- **NV-03** — Appartamento esistente e attivo.
- **NV-04** — Device esistente, registrato e appartenente allo stesso appartamento.
- **NV-05** — Profilo compatibile con il device e con l'appartamento.
- **NV-06** — Nessun uso del numero `0` o di numeri riservati.
- **NV-07** — Massimo 9 numerazioni assegnate per appartamento.
- **NV-08** — Un device non può essere assegnato a più numerazioni.

In caso di errore, l'Admin vede il motivo, la configurazione precedente resta attiva e l'operazione non viene registrata come riuscita.

### 6.8 Numeri riservati e casi limite

- `0` è riservato alla Portineria.
- Non sono validi i numeri di tre cifre con progressivo `0` (per esempio `010`, `300`, `990`) e i numeri da `001` a `009`, che avrebbero appartamento `00`. Gli appartamenti da 1 a 9 usano `01`–`09`. Eventuali usi futuri di questi numeri richiedono una decisione esplicita.
- Un appartamento senza device primario non è chiamabile: l'Admin deve configurarlo prima dell'attivazione.
- Un appartamento senza numerazioni è comunque chiamabile tramite il numero dell'appartamento, se ha un device primario.
- Un device appartenente a un appartamento non può essere associato a un altro appartamento senza prima essere rimosso.

### 6.9 Alternative scartate

| Alternativa | Perché è stata scartata |
| --- | --- |
| Numerazione con separatore (`30.1`, `30/1`) | Il brief richiede numeri senza separatori; il separatore complica la digitazione e la dettatura. |
| Concatenazione a larghezza variabile (`5` + `1` = `51`) | È ambigua rispetto all'appartamento 51 e rende impossibile distinguere i due significati senza un contesto. |
| Progressivo a due cifre (`3001`, `3002`) | Non corrisponde agli esempi richiesti (`301`, `302`) e allunga il numero. |
| Numerazione globale progressiva (`1`, `2`, `3`, …) | Perde il legame con l'appartamento e rende difficile ragionare per unità abitativa. |
| Numerazione alfanumerica (`3A`, `12/B`) | Non è supportata dal piano 1.0; resta una questione aperta (`Q-05`). |
| Più di nove numerazioni per appartamento | Il progressivo a una cifra non lo consente; l'estensione richiede una migrazione (`Q-06`). |

---

## 7. Casi d'uso

### 7.1 Convenzioni

I casi d'uso descrivono il comportamento osservabile dal punto di vista dell'attore. Non prescrivono l'implementazione. Ogni caso indica attore, requisiti coperti, precondizioni, flusso principale, flussi alternativi e postcondizioni. I casi contrassegnati “rinviato” descrivono funzioni non incluse nella 1.0 e servono a fissare il perimetro.

### 7.2 Diagramma di contesto

```mermaid
flowchart LR
    V["Visitatore"] --> PE["Postazione esterna"]
    TEN["Inquilino"] --> APP["App mobile"]
    TEN --> WEB["Interfaccia web"]
    PT["Portineria"] --> PS["Postazione portineria"]
    AD["Admin"] --> WEB
    PE --> S["Servizio"]
    APP --> S
    WEB --> S
    PS --> S
    S --> PE
    S --> APP
    S --> WEB
    S --> PS
```

### 7.3 Flusso principale di una chiamata

```mermaid
sequenceDiagram
    autonumber
    actor V as Visitatore
    participant PE as Postazione esterna
    participant S as Servizio
    participant D as Device inquilino
    V->>PE: Digita 301
    PE->>S: Richiesta chiamata (appartamento 30, numerazione 301)
    S->>D: Notifica chiamata
    D-->>S: Risposta
    S-->>PE: Chiamata accettata
    PE->>D: Audio e video
    D->>S: Comando apertura porta
    S->>PE: Apertura serratura
    PE-->>D: Esito apertura
    D->>S: Fine chiamata
    S-->>PE: Chiamata terminata
```

### 7.4 Profilo Admin

#### UC-AD-01 — Configurare l'impianto al primo avvio

- **Attore:** Admin (installatore).
- **Requisiti:** `R12`, `R11`, `NFR-01`, `NFR-03`.
- **Precondizioni:** postazione alimentata, Admin autenticato, connettività disponibile o modalità locale.
- **Trigger:** primo avvio o reset di fabbrica.
- **Flusso principale:**
  1. L'Admin imposta lingua, fuso orario e nome dell'edificio.
  2. Configura WiFi e, se presente, SIM e APN LTE.
  3. Registra la postazione al servizio.
  4. Crea o importa gli appartamenti e i relativi device primari.
  5. Crea gli utenti e assegna i profili.
  6. Configura le numerazioni secondo §6.
  7. Esegue i test di serratura, chiamata, NFC e connettività.
  8. Conferma e salva la configurazione; esporta il backup.
- **Flussi alternativi:** connettività assente → configurazione locale e sincronizzazione successiva; test fallito → diagnosi guidata e ripetizione del passo; dati importati non validi → elenco degli errori e nessuna applicazione parziale.
- **Postcondizioni:** impianto operativo, configurazione persistente, backup disponibile, eventi registrati.

#### UC-AD-02 — Gestire utenti, profili e appartamenti

- **Attore:** Admin.
- **Requisiti:** `R12`, `R8`, `AA-01`–`AA-06`.
- **Precondizioni:** Admin autenticato.
- **Trigger:** assunzione, trasloco, cambio inquilino, nuovo device.
- **Flusso principale:**
  1. L'Admin cerca l'utente o l'appartamento.
  2. Crea o modifica l'utente, il profilo e l'associazione all'appartamento.
  3. Assegna o revoca i device.
  4. Salva e verifica l'effetto.
- **Flussi alternativi:** l'utente è l'ultimo Admin → operazione bloccata; l'appartamento ha già il numero massimo di numerazioni → errore; l'utente ha sessioni attive → revoca delle sessioni.
- **Postcondizioni:** utente aggiornato, accessi coerenti, audit registrato.

#### UC-AD-03 — Gestire numerazioni e associazioni

- **Attore:** Admin.
- **Requisiti:** `R1`, §6, `R10`.
- **Precondizioni:** appartamento e device esistono.
- **Trigger:** nuovo inquilino, nuovo device, cambio numero.
- **Flusso principale:**
  1. L'Admin seleziona l'appartamento.
  2. Aggiunge o modifica una numerazione.
  3. Assegna device e profilo.
  4. Il sistema valida le regole `NV-01`–`NV-08`.
  5. L'Admin conferma; la mappa è salvata e sincronizzata.
- **Flussi alternativi:** conflitto di numerazione → errore e proposta dello slot libero; device di altro appartamento → rifiuto; limite di nove numerazioni → rifiuto.
- **Postcondizioni:** mappa aggiornata, device raggiungibile dalla nuova numerazione, evento registrato.

#### UC-AD-04 — Gestire credenziali NFC e policy di accesso

- **Attore:** Admin.
- **Requisiti:** `R3`, `R10`, `AF-08`.
- **Precondizioni:** appartamento e utente esistono.
- **Trigger:** nuovo badge, smarrimento, revoca, cambio policy.
- **Flusso principale:**
  1. L'Admin crea o associa una credenziale a un utente o a un appartamento.
  2. Imposta validità e policy di accesso.
  3. Sincronizza la postazione esterna.
  4. Verifica l'esito della sincronizzazione.
- **Flussi alternativi:** credenziale duplicata → rifiuto; revoca offline → la postazione applica la lista locale e sincronizza appena possibile.
- **Postcondizioni:** credenziale attiva o revocata, audit registrato.

#### UC-AD-05 — Consultare log e audit

- **Attore:** Admin, Portineria in sola lettura.
- **Requisiti:** `R10`, `AF-08`.
- **Precondizioni:** autenticazione e permesso di lettura.
- **Trigger:** verifica di un accesso, reclamo, controllo periodico.
- **Flusso principale:**
  1. L'attore filtra per data, appartamento, tipo ed esito.
  2. Apre il dettaglio di un evento.
  3. Esporta in CSV se autorizzato.
- **Flussi alternativi:** nessun risultato → messaggio; richiesta oltre il periodo di retention → dati non disponibili; accesso a dati di altri appartamenti → negato.
- **Postcondizioni:** consultazione registrata; nessuna modifica ai log.

#### UC-AD-06 — Distribuire un aggiornamento firmware

- **Attore:** Admin.
- **Requisiti:** `R11`, `NFR-01`, `R10`.
- **Precondizioni:** nuova versione firmata disponibile, Admin autenticato.
- **Trigger:** rilascio di sicurezza o funzionale.
- **Flusso principale:**
  1. L'Admin vede versione corrente e disponibile.
  2. Seleziona la finestra di manutenzione e i device destinatari.
  3. Approva l'aggiornamento.
  4. Il sistema distribuisce a scaglioni e verifica la salute del device.
  5. L'Admin vede l'esito e gli eventuali rollback.
- **Flussi alternativi:** firma non valida → rifiuto; device offline → riprova nella finestra; nuovo firmware non sano → rollback automatico e avviso.
- **Postcondizioni:** versione aggiornata o ripristinata, audit registrato.

#### UC-AD-07 — Monitorare stato e diagnostica

- **Attore:** Admin, Portineria in sola lettura.
- **Requisiti:** `AF-09`, `R10`.
- **Precondizioni:** impianto registrato.
- **Trigger:** avviso, controllo periodico, segnalazione di guasto.
- **Flusso principale:**
  1. L'attore vede alimentazione, rete, serratura, temperatura e versione firmware.
  2. Apre un avviso e vede la cronologia.
  3. Avvia un test diagnostico se autorizzato.
- **Flussi alternativi:** telemetria non aggiornata → indicazione dell'ultimo dato; test non disponibile → messaggio.
- **Postcondizioni:** stato noto, eventuale intervento pianificato, eventi registrati.

#### UC-AD-08 — Gestire privacy, retention e richieste degli interessati

- **Attore:** Admin.
- **Requisiti:** `AF-08`, `R4`, `R10`, `NFR-02`.
- **Precondizioni:** Admin autenticato.
- **Trigger:** richiesta di accesso o cancellazione, revisione periodica, cambio policy.
- **Flusso principale:**
  1. L'Admin configura retention per messaggi, log e registrazioni.
  2. Riceve una richiesta dell'interessato e identifica i dati coinvolti.
  3. Esporta o cancella i dati secondo la procedura.
  4. Registra l'esito e le motivazioni.
- **Flussi alternativi:** dati già scaduti → risposta di non disponibilità; richiesta ambigua → richiesta di chiarimento; obbligo legale di conservazione → rifiuto motivato.
- **Postcondizioni:** richiesta gestita e tracciata; retention coerente.

### 7.5 Profilo Inquilino

#### UC-IN-01 — Ricevere una videochiamata

- **Attore:** Inquilino.
- **Requisiti:** `R2`, `R9`, `R5`, `R4`.
- **Precondizioni:** Inquilino registrato, device raggiungibile, disponibilità compatibile.
- **Trigger:** chiamata del visitatore o della Portineria.
- **Flusso principale:**
  1. Il device riceve la notifica di chiamata.
  2. L'Inquilino risponde.
  3. Vede il visitatore e parla in full-duplex.
  4. Può aprire la porta (`UC-IN-02`) o terminare la chiamata.
- **Flussi alternativi:** nessuna risposta entro il timeout → `R4`; device occupato → messaggio al chiamante; rete insufficiente → solo audio; permesso notifiche negato → avviso e chiamata solo in primo piano.
- **Postcondizioni:** chiamata terminata, evento registrato, risorse rilasciate.

#### UC-IN-02 — Aprire il portone

- **Attore:** Inquilino.
- **Requisiti:** `R3`, `R10`.
- **Precondizioni:** Inquilino autenticato, device associato all'appartamento, serratura raggiungibile.
- **Trigger:** richiesta dell'Inquilino durante o fuori dalla chiamata.
- **Flusso principale:**
  1. L'Inquilino seleziona “Apri porta”.
  2. Il sistema verifica autorizzazione e associazione.
  3. Il comando è inviato alla postazione esterna.
  4. L'Inquilino vede l'esito e, se disponibile, lo stato della serratura.
- **Flussi alternativi:** sessione scaduta → nuova autenticazione; serratura non raggiungibile → errore con istruzioni; tentativi ripetuti → blocco temporaneo.
- **Postcondizioni:** serratura azionata o errore esplicito; evento registrato.

#### UC-IN-03 — Impostare disponibilità, DND e fasce orarie

- **Attore:** Inquilino.
- **Requisiti:** `R5`, `AF-04`, `R10`.
- **Precondizioni:** Inquilino autenticato.
- **Trigger:** cambio di abitudini, assenza, riposo, vacanza.
- **Flusso principale:**
  1. L'Inquilino sceglie lo stato (Disponibile, Non disponibile, Non disturbare).
  2. Imposta l'eventuale durata o la fascia settimanale.
  3. Salva e vede il riepilogo.
- **Flussi alternativi:** sovrapposizione di fasce → il sistema mostra il conflitto; modifica di un altro inquilino → negata.
- **Postcondizioni:** stato attivo, chiamate instradate di conseguenza, evento registrato.

#### UC-IN-04 — Consultare i messaggi di assenza

- **Attore:** Inquilino.
- **Requisiti:** `R4`, `R9`, `R10`.
- **Precondizioni:** Inquilino autenticato, messaggi presenti e non scaduti.
- **Trigger:** notifica o consultazione spontanea.
- **Flusso principale:**
  1. L'Inquilino apre l'elenco dei messaggi.
  2. Seleziona un messaggio, lo ascolta e vede data, appartamento e chiamante (se disponibile).
  3. Può cancellarlo.
- **Flussi alternativi:** messaggio scaduto → non disponibile; archivio non raggiungibile → messaggio di errore; accesso a messaggi di altri → negato.
- **Postcondizioni:** messaggio ascoltato o cancellato; consultazione registrata.

#### UC-IN-05 — Consultare lo storico dei propri accessi

- **Attore:** Inquilino.
- **Requisiti:** `R10`.
- **Precondizioni:** Inquilino autenticato.
- **Trigger:** verifica di un accesso, controllo periodico.
- **Flusso principale:**
  1. L'Inquilino apre lo storico.
  2. Filtra per data e tipo.
  3. Vede solo gli eventi del proprio appartamento.
- **Flussi alternativi:** periodo oltre la retention → dati non disponibili; richiesta di export → disponibile se previsto.
- **Postcondizioni:** nessuna modifica ai dati.

#### UC-IN-06 — Usare l'interfaccia web

- **Attore:** Inquilino.
- **Requisiti:** `R8`, `R2`, `R3`, `R5`, `R4`, `R10`.
- **Precondizioni:** browser supportato, credenziali valide, permessi microfono e telecamera per le chiamate.
- **Trigger:** accesso da computer o tablet.
- **Flusso principale:**
  1. L'Inquilino effettua il login.
  2. Vede la dashboard con disponibilità, chiamate recenti e messaggi.
  3. Usa le funzioni del proprio profilo.
  4. Effettua il logout.
- **Flussi alternativi:** sessione scaduta → nuovo login; browser senza permessi media → chiamata non disponibile, altre funzioni attive; credenziali errate → messaggio e blocco dopo tentativi ripetuti.
- **Postcondizioni:** sessione chiusa, nessun dato residuo nel browser.

#### UC-IN-07 — Gestire un permesso temporaneo per un ospite (rinviato)

- **Attore:** Inquilino.
- **Requisiti:** `AF-01` (non in 1.0).
- **Precondizioni:** funzione attiva in release 1.1.
- **Trigger:** arrivo di un ospite o di un corriere.
- **Flusso principale:**
  1. L'Inquilino crea un permesso con validità e utilizzi.
  2. Condivide QR o credenziale NFC.
  3. L'ospite apre la porta dalla postazione esterna.
  4. Il permesso scade o viene revocato.
- **Flussi alternativi:** permesso scaduto → rifiuto; permesso revocato offline → la postazione applica l'ultima lista e rifiuta alla sincronizzazione; utilizzi esauriti → rifiuto.
- **Postcondizioni:** accesso registrato, permesso consumato o scaduto.

### 7.6 Profilo Portineria

#### UC-PT-01 — Ricevere una chiamata dalla postazione esterna

- **Attore:** Portineria.
- **Requisiti:** `R6`, `R2`, `R10`.
- **Precondizioni:** postazione portineria attiva e presidiata.
- **Trigger:** chiamata del visitatore.
- **Flusso principale:**
  1. La postazione mostra chiamante e appartamento richiesto.
  2. La Portineria risponde e parla con il visitatore.
  3. Può aprire il portone o inoltrare la chiamata.
- **Flussi alternativi:** più chiamate in attesa → coda visibile; chiamata persa → registrazione e avviso; postazione non presidiata → policy `Q-08`.
- **Postcondizioni:** chiamata gestita o inoltrata, evento registrato.

#### UC-PT-02 — Chiamare un appartamento

- **Attore:** Portineria.
- **Requisiti:** `R6`, `R1`, `R5`.
- **Precondizioni:** Portineria autenticata, appartamento configurato.
- **Trigger:** richiesta di contatto o verifica.
- **Flusso principale:**
  1. La Portineria cerca l'appartamento o la numerazione.
  2. Avvia la chiamata.
  3. Parla con l'inquilino e chiude o inoltra.
- **Flussi alternativi:** inquilino non disponibile → `R4` o messaggio; nessuna risposta → coda o chiusura; numero inesistente → errore.
- **Postcondizioni:** chiamata conclusa, evento registrato.

#### UC-PT-03 — Inoltrare una chiamata

- **Attore:** Portineria.
- **Requisiti:** `R6`, `R2`.
- **Precondizioni:** chiamata attiva tra Portineria e visitatore o inquilino.
- **Trigger:** richiesta di parlare con un inquilino o con la Portineria.
- **Flusso principale:**
  1. La Portineria avvia l'inoltro verso l'appartamento scelto.
  2. Annuncia la chiamata all'inquilino quando risponde.
  3. Completa l'inoltro; la chiamata continua tra visitatore e inquilino.
- **Flussi alternativi:** l'inquilino non risponde → la chiamata torna alla Portineria; l'inoltro fallisce → la chiamata resta alla Portineria; l'inquilino chiede di parlare con la Portineria → inoltro inverso.
- **Postcondizioni:** chiamata trasferita o ripristinata, evento registrato.

#### UC-PT-04 — Aprire il portone

- **Attore:** Portineria.
- **Requisiti:** `R3`, `R6`, `R10`.
- **Precondizioni:** Portineria autenticata, serratura raggiungibile.
- **Trigger:** richiesta del visitatore o dell'inquilino.
- **Flusso principale:**
  1. La Portineria seleziona “Apri portone”.
  2. Il sistema verifica autorizzazione e invia il comando.
  3. La Portineria vede l'esito e lo stato.
- **Flussi alternativi:** serratura non raggiungibile → errore e istruzioni; comando ripetuto → blocco temporaneo.
- **Postcondizioni:** serratura azionata o errore; evento registrato.

#### UC-PT-05 — Consultare log e stato dell'impianto

- **Attore:** Portineria.
- **Requisiti:** `R10`, `AF-09`.
- **Precondizioni:** Portineria autenticata.
- **Trigger:** controllo periodico, segnalazione, verifica di un accesso.
- **Flusso principale:**
  1. La Portineria apre la dashboard.
  2. Vede stato di rete, alimentazione, serratura e chiamate recenti.
  3. Filtra i log operativi.
- **Flussi alternativi:** dati non aggiornati → indicazione dell'ultimo aggiornamento; accesso a dati non consentiti → negato.
- **Postcondizioni:** nessuna modifica; consultazione registrata.

#### UC-PT-06 — Gestire un allarme vandalismo (rinviato)

- **Attore:** Portineria.
- **Requisiti:** `AF-05` (non in 1.0).
- **Precondizioni:** accelerometro presente e funzione attiva in 1.1.
- **Trigger:** rilevamento di un urto o di una manomissione.
- **Flusso principale:**
  1. La postazione invia l'allarme con snapshot.
  2. La Portineria verifica la telecamera e lo stato.
  3. Apre un eventuale accesso o contatta l'Admin.
- **Flussi alternativi:** falso positivo → chiusura con nota; allarme multiplo → aggregazione; telecamera non disponibile → solo evento.
- **Postcondizioni:** allarme gestito e registrato.

### 7.7 Casi d'uso di sistema

#### UC-SYS-01 — Risveglio della postazione esterna

- **Attore:** Visitatore, sistema.
- **Requisiti:** `R7`.
- **Precondizioni:** postazione alimentata e in standby.
- **Trigger:** presenza rilevata o tocco.
- **Flusso principale:**
  1. Il sensore rileva una persona o il visitatore tocca lo schermo.
  2. La postazione esce dallo standby e mostra la schermata di chiamata.
  3. Dopo inattività torna in standby con l'animazione.
- **Flussi alternativi:** sensore non disponibile → risveglio al tocco; luminosità elevata → adattamento; errore del display → riavvio controllato.
- **Postcondizioni:** postazione pronta all'uso, nessuna immagine memorizzata.

#### UC-SYS-02 — Fallback di una numerazione non assegnata

- **Attore:** Sistema.
- **Requisiti:** `R1`, `R5`, `R4`, §6.5.
- **Precondizioni:** chiamata a una numerazione dell'appartamento.
- **Trigger:** numerazione libera o device non raggiungibile.
- **Flusso principale:**
  1. Il sistema identifica l'appartamento dalla numerazione.
  2. Verifica l'assegnazione e la raggiungibilità.
  3. Se necessario, applica il fallback al device primario.
  4. Se non c'è risposta, propone `R4`.
- **Flussi alternativi:** appartamento inesistente → errore; nessun device primario → errore esplicito; numero non valido → errore di composizione.
- **Postcondizioni:** chiamata instradata o messaggio chiaro; evento registrato.

---

## 8. Decisioni

Le decisioni seguenti sono vincolanti per la release 1.0 e per i documenti successivi. Le alternative scartate sono indicate dove rilevanti.

| ID | Decisione | Motivazione |
| --- | --- | --- |
| D-01 | `R1`–`R12` sono tutti Must per la 1.0. | Il brief li elenca come requisiti funzionali del prodotto; la priorità è solo di ordine realizzativo. |
| D-02 | Numerazione a due cifre di appartamento più una cifra di progressivo: `N = 10 × A + P`, con `A` 1–99 e `P` 1–9. | Corrisponde agli esempi `30`, `301`, `302` ed elimina l'ambiguità della concatenazione variabile. |
| D-03 | `0` è riservato alla Portineria. | Numero convenzionale, breve e non confondibile con appartamenti o numerazioni. |
| D-04 | Ogni appartamento ha un device primario; la chiamata all'appartamento o il fallback squilla il primario. | Rende operativo il principio “la numerazione non assegnata ricade sull'appartamento”. |
| D-05 | La numerazione non assegnata ricade sull'appartamento e, se non c'è risposta, su `R4`. | Coerente con il brief e con un'esperienza prevedibile per il visitatore. |
| D-06 | La mappa numerazione-device-profilo è locale, persistente, versionata e inclusa nel backup. | Deve sopravvivere ai riavvii e consentire il ripristino. |
| D-07 | Le chiamate non sono registrate; i log contengono solo metadati. | Riduce il rischio privacy e mantiene la tracciabilità operativa. |
| D-08 | `R4` registra solo audio, massimo 30 secondi; retention predefinita 30 giorni, configurabile. | Copre il requisito con un rischio minore della segreteria video; le durate sono da validare legalmente (`Q-04`). |
| D-09 | L'Inquilino vede solo i propri messaggi, log e dati. | Applica il principio di minimizzazione e la separazione tra appartamenti. |
| D-10 | La modalità non disturbare non blocca la Portineria per impostazione predefinita, salvo configurazione contraria. | Evita di rendere irraggiungibile un inquilino in caso di necessità operativa. |
| D-11 | In 1.0 entrano `AF-04`, `AF-07` base, `AF-08`, `AF-09` minima e `AF-10`; `AF-01`, `AF-02`, `AF-05` e le parti avanzate di `AF-07`/`AF-09` vanno in 1.1; `AF-03` è rinviata alla 2.0; `AF-06` non è in 1.x. | Bilancia valore, rischio e complessità; nessuna funzione resta senza collocazione. |
| D-12 | Accessibilità: WCAG 2.1 AA per il web e base font/contrasto in 1.0; TTS e lingue in 1.1. | La base è poco costosa e va progettata subito; la parte avanzata richiede scelte tecniche. |
| D-13 | Privacy by design obbligatoria in 1.0: retention configurabile, mascheramento, cancellazione, nessun contenuto nei log. | Il trattamento di video e messaggi richiede conformità GDPR dal primo rilascio. |
| D-14 | OTA firmato con verifica, distribuzione a scaglioni e rollback automatico. | Riduce il rischio di brick e di firmware non autorizzato. |
| D-15 | L'inoltro della Portineria è assistito; se l'inquilino non risponde, la chiamata torna alla Portineria. | Evita di perdere il visitatore durante un trasferimento. |
| D-16 | In 1.0 un account ha un solo device primario; ulteriori device che ricevono chiamate solo con `AF-02`. | Semplifica l'instradamento e la privacy; lo squillo parallelo è un'evoluzione. |
| D-17 | L'interfaccia è in italiano per impostazione predefinita; l'inglese e le altre lingue arrivano con `AF-07` in 1.1. | Coerente con la convenzione “documenti e testi UI in italiano”. |
| D-18 | Retention predefinita: 12 mesi per i log, 30 giorni per i messaggi di assenza. | Valori prudenti e modificabili; da confermare con la valutazione legale (`Q-04`). |
| D-19 | Il piano 1.0 supporta al massimo 99 appartamenti e 9 numerazioni per appartamento. | Conseguenza diretta del formato scelto; l'estensione è dichiarata in `Q-05` e `Q-06`. |
| D-20 | La Portineria non accede al contenuto dei messaggi di assenza; l'Admin ne vede i metadati e gestisce la retention. | Riduce l'accesso ai dati personali e mantiene la gestione operativa. |

### 8.1 Alternative scartate

| Alternativa | Perché è stata scartata |
| --- | --- |
| Registrare tutte le videochiamate in 1.0 | Aumenta in modo rilevante il rischio privacy e lo storage senza un requisito che lo richieda; la 1.0 registra solo i metadati delle chiamate. |
| Introdurre la segreteria video in 1.0 | Richiede storage, retention e una base giuridica specifica; il messaggio audio di `R4` copre il bisogno con rischio inferiore. |
| Squillo parallelo su tutti i device in 1.0 | Aggiunge arbitraggio e carico di notifiche; la 1.0 usa un device primario e il fallback di §6.5, con `AF-02` in 1.1. |
| Integrare Matter in 1.x | La certificazione e la superficie d'attacco sono sproporzionate rispetto al valore per la 1.0; l'alternativa è un'API documentata (`Q-10`). |
| Rendere i log completi visibili a tutti i profili | Viola la separazione tra appartamenti e il principio di minimizzazione; ogni profilo vede solo ciò che gli serve. |
| Conservare video, messaggi e log senza scadenza | Non è compatibile con il GDPR e aumenta il danno in caso di incidente; le retention sono configurabili e con default prudenti. |
| Notificare il contenuto audio o video dei messaggi | La notifica deve solo avvisare della presenza del messaggio; il contenuto resta accessibile dopo autenticazione. |

---

## 9. Questioni aperte

Le questioni seguenti non sono decise in questo documento. Ognuna indica perché conta e dove va decisa. Non bloccare la 1.0 se non diversamente indicato.

| ID | Questione | Perché conta | Dove si decide |
| --- | --- | --- | --- |
| Q-01 | Stack dell'app mobile: React Native, Flutter o PWA. | Determina competenze, accesso alle API native, notifiche in background e costo di manutenzione. | `docs/01-architecture.md`. |
| Q-02 | Modello di servizio: cloud multi-tenant, on-premise o ibrido; residenza dei dati. | Incide su privacy, costi ricorrenti, latenza, disponibilità e obblighi contrattuali. | `docs/01-architecture.md` e `docs/04-protocols-security.md`. |
| Q-03 | Protocollo di chiamata e inoltro: SIP, WebRTC o segnalazione custom su MQTT; gestione NAT e push. | Determina la qualità della videochiamata, l'inoltro e la compatibilità con app in background. | `docs/04-protocols-security.md`. |
| Q-04 | Base giuridica, retention e DPIA per video, messaggi e log; informativa e consenso. | È un requisito di conformità, non un dettaglio implementativo; può cambiare le durate e le funzioni. | Revisione legale, poi `docs/04-protocols-security.md`. |
| Q-05 | Appartamenti oltre 99 e numerazioni alfanumeriche (per esempio `3A`, `12/B`). | Il piano 1.0 non li supporta; condomini grandi o numerazioni storiche potrebbero richiederli. | Questo documento, con una revisione del piano di numerazione. |
| Q-06 | Più di nove numerazioni per appartamento. | Il progressivo a una cifra limita famiglie numerose o molti device. | Questo documento, con una migrazione del piano. |
| Q-07 | Più device per lo stesso utente e comportamento dello squillo. | Incide su privacy, instradamento e esperienza di `AF-02`. | Questo documento e `docs/04-protocols-security.md`. |
| Q-08 | Portineria non presidiata: inoltro, risposta automatica o messaggio. | Determina cosa succede di notte o nei festivi e chi è responsabile della chiamata. | Questo documento, con il committente. |
| Q-09 | Allarme vandalismo: accelerometro in BOM, destinatari, sirena, retention snapshot. | La funzione dipende dall'hardware e ha impatti privacy e di costo. | `hardware/bom.csv` e questo documento. |
| Q-10 | Matter/Home Assistant o API aperta. | La scelta cambia costo di certificazione, sicurezza e tempi. | `docs/01-architecture.md` e `docs/04-protocols-security.md`. |
| Q-11 | TTS locale o cloud; lingue da supportare. | Incide su privacy, latenza, qualità e costo. | `docs/03-ux-ui.md` e `docs/01-architecture.md`. |
| Q-12 | Durata del tampone batteria e funzioni minime in blackout. | Determina costo, ingombro e sicurezza dell'edificio. | `docs/01-architecture.md` e BOM. |
| Q-13 | Compatibilità con impianti citofonici esistenti e alimentazione da bus. | Può cambiare il modello di installazione e il costo per il condominio. | `docs/01-architecture.md` e questo documento. |
| Q-14 | Più edifici, più Admin, più appartamenti per utente, più postazioni esterne e chiamate concorrenti. | Il modello 1.0 è per un edificio e un profilo per utente; la scalabilità va definita prima di vendere a più condomini. | `docs/01-architecture.md` e questo documento. |
| Q-15 | Ospiti temporanei: durata massima, revoca offline, identità richiesta. | Incide su `AF-01` e sulla privacy dei visitatori. | Questo documento, con revisione legale. |
| Q-16 | Segreteria video: storage locale o cloud, retention, notifica con snapshot. | È il principale rischio privacy delle funzioni rinviate. | Questo documento e `docs/04-protocols-security.md`. |
| Q-17 | SIM e dati LTE: chi paga, con quale piano e con quale SLA. | Può rendere insostenibile il costo operativo o limitare la disponibilità. | Decisione commerciale del committente. |
| Q-18 | Licenza del progetto. | Il README dichiara che nessuna licenza è concessa finché non viene aggiunta. | Decisione del committente. |
| Q-19 | Aggiornamento dell'app mobile: solo store o canali enterprise. | Incide su distribuzione, tempi di patch e supporto. | `docs/01-architecture.md`. |
| Q-20 | Livello di accessibilità richiesto e lingue obbligatorie. | Determina il perimetro di `AF-07` e i test. | `docs/03-ux-ui.md` e questo documento. |
| Q-21 | Autenticazione forte per Admin: MFA, durata sessione, recupero credenziali. | È una delle superfici d'attacco più sensibili dell'impianto. | `docs/04-protocols-security.md`. |
| Q-22 | Accesso dell'Admin ai contenuti dei messaggi di assenza in caso di richiesta legale. | Va bilanciato con privacy e obblighi di legge. | Revisione legale e `docs/04-protocols-security.md`. |

---

## 10. Tracciabilità

### 10.1 Requisiti verso casi d'uso e funzioni

| Requisito | Casi d'uso principali | Funzioni aggiuntive collegate | Requisiti non funzionali |
| --- | --- | --- | --- |
| R1 | UC-IN-01, UC-SYS-02, UC-AD-03 | AF-01, AF-02 | NFR-04, NFR-11 |
| R2 | UC-IN-01, UC-PT-01, UC-IN-06 | AF-02, AF-03 | NFR-03, NFR-04 |
| R3 | UC-IN-02, UC-PT-04, UC-AD-04 | AF-01, AF-08 | NFR-01, NFR-12 |
| R4 | UC-IN-04, UC-IN-01, UC-SYS-02 | AF-03, AF-08 | NFR-02 |
| R5 | UC-IN-03, UC-PT-02 | AF-04 | NFR-04 |
| R6 | UC-PT-01, UC-PT-02, UC-PT-03, UC-PT-04 | AF-05 | NFR-03 |
| R7 | UC-SYS-01 | — | NFR-04, NFR-05 |
| R8 | UC-IN-06, UC-AD-02, UC-AD-05 | AF-07, AF-08 | NFR-06, NFR-07 |
| R9 | UC-IN-01, UC-IN-04, UC-IN-06 | AF-01, AF-02, AF-07 | NFR-07 |
| R10 | UC-AD-05, UC-IN-05, UC-PT-05 | AF-08, AF-09 | NFR-01, NFR-02 |
| R11 | UC-AD-06 | AF-09 | NFR-01, NFR-09 |
| R12 | UC-AD-01, UC-AD-02, UC-AD-03 | AF-09 | NFR-09, NFR-11 |

### 10.2 Copertura per profilo

| Profilo | Casi d'uso | Requisiti coperti |
| --- | --- | --- |
| Admin | UC-AD-01 … UC-AD-08 | R1, R3, R8, R10, R11, R12, AF-08, AF-09 |
| Inquilino | UC-IN-01 … UC-IN-07 | R2, R3, R4, R5, R8, R9, R10, AF-01, AF-04 |
| Portineria | UC-PT-01 … UC-PT-06 | R2, R3, R6, R10, AF-05, AF-09 |
| Visitatore | UC-IN-01 (come chiamante), UC-SYS-01, UC-SYS-02 | R1, R2, R4, R7 |

### 10.3 Funzioni aggiuntive verso requisiti

| Funzione | Requisiti impattati | Release |
| --- | --- | --- |
| AF-01 | R3, R8, R9, R10 | 1.1 |
| AF-02 | R2, R5, R9, R10 | 1.1 |
| AF-03 | R4, R9, R10 | 2.0 |
| AF-04 | R4, R5, R6, R8, R9 | 1.0 |
| AF-05 | R10, AF-09 | 1.1 |
| AF-06 | R3, R10, NFR-01 | fuori 1.x |
| AF-07 | R1, R7, R8, R9 | 1.0 / 1.1 |
| AF-08 | R2, R4, R10 | 1.0 |
| AF-09 | R10, R11 | 1.0 / 1.1 |
| AF-10 | R3, R6, NFR-03, NFR-12 | 1.0 |

---

## 11. Completezza e prossimi passi

Il documento è completo per la revisione quando:

- [x] tutti i requisiti `R1`–`R12` hanno descrizione, criteri di accettazione e dipendenze;
- [x] tutte le dieci funzioni aggiuntive hanno valore, dimensionamento, rischi e decisione;
- [x] la numerazione è definita con esempi `30`, `301`, `302`, regole di fallback e validazione;
- [x] i tre profili hanno casi d'uso dedicati, con flussi principali e alternativi;
- [x] le decisioni sono esplicite e le questioni aperte sono elencate con impatto e sede di decisione;
- [x] la tracciabilità tra requisiti, casi d'uso e funzioni è riportata in §10.

Prossimi passi:

1. Revisione di questo documento con il committente, in particolare per `Q-04`, `Q-05`, `Q-08` e `Q-12`.
2. Allineamento con `docs/01-architecture.md` per stack mobile, alimentazione, sensore di presenza e protocollo di chiamata.
3. Redazione di `docs/04-protocols-security.md` per `Q-03`, `Q-21` e `Q-22`.
4. Derivazione dei test di accettazione in `docs/05-test-plan.md` dai criteri `CA-*` e dalle regole `NV-*`.
5. Aggiornamento di questo documento quando una questione aperta viene decisa, senza duplicare la decisione in altri documenti.

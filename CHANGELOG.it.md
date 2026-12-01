# Novità

*[English](CHANGELOG.md) · Italiano*

Che cosa cambia per chi usa il programma, dalla più recente. Ogni versione viene pubblicata come
[pacchetto di installazione](../../releases) per Windows x64, in due lingue del setup.

---

## 1.52.0 — profilo d'esperienza, selezione multipla e scheda delle app

**Nuove funzioni**
- **Profilo d'esperienza**: in *File > Preferenze > Profilo* si sceglie la lingua e come si usa
  DYNAMO — Amministratore (tutte le funzioni), Sviluppatore (estensioni, container e simboli) o
  Gestione servizi (stato, avvio, arresto e riavvio, registri e sessioni). Le funzioni non
  necessarie spariscono da menu, barra e finestre. È una scelta di comodo di chi usa il programma,
  non una protezione. L'installazione può preimpostare il profilo del computer, e ogni profilo ha
  una breve descrizione, sotto la scelta nell'installazione e nelle Preferenze.
- **Selezione multipla nell'elenco delle estensioni**: si selezionano più righe (Ctrl o Maiusc) e si
  lanciano in una volta sola Installa, Disinstalla, Aggiorna ora, Aggiorna nella finestra e Aggiorna
  dati. Una conferma unica elenca le estensioni e quelle escluse, con il motivo. La disinstallazione
  di più estensioni conserva sempre i dati (per eliminarli si disinstalla un'estensione alla volta) e
  lascia fuori chi serve ancora a estensioni installate non selezionate; le dipendenti scelte insieme
  si disinstallano per prime.
- **Informazioni app**: nuovo comando dell'elenco delle estensioni (menu Avanzate, tasto destro o
  doppio clic sulla riga) che apre una scheda con tutti i dati dell'estensione — nome, editore,
  versione, stato, identificativi, sincronizzazione e aggiornamenti —; su un server OnPrem anche il
  riepilogo, la descrizione e gli indirizzi (sito, guida, licenza, privacy) dichiarati dall'app. Per
  le app presenti su AppSource aggiunge logo, prezzo, valutazione, categorie, descrizione e
  collegamenti dell'editore, con il pulsante per aprire la pagina dell'app. Se c'è un aggiornamento
  disponibile, la scheda ha i pulsanti «Aggiorna ora» e, se aperta dall'elenco, «Aggiorna nella
  finestra»: lanciano lo stesso aggiornamento dell'elenco, con la stessa conferma.
- **Sandbox online: Applica config. produzione**: per 72 ore la sandbox usa la configurazione
  database di un ambiente di produzione, poi torna da sola alla propria. L'ambiente si riavvia, e il
  tenant può chiederlo al massimo tre volte al mese: la scheda informativa mostra quante richieste
  sono già state usate e la conferma le riporta. Solo con il profilo Amministratore.
- **Collegamenti: copia, mostra e duplica**: dal tasto destro si copia l'indirizzo, lo si mostra
  come QR code da inquadrare con il telefono («Mostra collegamento») e si duplica un collegamento
  (si apre la finestra del nuovo collegamento con le stesse impostazioni; non si crea niente finché
  non si conferma). «Mostra collegamento» c'è anche per le destinazioni, dove mostra l'indirizzo che
  aprirebbe «Apri Web client», e la barra ha il nuovo pulsante **Link**.
- **Elenco delle estensioni: filtro «Non installate»**: i filtri di stato diventano Tutte ·
  Installate · Non installate; l'ultimo mostra le estensioni pubblicate ma non installate (ad
  esempio le versioni precedenti da rimuovere).

**Miglioramenti**
- **Catalogo AppSource**: la scheda sotto l'elenco lascia il posto a una griglia a tutta altezza. Con
  il doppio clic su un'app (o con «Informazioni app») si apre la scheda completa.
- **Pianifica aggiornamento**: nella scheda informativa di un ambiente online il pulsante «Cambia»,
  accanto alla «Data pianificata», apre la stessa finestra; dopo la conferma versione e data si
  aggiornano da sole. Scegliendo il giorno di oggi la richiesta non viene più rifiutata perché «nel
  passato»: l'aggiornamento parte nella finestra di aggiornamento di oggi, oppure subito se si
  spunta «Avvia anche fuori dalla finestra di aggiornamento».
- **Elenco delle company**: «Apri» apre il Web client sulla company scelta senza cambiare la company
  predefinita già impostata (la imposta solo se la destinazione non ne ha una). Nuova voce del tasto
  destro «Imposta come predefinita». Il pulsante «Copia ID» non c'è più: l'ID si copia dal tasto
  destro con «Copia valore cella».
- Nei registri eventi il pulsante «Cerca» si chiama ora «Aggiorna».

**Correzioni**
- In *Preferenze* l'elenco delle schede scorre e l'ultima (Privacy) non resta più tagliata.
- In *Aggiungi scheda* l'etichetta scelta resta sulla scheda anche dopo la configurazione della
  connessione, invece di tornare al nome del server o del tenant.

---

## 1.51.0 — container Docker, impostazioni per scheda e menu riordinati

**Nuove funzioni**
- **Container Docker di Business Central**: si creano su questo computer o su un host in elenco e si
  gestiscono le istanze che contengono. Compaiono nella scheda del loro host come `BC [nome del
  container]`, con le stesse operazioni delle istanze installate (estensioni, sessioni,
  configurazione, licenza, simboli). Dal menu Sviluppo > Container si creano, avviano, fermano,
  riavviano e rimuovono; fermare o rimuovere chiede conferma e la rimozione elimina anche i dati del
  container. Le funzioni sono **spente di partenza**: si abilitano da *File > Preferenze >
  Sviluppatore*. Finché sono spente il programma non interroga Docker sugli host, e i container già
  in elenco restano nascosti.
- **Registro eventi anche per server e container**: mostra gli eventi di Windows di un'istanza OnPrem
  o di un container (registro Applicazione e canale Admin di Business Central Server) con livello,
  data e ora, ID, sorgente e messaggio. Si apre sugli ultimi sette giorni; il periodo si cambia e si
  rilegge con «Cerca», e l'elenco si restringe per livello, registro e testo. Sugli ambienti online
  non cambia niente.
- **Impostazioni della scheda**: la prima voce del tasto destro sulla linguetta e del menu «Scheda».
  «Aspetto» raccoglie etichetta e colore; «Browser» sceglie browser e profilo solo per i
  collegamenti, il Web client, l'Admin center e l'accesso online di quella scheda («Usa impostazioni
  globali» è attiva di partenza). La scelta resta sul computer e non viaggia con l'elenco esportato.
- **Browser per i collegamenti**: in *File > Preferenze > Browser* si sceglie con quale browser aprire
  il Web client, l'Admin center, i collegamenti e l'accesso online, tra quelli installati; per Chrome,
  Edge, Brave, Vivaldi, Chromium e Firefox si sceglie anche il profilo. Di partenza si segue il
  browser predefinito di Windows.
- **Pubblica da cartella su ambienti online: solo ciò che è più recente**: senza ForceSync, le app
  della cartella con versione uguale o precedente a quella installata si chiudono subito come
  «Saltata», con il motivo, senza attendere la risposta di Business Central. Si può puntare la
  cartella con tutte le app dell'ambiente e aggiornare solo quelle nuove; con ForceSync si invia tutto.

**Miglioramenti**
- **Apri Web client** si apre direttamente sulla company predefinita, senza finestra: la company si
  chiede solo la prima volta (o mai, con una company sola) e quella scelta diventa la predefinita.
  Nell'elenco company una stella segna la predefinita e il nuovo pulsante «Apri» (o il doppio clic
  sulla riga) entra su un'altra company, rendendola la nuova predefinita.
- Il **doppio clic su una destinazione** apre il Web client invece della scheda informativa, che resta
  nel menu e nel tasto destro.
- **Menu riordinati per oggetto**: «Scheda» raccoglie ciò che riguarda la scheda, «Destinazione»
  (prima «Environment») ciò che riguarda le righe, e le preferenze stanno in «File». I menu «Stato» e
  «Strumenti» non ci sono più, e alcune voci hanno cambiato nome: «Impostazioni» è diventata
  «Preferenze», «Cronologia locale» è diventata «Log applicazione», «Aggiorna destinazioni» è
  diventata «Aggiorna elenco destinazioni». Le funzioni sono tutte ancora disponibili.
- **App dipendenti nella pubblicazione**: quando un'app non viene pubblicata, quelle che ne dipendono
  si tentano comunque (se il prerequisito manca davvero lo segnala Business Central). Nella finestra
  di pubblicazione, con più app, la nuova casella «Salta le app che dipendono da una non pubblicata»
  ripristina il salto. Vale per ambienti online e OnPrem.
- Se Docker non è accessibile, l'elenco dei container lo dice; **Errore e Avviso** hanno colori
  distinti.

**Correzioni**
- **Avvia, Arresta e Riavvia non restano più appesi**: durante l'operazione lo stato del servizio si
  controlla ogni minuto, e se per due controlli di fila risulta fermo (o ancora avviato, per
  l'arresto) l'operazione si interrompe e la riga della coda si chiude con un messaggio che lo dice.
- **Ambienti online ricreati o ripristinati**: con lo stesso nome, le operazioni non falliscono più
  con «The specified company id doesn't exist»; la company da usare si verifica a ogni avvio e si
  corregge da sola.

**Più prudenza sui sistemi di produzione**
- Le conferme di creazione, copia, ripristino e cambio della finestra di aggiornamento di un ambiente
  online partono da «No» e nominano il tenant con il suo identificativo, non solo con l'etichetta
  della scheda. Le conferme che riguardano un container ne riportano il nome; avviare un'istanza in un
  container fermo avvisa che si accende il container.
- «Riprova» chiede di nuovo conferma anche per aggiornamento dei dati, import della licenza,
  installazione da AppSource e pubblicazioni che tolgono le versioni precedenti.
- La disinstallazione di un'estensione OnPrem dice che vale per tutti i tenant dell'istanza, e la
  ripubblicazione della stessa versione (ForceSync) si ferma, senza toccare niente, su un'istanza con
  più tenant.
- Altri tipi di file eseguibili nei collegamenti (come `.cpl` e `.msc`) chiedono conferma prima di
  aprirsi.

---

## 1.50.0 — linguetta Note, esportazione per schede e cronologia locale con tutti i passaggi

**Nuove funzioni**
- **Linguetta Note**, accanto a Destinazioni e Collegamenti: appunti liberi sulla scheda, da
  inserire, modificare, eliminare e riordinare. Una nota si può segnare **Importante**: compare in
  rosso e, se la scheda ne ha almeno una, in un banner sopra la griglia delle destinazioni — due righe
  al massimo, con i puntini quando non ci sta tutta; un clic sul banner apre la linguetta Note.
- **Esportazione e importazione per schede**: la finestra di esportazione fa scegliere quali schede
  entrano nel file — un solo server o tenant da condividere con un collega, oppure l'elenco intero
  come backup personale — e se includere i **collegamenti** (spuntato di default) e le **note** (non
  spuntato, perché una nota può contenere appunti personali o riservati). Il menu del tasto destro
  sulla linguetta ha la nuova scorciatoia «Esporta scheda…». L'importazione aggiunge a una scheda già
  presente solo i collegamenti e le note che le mancano. Preferiti e righe nascoste non viaggiano più
  nel file.
- **Cronologia locale con tutti i passaggi**: un'operazione non si riduce più all'ultimo messaggio.
  Ogni passaggio — invio del pacchetto, distribuzione in coda e in esecuzione, sincronizzazione,
  aggiornamento dei dati, installazione, rimozione delle versioni precedenti — resta con ora di
  inizio, ora di fine e durata, anche sulle destinazioni OnPrem. Si registrano anche le attese
  (un'altra estensione in pubblicazione, il turno dentro una cartella), con quante volte si è
  ricontrollato, e l'account con cui si è lavorato; il testo si chiude con la durata totale. Ogni voce
  viene scritta appena la sua riga si conclude: una pubblicazione da cartella lascia una voce per app.
  Nei dettagli di una riga della coda gli stessi passaggi si leggono mentre l'operazione è ancora in
  corso.

**Coda delle attività**
- Una sola colonna **Destinazione** («istanza [scheda]») al posto di server/tenant e
  istanza/ambiente; la colonna che ripeteva la stessa coppia è sparita, e «Errore / Output» diventa
  semplicemente «Output». Una riga già riprovata non si può più riprovare: «Riprova non riuscite»
  rimette in lavorazione solo l'ultimo tentativo di ogni lavoro.
- **Quando una pubblicazione aspetta** perché sull'ambiente ne è già in corso un'altra, il motivo dice
  anche **chi** la sta eseguendo — o «non registrato» se l'ambiente non lo dichiara, per esempio per
  una pubblicazione da VS Code.
- Un errore momentaneo di rete o del servizio durante l'attesa di una pubblicazione o disinstallazione
  SaaS non segna più come fallita un'installazione ancora in corso: DYNAMO riprova la lettura dello
  stato invece di arrendersi.

**Altre modifiche**
- Il pulsante del **catalogo AppSource** compare solo sulle schede online, dove il catalogo funziona.
- Un errore gestito (per esempio un salvataggio automatico non riuscito) resta visibile in rosso
  nella barra di stato finché non si risolve o non lo si chiude con la nuova «×». Le impostazioni di
  connessione aperte dal menu del tasto destro sulla linguetta modificano sempre la scheda su cui si è
  cliccato. Impostare la finestra di aggiornamento o pianificare un aggiornamento conferma anche
  l'esito positivo in una finestra.
- Nelle finestre di sessioni, configurazione, operazioni pianificate, operazioni app, licenza e
  servizi web un errore lungo si accorcia a poche righe e si apre per intero con un clic.
- All'avvio la notifica di un aggiornamento disponibile aspetta che la scheda iniziale abbia finito di
  rileggersi; «Aggiorna ora» mostra sempre la finestra con le note di rilascio, anche a operazioni
  ancora in corso — il blocco vale solo per lo scaricamento.
- Aggiungere o aggiornare un server o un tenant che fallisce mostra di nuovo la finestra d'esito
  invece di sparire in silenzio; un tenant con lo stesso nome di una scheda OnPrem già esistente
  avvisa con una finestra propria.
- Nell'intestazione della scheda il conteggio «(+N nascoste)» resta cliccabile anche dopo aver acceso
  «Mostra tutto»; una scheda senza collegamenti non dice più «0 collegamenti».

---

## 1.49.0 — catalogo AppSource, servizi web e API, cronologia locale

**Nuove funzioni**
- **Catalogo AppSource**: tutte le app per Business Central pubblicate per il mercato dell'ambiente,
  già elencate e filtrabili per nome ed editore, con la scheda completa di ciascuna. Da lì si
  installano, o si aggiornano se sono già presenti.
- **Servizi web e API** (nuovo menu Sviluppo): cosa una destinazione espone su OData V4, API e
  SOAP — comprese le API delle app installate — con indirizzi pronti, campi, metodi ed esempi di
  richiesta, risposta ed errore da incollare in un documento tecnico.
- **Simboli AL**: da Gestione estensioni si scaricano i simboli delle app installate su una
  destinazione, dai feed pubblici oppure direttamente dalla destinazione, che fornisce anche quelli
  delle per-tenant extension. Dal menu Sviluppo, «Scarica simboli Microsoft» prende dai feed
  pubblici i simboli delle app Microsoft per una localizzazione e una versione, senza bisogno di una
  destinazione.
- **Cronologia locale**: le operazioni che modificano una destinazione, lanciate da questo
  computer, restano in un registro locale con le opzioni scelte, i passi eseguiti e l'eventuale
  messaggio di errore.
- **Collegamenti nella scheda**: accanto alle destinazioni, una linguetta con i siti, le cartelle e
  le condivisioni di rete che le riguardano — il portale del cliente, la documentazione, la
  cartella dei pacchetti.

**Coda delle attività**
- **Le operazioni sulle estensioni aspettano che la destinazione sia pronta**: prima di ogni
  operazione su un'estensione, DYNAMO verifica che l'ambiente online non sia in aggiornamento e che
  non ci sia già un'altra distribuzione in corso — di un collega, da VS Code o da dentro Business
  Central —, e su un server che il servizio dell'istanza sia in esecuzione. Se la destinazione è
  occupata l'operazione resta in coda e parte da sola appena si libera; «Avvia adesso» scavalca
  l'attesa.
- **Riprova dalla coda**: una riga non riuscita si rilancia con le stesse opzioni del primo
  tentativo, senza ripartire dal menu; «Riprova non riuscite» le rilancia tutte insieme.

**Destinazioni**
- **Scheda informativa**: mostra le sessioni aperte e, sugli ambienti online, le distribuzioni in
  corso — le due cose da sapere prima di fermare un servizio o lanciare una pubblicazione. Accanto
  alla versione di Business Central, «Novità della …» apre le note di rilascio Microsoft di
  quell'aggiornamento, e lo stesso accanto alla versione di destinazione del prossimo.

**Altre modifiche**
- **Aggiungi scheda** sostituisce «Aggiungi server» e «Aggiungi tenant», e offre un terzo tipo: una
  scheda senza destinazioni, fatta di soli collegamenti. Una scheda locale resta in elenco anche
  quando la rilevazione non trova servizi.
- I collegamenti si possono raccogliere in **gruppi**, che viaggiano con l'elenco esportato.
- Un nuovo esito **Programmata** nella coda, per ciò che l'ambiente ha accettato ma non ha ancora
  eseguito, distinto da *Saltata*, che non si farà.
- In Gestione estensioni un'app con un aggiornamento disponibile dice **Da aggiornare** nella
  colonna Stato.
- La colonna su cui si ordina una griglia mostra una freccia, e la coda delle attività resta sempre
  in ordine di arrivo.
- All'avvio, con Business Central installato sul computer, la scheda localhost è già pronta e si
  allinea da sola alle istanze installate; aprendo il web client, la company usata l'ultima volta
  sta in cima all'elenco.

---

## 1.48.5 — operazioni pianificate e aggiornamento dei dati

Online un'estensione si può ora pubblicare nella finestra di aggiornamento dell'ambiente, e la nuova
finestra **Operazioni pianificate** elenca ciò che partirà più tardi da solo — estensioni in attesa
della finestra o del prossimo aggiornamento, aggiornamenti di app, il prossimo aggiornamento
dell'ambiente — e annulla ciò che Business Central consente. In Gestione estensioni un'estensione
per tenant con una versione nuova già pianificata lo dice, e la pianificazione si toglie da lì. In
locale la pubblicazione non fallisce più quando Business Central richiede l'aggiornamento dei dati —
per esempio dopo che la versione precedente è stata disinstallata con i dati ancora presenti:
l'aggiornamento viene eseguito, oppure si rimanda con il nuovo comando **Aggiorna dati** e la colonna
**Aggiornamento dati** di Gestione estensioni. La barra degli strumenti ora si adatta alla larghezza
della finestra, e le schede mostrano il tipo di destinazione con un'icona.

---

## 1.48.4 — più sicurezza sui sistemi di produzione

Una revisione di tutte le operazioni che scrivono su Business Central ha stretto i punti in cui un
comando faceva più di quanto la conferma dicesse. In locale un'estensione da cui dipendono altre
estensioni installate non viene più disinstallata — vengono elencate e vanno tolte prima, come
online — e ripubblicare la stessa versione in ForceSync ora rimette al loro posto quelle
estensioni, con i loro dati. Le conferme nominano il server o il tenant vero di ogni destinazione,
la seconda conferma di ForceSync parte da "No", un ambiente online viene ricontrollato subito prima
di essere eliminato, e un elenco importato viene verificato prima di essere usato. Gli elenchi di
estensioni si leggono meglio, e la coda delle attività mantiene i colori anche in inglese.

---

## 1.48.3 — segnalazioni e aggiornamenti più semplici

Ora si può segnalare un problema o proporre qualcosa direttamente dal menu "?" o dalla finestra
Informazioni: entrambi aprono un modulo già pronto su questa pagina. Il controllo degli
aggiornamenti è ora un semplice interruttore acceso/spento, verificato in automatico a ogni
apertura del programma, invece di un numero di giorni. Il programma di installazione può aprire
DYNAMO in automatico appena finito il setup, con una casella nell'ultima schermata. Chiude il
rilascio qualche rifinitura minore dell'interfaccia.

---

## 1.48.2 — rifiniture dell'interfaccia

Questa versione riorganizza alcuni comandi e ottimizza il layout in diverse aree dell'interfaccia.

---

## 1.48.1 — la barra segue la destinazione

La barra degli strumenti mostra solo i pulsanti che hanno senso per la scheda selezionata: i
comandi sul servizio e la licenza restano solo OnPrem, un nuovo pulsante Admin Center apre il
portale del tenant SaaS, e un nuovo pulsante Eventi apre il registro eventi di un ambiente. Su un
ambiente nel cestino resta disponibile solo il ripristino, finché non torna indietro.

---

## 1.48.0 — primo rilascio

La prima versione pubblicata qui, con l'insieme completo delle funzionalità del programma. Le
versioni precedenti non sono state distribuite.

---

Le note delle versioni precedenti alla 1.48.0 sono disponibili su richiesta.

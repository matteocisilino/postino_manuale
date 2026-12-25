# 5. Campagne

## Creare una campagna

Il modo più semplice è il pulsante **Scrivi una nuova email** nella
**Panoramica**. Lo stesso percorso si apre da **Campagne → Nuova campagna**.

La creazione avviene in **tre passi**, visibili in cima alla pagina. Puoi
tornare indietro cliccando il passo che ti serve.

1. **A chi e oggetto.** Scegli a chi mandarla (**A chi la mandi?**: una o più
   liste, o segmenti) e scrivi l'**oggetto**. Il pulsante **Avanti** si attiva
   quando ci sono entrambi; altrimenti la pagina ti dice cosa manca.
2. **Scrivi il messaggio.** Componi il contenuto (vedi la sezione sotto).
3. **Controlla e salva.** Vedi un riepilogo (a chi, oggetto, da quale indirizzo),
   puoi mandare una prova e poi scegliere **Salva e vai all'invio**. Salvando non
   parte nulla: la pagina successiva è quella dove avvii o pianifichi l'invio.

Se il salvataggio trova un errore, Postino ti riporta al passo dove si trova.

### Opzioni avanzate

Nel passo 1 le **Opzioni avanzate** sono chiuse. Di solito non servono; le trovi lì:

- **Nome interno:** il nome che vedi in elenco. Se lo lasci vuoto, è l'oggetto.
- **Mittente:** visibile solo se il tuo namespace ha più configurazioni di invio.
- **Email mittente:** l'indirizzo da cui parte la campagna e le prove. Per una
  nuova campagna è precompilato con il tuo indirizzo. Svuotalo per usare
  l'indirizzo del mittente scelto. Con l'invio gestito da Postino il dominio
  deve essere un dominio di invio verificato, altrimenti la campagna non parte.
  Con un relay SMTP, controlla che il tuo server di posta accetti quell'indirizzo.
- **Tipo di campagna:** **Normale**, **Digest RSS** o **Triggered** (vedi sotto).
  Si sceglie alla creazione e non si cambia più.
- **URL base delle immagini:** vedi la sezione *Scrivere il contenuto*.

Il **Nome interno**, il **Mittente** e l'**Email mittente** restano modificabili
anche dopo la creazione, finché la campagna non è in invio.

Il **Digest RSS** mostra nel passo 1 il campo **URL del feed RSS**.

## Scrivere il contenuto

Il passo 2 è dedicato al messaggio.

**Parti da un template** (opzionale): il menu in alto carica un template esistente.
Se il template era stato creato con l'editor visuale lo ritrovi così com'era; se
era in HTML o testo semplice, parti da quel testo.

### L'editor visuale

Sopra il messaggio trovi la barra degli **elementi**, con i nomi in italiano:

- **Testo**, **Immagine**, **Pulsante**, **Linea**, **Spazio**;
- **Sezione**, **2 colonne**, **3 colonne**, per organizzare il layout;
- **Annulla** e **Ripeti**, per tornare indietro o rifare un passo.
- **Schermo intero**, per lavorare sul messaggio usando tutta la finestra. Si
  torna alla pagina con **Riduci** o con il tasto Esc.

Per aggiungere un elemento puoi:

- **cliccarlo**: viene inserito dopo l'elemento selezionato, oppure in fondo al
  messaggio, sopra il piè di pagina con il link di disiscrizione;
- **trascinarlo** nel messaggio, nel punto che ti serve. Mentre trascini, il
  messaggio scorre se arrivi vicino al bordo.

Altre azioni utili:

- **Scrivere un testo:** doppio clic sul testo nel messaggio.
- **Immagine:** cliccando **Immagine** (o trascinandola) il blocco viene inserito e
  si apre la **galleria media**. Per sostituire un'immagine già presente fai doppio
  clic su di essa, oppure seleziona l'immagine e usa **Cambia immagine**. Dettagli
  nel capitolo *Galleria media e spazio*.
- **Link di un pulsante o di un'immagine:** selezionando un pulsante o un'immagine
  compare, sopra il messaggio, un riquadro con il campo **Link del pulsante** (o
  **Link (facoltativo)** per l'immagine).
- **Bozza dall'AI:** sotto l'editor c'è **Fatti scrivere una bozza dall'AI**, una
  sezione chiusa da aprire se vuoi una prima versione del testo.

**Tag di merge:** scrivi `[FIRST_NAME]`, `[EMAIL]`, `[UNSUBSCRIBE_URL]` o la
chiave di un campo personalizzato in maiuscolo (es. `[CITTA]`) per inserire
i dati di ogni iscritto. Un tag che non corrisponde a nessun campo, o un
campo vuoto, diventa testo vuoto. Il resto del messaggio, comprese altre
parentesi quadre, resta com'è. Lascia in fondo il link di disiscrizione.

**URL base delle immagini** (opzionale, nelle Opzioni avanzate): se nell'HTML usi
percorsi relativi come `img/logo.png`, indica qui l'indirizzo da cui vanno
recuperati (es. `https://tuosito.it/cartella/`).

### Modifica HTML (esperti)

Il link **Modifica HTML (esperti)** passa alla casella di testo con l'HTML del
messaggio. Il link **Editor visuale** torna all'editor.

Il passaggio tra le due modalità funziona così:

- Da **visuale a HTML** non perdi nulla: ritrovi esattamente il contenuto
  del canvas, convertito in HTML.
- Da **HTML a visuale** l'editor visuale non può importare l'HTML scritto a mano.
  Se nel frattempo hai modificato l'HTML, Postino ti chiede conferma prima di
  scartare quelle modifiche.
- Una campagna salvata in modalità HTML si riapre in HTML, e chi la apre vede le
  modifiche fatte a mano. Passando all'editor visuale si riparte da un modello
  nuovo, e anche qui viene chiesta conferma.

## Invio

Dalla scheda di una campagna in bozza:

- **Avvia invio:** chiede una conferma, poi parte subito. Compare il
  messaggio "Invio avviato": Postino prepara l'elenco dei destinatari e
  dopo pochi secondi la scheda si aggiorna da sola con l'avanzamento. Un
  secondo clic non provoca un doppio invio. Se l'invio non
  può partire (per esempio perché la campagna è già stata avviata), il
  motivo compare in cima alla scheda.
- **Pianifica:** scegli data e ora (nel tuo fuso orario) e conferma — un
  controllo automatico avvia la campagna quando arriva l'orario.
- **Invia prova:** manda il messaggio a un indirizzo a tua scelta, per
  controllare com'arriva prima dell'invio vero. Un redattore può mandare la prova
  solo al proprio indirizzo.

Durante l'invio puoi **metterlo in pausa** e **riprenderlo**. Per annullare
una campagna pianificata, in pausa o in corso usa **Annulla**: una campagna
solo pianificata (non ancora partita) torna in **bozza**, così puoi
pianificarla di nuovo o avviarla subito; una campagna che aveva già iniziato
a inviare resta segnata come annullata, senza possibilità di ripianificarla.

A invio terminato, **Reinvia ai nuovi destinatari** manda la campagna solo a
chi, nel frattempo, è diventato un destinatario valido e non l'ha ancora
ricevuta (per esempio un indirizzo che era in attesa di verifica email).

**Duplica** crea una copia della campagna in bozza, con lo stesso contenuto e
le stesse impostazioni, utile per rimandare un invio annullato o ripetere una
campagna simile. Una campagna in invio non si modifica: si duplica.

## Digest RSS

Alla creazione, nelle Opzioni avanzate, scegli "Digest RSS" e indica nel passo 1
l'URL del feed: non serve scrivere il contenuto, viene generato automaticamente a
ogni nuovo articolo (il controllo avviene periodicamente). Al primo controllo viene
inviato solo l'articolo più recente, non tutto lo storico del feed. La scheda della
campagna mostra l'URL del feed e il link dell'ultimo articolo già inviato.

## Triggered

Alla creazione, nelle Opzioni avanzate, scegli "Triggered": oggetto e contenuto si
scrivono come per una campagna normale (puoi anche inviare una prova), ma l'invio
non parte da qui — lo innesca un sistema esterno con una chiave API dedicata (vedi
il capitolo API). Il destinatario deve essere già iscritto e confermato sulla
lista scelta come target: non viene iscritto automaticamente.

## Rilevare le aperture e rispettare chi le rifiuta

Nelle **Opzioni avanzate** del primo passo trovi due caselle, accese di default: **Rileva le aperture** (con un'immagine invisibile) e **Rileva i clic sui link**. Se spegni le aperture, la campagna mostra "Non rilevate".

Chi riceve l'email può rifiutare il rilevamento delle aperture dal link **Gestisci preferenze** (`[PREFERENCES_URL]`): lascialo in fondo al messaggio. Se manca, al terzo passo compare un avviso. Il rifiuto vale per quell'indirizzo in tutte le liste del cliente e non lo disiscrive.


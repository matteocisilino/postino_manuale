# 2. Namespace, ruoli e utenti

## Cos'è un namespace

Un namespace è un contenitore organizzativo: di solito un cliente, un'azienda o un
reparto. Dentro ci sono liste, iscritti, campagne, template, mittenti e la galleria
media. I namespace possono avere figli, per esempio un'azienda con più marchi.

Per creare un namespace serve essere amministratori del genitore; un namespace
radice lo crea solo il super admin. Dalla pagina **Namespace** puoi modificare il
nome e la descrizione, e spostare un namespace nel cestino.

## I ruoli

Ogni utente ha un ruolo per namespace:

| Ruolo | Può |
|---|---|
| **Lettore** | consultare liste, iscritti, campagne e statistiche, senza modificare nulla |
| **Redattore** | creare e modificare liste, iscritti, template e campagne; inviare le prove; caricare e gestire le immagini della galleria |
| **Amministratore** | tutto quanto sopra, più configurazione del namespace, mittenti, chiavi API, webhook, verifica email, assegnazione dello spazio e dei ruoli |

I permessi si ereditano: un amministratore del namespace padre lo è anche dei figli.

## Gestire gli utenti

Dalla pagina **Utenti e accessi** (riservata agli amministratori):

1. **Crea un utente:** inserisci email, namespace e ruolo. Viene generata una
   password provvisoria, mostrata una sola volta: comunicala all'utente, che la
   dovrà cambiare al primo accesso.
2. **Assegna un ruolo a un utente esistente:** scegli l'utente, il ruolo e conferma.
   Se l'utente ha già ruoli in namespace che non amministri, deve farlo il super
   admin.
3. **Cambia il ruolo:** dal menu di ogni assegnazione.
4. **Modifica un account:** dall'icona a matita nella lista "Tutti gli utenti" puoi
   cambiare nome ed email. Il flag di super admin lo cambia solo il super admin.
5. **Reimposta la password:** nella stessa finestra puoi generare una password
   casuale oppure sceglierne una tu, di almeno 12 caratteri. Puoi anche inviarla
   all'utente via email: la mail contiene la password in chiaro. Se non la invii e
   l'hai generata, la vedi una sola volta dopo il salvataggio: copiala e comunicala
   subito. Dopo la reimpostazione l'utente deve cambiare la password al primo accesso.
   Con la reimpostazione:
   - tutte le chiavi API dell'utente vengono revocate: vanno create di nuovo;
   - le sessioni aperte dell'utente vengono chiuse, anche su altri dispositivi.
   Se la revoca delle chiavi non riesce, la password non cambia e compare un messaggio di errore.

Puoi modificare, attivare o disattivare un account e reimpostarne la password solo
se l'utente ha ruoli soltanto nei tuoi namespace, figli compresi.

Se disattivi un utente, lo elimini o gli togli il ruolo di amministratore, le chiavi
API che aveva creato smettono subito di funzionare: le integrazioni che le usano
vanno spostate su una chiave creata da un altro amministratore. Per un utente che ha ruoli anche in namespace
gestiti da altri amministratori, l'operazione non è consentita.

Il riquadro in fondo alla pagina riassume i tre livelli, con la descrizione di ciò
che permettono.

# 1. Primo accesso e navigazione

## Accedere

Apri l'indirizzo della tua istanza di Postino e inserisci email e password. Non
c'è registrazione pubblica: l'account lo crea un amministratore.

Al primo accesso puoi cambiare la password da **Impostazioni → Account**.

Se il tuo amministratore ti ha creato l'account o ha reimpostato la tua password,
devi cambiarla prima di usare il resto della console: finché non lo fai, si apre
solo la pagina **Impostazioni → Account**. Scegli una password nuova e diversa da
quella ricevuta. Il cambio ti porta di nuovo alla console.

## La barra laterale

La barra laterale mostra in vista il lavoro di tutti i giorni: **Panoramica**,
**Campagne**, **Liste** e **Template**. Il resto sta sotto **Amministrazione**, un
gruppo che si apre con un clic (si apre da solo quando sei dentro una sua pagina).

Nel gruppo **Amministrazione** ci sono: Domini di invio, Mittenti, Bounce e
soppressioni, Namespace, Spazio media, Crediti, Utenti e accessi, Chiavi API,
Webhook, Registro attività, Cestino, Listino, Stato del sistema, Impostazioni.
Infrastruttura di invio compare solo al super admin.

Non tutte le voci sono visibili a tutti. Redattori e lettori non vedono le voci
amministrative (Domini di invio, Mittenti, Spazio media, Utenti e accessi, Chiavi
API, Webhook, Namespace, Crediti, Registro attività, Listino, Stato del sistema):
nel gruppo restano Bounce e soppressioni, Cestino e Impostazioni. Sotto il tuo nome
vedi il livello: Utente o Amministratore.

## La panoramica

La voce **Panoramica** apre la pagina iniziale. In alto c'è il pulsante **Scrivi una
nuova email**, che apre la creazione di una campagna in tre passi (a chi e oggetto,
scrivi il messaggio, controlla e invia). Se non sei super admin, a destra trovi
**Richiedi assistenza**.

Sotto, la pagina mostra:

- per gli amministratori di namespace, il riquadro **Spazio media**, con l'uso della
  galleria per ogni namespace in cui hai un ruolo (anche la ripartizione dello
  spazio ai figli);
- per gli amministratori di namespace, il riquadro **Crediti e movimenti** e il
  riquadro **Crediti recipientcheck**, se la verifica email è attiva per i tuoi
  namespace: saldo e costo di una verifica;
- le richieste di assistenza in attesa, se sei super admin.

## Il namespace attivo

Molte schermate lavorano su un namespace. Quando crei una lista, una campagna o
carichi un'immagine, scegli il namespace di destinazione: tutto ciò che fai resta
dentro quel namespace.

## Sicurezza dell'accesso

Quando cambi o recuperi la password, le altre sessioni aperte vengono chiuse. Il
recupero dalla pagina di accesso scollega anche Google/Microsoft. Dopo troppi
tentativi di accesso falliti bisogna aspettare prima di riprovare.

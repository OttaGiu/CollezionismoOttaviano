# CollezionismoOttaviano · PWA

Sito web responsive e installabile come web app su iPhone. Include schermata profili/avatar, garage in stile motorsport, foto davanti e dietro, riconoscimento Gemini, controllo doppioni, scheda completa con tutti i dettagli, ricerca gratuita dei prezzi, preferiti ed esportazione CSV per Excel.

## Installare su iPhone senza pubblicazione pubblica

Questa è una PWA (lo stesso formato `app.webmanifest` + `service-worker.js` usato da TaglioHub). Il pacchetto **non è stato pubblicato online** e non avvia un server Wi-Fi.

Per installarla dal link in Safari, il sito deve essere servito da un indirizzo HTTPS. Se hai un hosting privato già usato per TaglioHub, puoi caricare qui l'intera cartella in una sottocartella riservata e poi aprire il link HTTPS in Safari: **Condividi → Aggiungi alla schermata Home**. Dopo il primo caricamento, l'interfaccia può aprirsi offline; Gemini richiede Internet.

Un HTML aperto direttamente da File/Download non può installare il service worker PWA. Se non vuoi usare alcun hosting o indirizzo web, serve invece compilare il progetto iOS nativo incluso nel pacchetto separato: per quello occorre Xcode su Mac.

## Dati e chiave AI

- Profili, collezione e foto restano nell'archivio del browser su quel dispositivo; non c'è un server di account o sincronizzazione.
- La chiave Gemini viene salvata nell'archivio locale del browser e inviata a Google solo per la richiesta di riconoscimento. Non includere mai una chiave personale nei file pubblicati.
- Il livello Gemini gratuito ha quote e condizioni d'uso proprie. Le immagini selezionate vengono inviate a Google per l'analisi.
- La funzione prezzo apre ricerche gratuite su Google eBay con filtro per vendite concluse. Il sito non usa API di ricerca a pagamento e non calcola da solo il prezzo: confronta gli annunci e inserisci il valore manualmente. Le vendite realizzate sono un riferimento migliore dei prezzi richiesti, ma le varianti e le condizioni cambiano il valore.

Per aprire in locale sul computer basta aprire `index.html`; l'installazione su iPhone, fotocamera e modalità offline richiedono il sito su HTTPS.






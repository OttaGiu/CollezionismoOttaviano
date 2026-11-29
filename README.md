# CollezionismoOttaviano · PWA

Sito web responsive e installabile come web app su iPhone. Include profili/avatar, garage motorsport, sezioni per marca, scansione rapida con foto davanti/dietro che apre la scheda già presente o salva automaticamente i modelli nuovi a 3 €, riconoscimento modello e marca con Gemini, controllo doppioni, dettagli della scheda, ingrandimento foto, gradazione del blister con Gemini usando le foto davanti e dietro già caricate, senza immagini aggiuntive, valore iniziale di 3 € se manca, ricerca gratuita dei prezzi, preferiti ed esportazione CSV compatibile con Excel.

## Installazione

Questa PWA non è stata pubblicata da Codex e non avvia un server Wi-Fi. Per installarla da Safari, deve essere servita da un indirizzo HTTPS; poi scegli **Condividi → Aggiungi alla schermata Home**. L’apertura diretta di `index.html` dal computer non abilita l’installazione PWA su iPhone. La UI può aprirsi offline dopo il primo caricamento, ma le funzioni Gemini richiedono Internet.

## Chiave e limiti Gemini

La chiave Gemini si salva nell’archivio del browser del dispositivo. Non inserirla nei file del repository GitHub. Le richieste di identificazione e di gradazione inviano le foto selezionate a Google via HTTPS e consumano la quota del progetto/modello: la quota gratuita ha limiti variabili (richieste al minuto/giorno e token). Consulta Google AI Studio → Dashboard → Rate limits per i valori effettivi del tuo progetto. Un errore 429 indica in genere che una quota è stata raggiunta; riprova dopo il reset indicato da Google.

La valutazione del blister è un’indicazione automatica basata sulle foto davanti e dietro già presenti. Se il blister non è visibile, Gemini segnala che non può valutarlo; non è una certificazione professionale. Il prezzo online apre gratuitamente Google ed eBay con filtro sulle vendite concluse; il sito non legge gli annunci automaticamente. I dati e le immagini restano nell’archivio locale di questo browser e non sono sincronizzati tra dispositivi.

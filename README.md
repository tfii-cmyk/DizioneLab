# DizioneLab Professional

Web app statica per allenare la dizione italiana standard neutra.

## Avvio locale
Apri `index.html` in un browser moderno. Per microfono e riconoscimento vocale è preferibile un contesto sicuro (HTTPS o localhost). Su alcuni browser l'apertura diretta da file può impedire l'accesso al microfono.

## Pubblicazione gratuita su GitHub Pages
1. Crea un repository GitHub, ad esempio `dizionelab`.
2. Carica `index.html` nella cartella principale.
3. Apri **Settings → Pages**.
4. In **Build and deployment**, seleziona **Deploy from a branch**.
5. Seleziona `main` e `/ (root)`, quindi salva.
6. Attendi la pubblicazione: GitHub mostrerà l'indirizzo del sito nella stessa sezione.

## Funzioni
- Esercizi per vocali, consonanti, accento, ritmo e lettura.
- Sintesi vocale italiana del testo modello, se disponibile sul dispositivo.
- Riconoscimento vocale `it-IT`, se supportato dal browser.
- Registrazione e riascolto locale dell'audio.
- Confronto della trascrizione con il testo atteso.
- Esportazione JSON di risultati e note.

## Limiti da conoscere
Il punteggio misura la somiglianza tra trascrizione riconosciuta e frase modello. **Non è un punteggio scientifico di dizione**. I browser possono normalizzare o non distinguere doppie, accenti, vocali aperte/chiuse, qualità delle consonanti, intonazione e prosodia. Per un'analisi fonetica professionale servono modelli acustici specifici e riferimenti fonetici validati, non la sola Web Speech API.

Il riconoscimento vocale può dipendere da servizi del browser e dalla connessione; verifica le impostazioni privacy del browser. Il progetto non invia dati a un backend proprio. La registrazione audio resta nella scheda finché non viene chiusa e non è inclusa nell'export JSON.

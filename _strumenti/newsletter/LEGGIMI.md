# Newsletter del lunedì: come parte

1. **Domenica 8:52** – Claude scrive il documento "Contenuti AI – settimana del …" (attività programmata).
2. **Lunedì 8:47** – Claude rivede il testo sulle fonti, crea in Brevo la campagna "Newsletter – 7 dicembre 2026" (nome esatto, con il trattino lungo) e la **programma in Brevo per le 9:15**. Invia Brevo, puntuale.
3. **Lunedì 10:47** – controllo: se la campagna non è partita, Claude la riprogramma subito o avvisa Marco.
4. **Lunedì, quando GitHub esegue il workflow** `.github/workflows/newsletter-lunedi.yml` – pubblica sul blog lo stesso testo della newsletter inviata.

Perché così (dal 30/11/2026): i passaggi programmati di GitHub arrivano con ore di ritardo o saltano (16:24, 18:49, 21:34, oppure nessuno). Prima era GitHub a inviare, e la newsletter partiva la sera. Ora i passaggi automatici di GitHub non inviano mai: fanno solo l'articolo, che può anche uscire più tardi.

## Come fermare un invio
- Prima delle 8:45: `STATO: BLOCCATO` nella prima riga del documento della settimana.
- Dopo le 8:47 la campagna è già programmata: in Brevo → Campagne → apri la campagna → sospendi o annulla la programmazione.

## Se qualcosa non parte
- Il controllo delle 10:47 manda una notifica a Marco.
- Invio a mano di una bozza ferma: GitHub → Actions → "Newsletter del lunedì" → Run workflow → modalità `invio` (invia e pubblica l'articolo). Modalità `prova` non invia nulla, mostra cosa farebbe.

## Requisito
Segreto del repository `BREVO_API_KEY` (Settings → Secrets and variables → Actions). La chiave si crea in Brevo → SMTP e API → Chiavi API. Non va mai scritta in un file o in una chat.

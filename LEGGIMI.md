# Il container del micio: i tre siti

Questo progetto contiene **tre siti** che condividono lo stesso stile:

| Cartella | Sito | Indirizzo previsto |
|---|---|---|
| `sites/hub` | Il container del micio (fai da te e lavori artigianali) | `dominio.it` |
| `sites/doccia` | Un tetto per la doccia (spiegazione + pagina «Mi interessa») | `doccia.dominio.it` |
| `sites/koi` | Carpe koi a Brescia (contatti e koi disponibili) | `koi.dominio.it` |

Tutto è un sito statico: veloce, senza database, senza aggiornamenti da fare. Testi, foto e articoli si cambiano da un **pannello di modifica** (Sveltia CMS) raggiungibile a `…/admin/` di ciascun sito.

---

## 1. Messa online (una volta sola)

### a) Account da creare (tutti gratuiti)
1. **GitHub**: dove vive il progetto (e la cronologia di ogni modifica).
2. **Cloudflare**: ospita i siti e collega i sottodomini.
3. **Web3Forms** (web3forms.com): fa arrivare per email i messaggi dei moduli. Si inserisce la propria email e si riceve una *chiave*.

### b) Caricare il progetto su GitHub
Crea un repository (anche privato) e carica tutta questa cartella. Non caricare `node_modules`, `preview` e le cartelle `_site` (il file `.gitignore` le esclude già).

### c) Creare i tre siti su Cloudflare
In Cloudflare → *Workers & Pages* → collega il repository GitHub, **tre volte**, con queste impostazioni:

| Sito | Comando di build | Cartella di output |
|---|---|---|
| hub | `npm run build:hub` | `sites/hub/_site` |
| doccia | `npm run build:doccia` | `sites/doccia/_site` |
| koi | `npm run build:koi` | `sites/koi/_site` |

La cartella principale (root) resta quella del repository. Poi, in ogni progetto, aggiungi il dominio personalizzato (`dominio.it`, `doccia.dominio.it`, `koi.dominio.it`).
*Nota:* Cloudflare sta spostando alcune funzioni da «Pages» a «Workers»: se i nomi nel pannello sono diversi, cerca «static assets / sito statico da repository GitHub».

### d) Accesso al pannello di modifica
Il pannello salva le modifiche su GitHub, quindi serve un piccolo servizio di login gratuito:
1. Usa il progetto **sveltia-cms-auth** (Cloudflare Worker, istruzioni sul suo repository GitHub). Ti dà un indirizzo tipo `https://qualcosa.workers.dev`.
2. In ciascun file `sites/…/src/admin/config.yml` sostituisci:
   - `DA_COMPILARE/container-del-micio` con `tuoutente/nome-repository`;
   - `https://DA_COMPILARE.workers.dev` con l'indirizzo del tuo Worker.
3. Apri `https://dominio.it/admin/` e accedi con GitHub.

*Da verificare al momento della configurazione:* i dettagli del Worker cambiano nel tempo, segui sempre le istruzioni aggiornate del progetto.

### e) Dati personali da inserire (dal pannello: «Contatti e dati» → «I miei contatti e dati del sito»)
- email, WhatsApp, telefono;
- **chiave Web3Forms** (altrimenti i moduli restano spenti);
- il tuo nome e cognome (per la pagina Privacy);
- l'indirizzo del sito (es. `https://dominio.it`).

Nella pagina «Pagina principale» del sito principale, controlla che gli indirizzi dei due progetti siano quelli veri (`https://doccia.dominio.it`, `https://koi.dominio.it`) e, nel sito doccia e koi, il collegamento al sito principale (`hub_url` in `src/_data/site.json`, una volta sola).

---

## 2. Uso quotidiano (senza chiedere a nessuno)

**Dove trovo cosa nel pannello**

| Voce del menu | A cosa serve |
|---|---|
| Articoli e novità | Scrivere articoli con foto, didascalie e video |
| Pagine del sito | I testi e le foto delle pagine (principale, «Mi interessa», koi in vendita) e l'ordine delle sezioni |
| Aspetto e stile | Colori, caratteri, decorazioni: per tutto il sito o per una pagina sola |
| Contatti e dati | Email, WhatsApp, modulo di contatto, menu in alto |

Apri `…/admin/` del sito che vuoi modificare.

**Scrivere un aggiornamento (foto + fatti + video)**
1. «Articoli e novità» → *Nuovo*. Nell'elenco degli articoli dovresti vedere la miniatura della foto di copertina.
2. Titolo, data, riassunto breve (compare nell'elenco).
3. **Foto di copertina**: carica una foto qualsiasi, il sito la ridimensiona e la converte da solo.
4. **Video YouTube**: incolla il link. Se c'è, il video appare in cima all'articolo al posto della foto (e nell'elenco compare l'etichetta «Video»).
5. Testo e, se serve, «Foto sotto il testo (con didascalia)».
6. *Pubblica*: dopo uno o due minuti l'articolo è online.

**Cambiare un testo o una foto del sito**
«Pagine del sito» → «Pagina principale» → modifica il campo → *Pubblica*. Ogni campo comincia con il nome della sezione del sito a cui appartiene (per esempio «Chi sono: Testo»). Se il pannello mostra il pulsante di anteprima o per aprire la pagina online, usalo per controllare il risultato (la versione online si aggiorna dopo la pubblicazione).

**Cambiare l'aspetto del sito** (ogni sito ha il suo)
«Aspetto e stile» → «Colori, caratteri e stile (tutto il sito)»:
- **Tema di partenza**: Banco di lavoro, Acqua e vetro, Stagno, Fienile, Industriale, Notte, Minimale.
- **Colori**: sfondo, testo, colore principale, evidenziatore, colore scuro. Lascia vuoto un campo per usare il colore del tema. Il sito calcola da solo i colori derivati e corregge i testi poco leggibili (sui pulsanti e sullo sfondo).
- **Caratteri**: sei abbinamenti già pronti per titoli e testo.
- **Decorazioni**: la fascia sotto il menu e sopra il piè di pagina (righello da banco di lavoro, onde, scaglie come i koi, gocce, piastrelle, linea tratteggiata o nessuna), etichette (nastro di carta, pillola o semplici), cornice delle foto (inclinata, dritta, nessuna), ombra dei pulsanti, angoli, prima sezione chiara o scura.
  Di partenza il sito principale usa il righello, il sito doccia le gocce e il sito koi le scaglie: puoi cambiarle quando vuoi.

**Cambiare l'aspetto di una sola pagina**
- «Aspetto e stile» → «Stile di una pagina sola (facoltativo)» → *Aggiungi pagina*. Scegli la pagina (principale, elenco aggiornamenti, tutti gli articoli, privacy, ecc.) e cambia solo quello che vuoi: tutto il resto resta come nell'aspetto del sito.
- Per **un solo articolo**: dentro l'articolo, apri «Stile solo di questo articolo (facoltativo)».
- Se in una pagina scegli un altro *Tema di partenza*, quella pagina parte da quel tema: i colori personalizzati del sito non si mescolano.
- Ordine di priorità: aspetto del sito, poi «tutti gli articoli», poi la pagina precisa, poi l'articolo stesso (l'ultimo vince).

**Cambiare la struttura della pagina principale**
«Pagine del sito» → «Ordine delle sezioni della pagina principale»: trascina le voci per riordinarle e usa l'interruttore per mostrarle o nasconderle. Le voci del menu che puntano a una sezione nascosta spariscono da sole. L'apertura della pagina (titolo e foto in alto) resta sempre per prima.

**Koi disponibili** (sito koi)
«Pagine del sito» → «Koi in vendita (elenco e foto)»: aggiungi una scheda per ogni koi (foto, misura, prezzo, note) e imposta lo stato: *Disponibile*, *Riservato*, *Venduto* o *Nascosto*.

**Annullare un errore**
Ogni modifica è salvata su GitHub con la sua cronologia: si può sempre tornare indietro.

---

## 3. Pagamenti (da collegare più avanti)
Il sito è già predisposto. Nel sito doccia c'è un pulsante «Acquista» spento: quando avrai un link di pagamento (Stripe Payment Links, una piattaforma per prodotti digitali, ecc.) basta attivarlo dal pannello e incollare il link. Sul sito koi si possono aggiungere pulsanti di pagamento allo stesso modo.
Prima di vendere con continuità confrontati con il tuo commercialista su inquadramento, fatturazione e IVA.

## 4. Statistiche
Facoltative e senza cookie: **Cloudflare Web Analytics**. Crea il sito in Cloudflare Web Analytics, copia il codice e incollalo in «Contatti e dati» → «I miei contatti e dati del sito». Se lasci il campo vuoto non viene caricato nulla.

## 5. Cose da sapere
- I testi attuali sono una **bozza**: rileggili tutti e adattali (soprattutto «Chi sono», le domande frequenti e il testo della pagina Privacy, che va verificato prima della pubblicazione).
- Le schede dei koi sono d'esempio: sostituiscile con quelle vere.
- Le foto sono segnaposto finché non ne carichi di vere.
- Se un campo non ti serve, lascialo com'è: non rompi nulla.

## 6. Per chi mette le mani nel codice
```
npm install
npm run dev:hub        # anteprima locale del sito principale (porta 8080)
npm run dev:doccia
npm run dev:koi
npm run build          # costruisce i tre siti
npm run preview        # anteprima unica con i tre siti collegati (cartella preview/)
```
Lo stile comune è in `shared/assets/base.css`, i temi e i colori derivati in `shared/theme.js`, i modelli di pagina in `shared/_includes/` e le sezioni della home in `shared/_includes/sections/`.
Per aggiungere un tema pronto basta una riga in `PRESETS` dentro `shared/theme.js`; per un nuovo abbinamento di caratteri una riga in `FONT_PAIRS` (e il pacchetto `@fontsource/...` corrispondente).

## 7. Perché Sveltia e non TinaCMS
Con Eleventy, TinaCMS offre un pannello a moduli come Sveltia, ma richiede un account Tina Cloud e chiavi aggiuntive. Sveltia funziona già con i tre siti e con il solo GitHub. Se in futuro vorrai provare Tina, i contenuti sono in file normali (Markdown e JSON) e restano compatibili.

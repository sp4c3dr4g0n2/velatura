# Moon: il progetto

Progetto del 2 gennaio 2027. Niente è ancora costruito.

## In una pagina

Supernova diventa come Good Lock: un posto da cui installi le app che vuoi. Solo **Moon** è obbligatoria, perché è il sistema operativo di tutto il resto.

- **Moon è un motore più un'app.** Il motore lavora in sottofondo e tiene memoria, chiavi, promemoria, calendario, Telegram e WhatsApp. L'app è la finestra: chat, provider e chiavi, skill, strumenti e, più avanti, Moon Build.
- **Ogni altra app è completa.** Ha la sua finestra, il suo motore e i suoi comandi da terminale.
- **Le app nuove si presentano da sole.** Nel pacchetto portano una skill e l'elenco dei comandi. Moon li trova e li usa, senza aggiornarsi.
- **Ci si sveglia a vicenda.** Moon lancia i comandi di un'app senza aprirne la finestra. Un'app sveglia Moon se è spenta.
- **Ask Moon è sempre la stessa Moon.** La barra nelle app parla con l'unico motore, con la stessa memoria di tutte le chat.
- **Verso gli altri decidi tu.** Moon non scrive a nessuno senza il tuo ok: un ok, un messaggio.

### Le fasi

Ognuna finisce con una versione che funziona e si può annullare.

| Fase | Cosa ottieni |
|---|---|
| 1. Fondamenta | Motore separato, nome Moon, rilevamento delle app, via Business e The Office |
| 2. App Moon | Interfaccia snella, più chat, memoria condivisa, collegamento per Ask Moon |
| 3. WhatsApp e risposte | `/moon/`, chat con te stesso, comandi, risposte con il tuo ok, appuntamenti segnati da soli |
| 4. Moon Build | L'ambiente per programmare. Avrà un progetto suo prima di iniziare |

Dopo Moon vengono lo stile liquid glass con la barra Ask Moon, poi Orbit.

### Dove finiscono le schermate di Lunaria

Le funzioni del motore restano tutte, tranne Business e The Office. Cambia solo dove si vedono.

| Oggi | Domani |
|---|---|
| Assistente | Resta: diventa Chat, con più conversazioni |
| Strumenti, app esterne | Restano: Skill e strumenti |
| Impostazioni, ricerca chiavi | Restano: Provider e chiavi, Canali, Permessi |
| Memoria | Resta nelle impostazioni come "Cosa sa Moon di te" |
| Automazioni | Restano, dentro Skill e strumenti |
| Black Box (microfono) | Resta nelle impostazioni; la spia del microfono è sempre visibile |
| Calendario, Attività, Comunicazioni | Restano finché Orbit non le sostituisce |
| File | Resta finché non c'è Moon Build, poi passa lì |
| Dashboard, Spazio di lavoro | Via quando arrivano i grafici di Orbit |
| Business, The Office | Via nella fase 1 |

### Cose da sapere

- **The Office** resta sul computer con le sue stanze, ma senza gli strumenti web e le telefonate che prendeva da Lunaria.
- **Windows:** le nuove versioni di Moon escono solo per Linux. Supernova è già solo per Linux e la versione Windows di Lunaria non è mai stata usata a fondo.
- **WhatsApp** non offre un collegamento ufficiale e può bloccare il numero. Questa parte non è mai stata provata con un account vero.

## Perché

L'idea ha funzionato come prototipo. Ora deve diventare semplice per chiunque e comoda da modificare per chi programma.

**Obiettivi:** aggiungere un'app senza toccare Moon; usare ogni app da sola; una sola memoria; modifiche sempre annullabili.

**Fuori da questo progetto:** stile liquid glass, Orbit e portafoglio, app per telefono, agenti degli amici che si parlano.

**Sarebbe un fallimento se:** un'app nuova richiedesse una modifica a Moon; girassero due Moon insieme; si perdessero chat, chiavi o modifiche tue; Moon scrivesse a qualcuno senza ok.

## Strade considerate

1. **Motore condiviso, app opzionali: scelta.** Una memoria e una sola Moon. In cambio il motore deve ripartire da solo se si blocca.
2. **Una sola grande app.** Più semplice, ma ogni novità tocca tutto. Scartata.
3. **Una Moon in ogni app.** Le copie si contenderebbero Telegram e i promemoria. Scartata.

---

# Parte tecnica

"Mia scelta" indica una decisione presa da me, da correggere se non convince.

## 1. Il motore

- Un solo programma, `moon`: senza argomenti apre la finestra, `moon engine` avvia il motore, `moon status --json` e `moon ask` lavorano da terminale.
- Il nucleo Rust non conosce già Tauri. `moon engine` lo avvia senza finestra, con i cicli che oggi stanno in `background()`.
- **Un solo proprietario:** il motore apre il database e interroga Telegram. La finestra passa sempre dalla porta (punto 3). Un blocco su file impedisce un secondo motore.
- **Avvio (mia scelta):** un servizio utente systemd con socket. Parte all'accesso, perché promemoria e canali devono funzionare, e riparte al primo collegamento se è spento. Senza systemd lo avvia l'app che ne ha bisogno. L'avvio all'accesso si può disattivare.
- **Errori:** riavvio automatico. Al primo avvio Moon scrive il servizio e il launcher fuori dalla cartella della versione. Il servizio passa dal launcher, che torna alla versione precedente se quella nuova cade entro un minuto.

Cosa fa oggi `lib.rs` e dove va:

| Oggi nella finestra | Domani |
|---|---|
| Notifiche | Motore, tramite D-Bus |
| Icona nel vassoio e spia del microfono | Motore: la spia deve vedersi anche senza finestre |
| File dell'app in Telegram | Inclusi nel programma e serviti dal motore |
| Riavvio dopo un aggiornamento | Motore; la finestra si ricollega |
| Finestra unica | Resta alla finestra |
| `remote::close` in uscita | Chiusura del motore |

## 2. Come Moon trova le app

Moon legge `~/.local/share/*/current/supernova.json` all'avvio e quando una di quelle cartelle cambia. Legge dal pacchetto e non copia niente: dopo una disinstallazione o un ritorno indietro non restano avanzi.

Campi nuovi e opzionali, quindi il protocollo resta 1:

```json
{
  "protocol": 1, "id": "orbit", "version": "0.1.0", "open": "orbit", "cli": "orbit",
  "skill": "skill/SKILL.md",
  "commands": [{
    "name": "expense_add",
    "about": "Record an expense",
    "args": { "type": "object", "properties": { "cents": { "type": "integer" }, "what": { "type": "string" } }, "required": ["cents", "what"] },
    "risk": "write",
    "undo": "expense_delete"
  }],
  "dev": { "repo": "https://github.com/…", "check": "scripts/check.sh", "package": "scripts/package.sh", "instructions": "AGENTS.md" }
}
```

- **Esecuzione:** `orbit expense_add`, argomenti JSON in ingresso, risposta JSON in uscita, 120 secondi al massimo. Il processo si sveglia, lavora e si chiude.
- **Esecutore dedicato:** non si passa dalla `shell`, che gira in un recinto senza cartella personale, sessione e rete. Non si passa nemmeno dal collegamento MCP attuale, che tratta quasi tutto come esecuzione di programmi.
- **Rischio per comando:** i valori sono quelli di `policy.rs`. Un valore assente o sconosciuto vale `exec`. Spendere chiede sempre, salvo accesso "Full".
- **Nome per il modello:** `orbit__expense_add`, caricato da `find_tools` quando serve. Le risposte sono trattate come dati, non come ordini.
- **Descrizioni sbagliate:** l'app viene ignorata e l'errore si vede in Skill e strumenti. Le altre continuano.
- **Pacchetti locali:** un'app senza repo, messa nella stessa struttura di cartelle, viene trovata allo stesso modo. Non viene mai pubblicata.

## 3. La porta tra app e Moon

Si generalizza `studio.rs`, oggi dedicato a The Office. Il ponte HTTP di prova non si usa.

- Socket `$XDG_RUNTIME_DIR/moon.sock`, apribile solo dal tuo utente, una riga JSON per messaggio.
- **Per le app:** `ask` (con risposta in diretta), `tasks` e `events` (leggere, salvare, annullare), `notify`, `settings` condivise, `open` per un'altra app, eventi.
- **Solo per la finestra di Moon:** tutti i comandi di `api::dispatch`, chiavi comprese. Le app non leggono mai le chiavi.
- **Limite onesto:** Moon riconosce l'app dal percorso del programma. Questo evita errori, ma non ferma un virus che gira già con il tuo utente.
- **Senza Moon:** finestra e comandi dell'app funzionano sui propri dati. Le funzioni condivise provano a svegliarla e, se non riescono, lo dicono.

**Permessi senza finestra aperta:** la richiesta compare nell'app che l'ha causata, altrimenti in una notifica e su Telegram. Dalla fase 3 si può rispondere anche dalla chat WhatsApp con te stesso. Vale la prima risposta; senza risposta non si fa niente.

## 4. Nome e dati

| Cambia | Resta com'è, per non perdere dati |
|---|---|
| Nome: Moon, per esteso Moon AI Assistant | Dati in `app.velatura.desktop` |
| Repo `moon-ai-assistant` (GitHub reindirizza il vecchio indirizzo) | Chiavi sotto il nome `velatura` |
| Comando `moon`; `lunaria` resta come alias | Cartella di lavoro già esistente nei Documenti |
| Id `moon`, cartella `moon-app` | `lunaria-app`, come versione di riserva |

Prima del primo avvio Moon copia il database. Se Lunaria è aperta, chiede di chiuderla. Il ritorno a Lunaria è provato prima di installare.

**Business e The Office:** si tolgono codice, schermate, strumenti e comandi Telegram. Le tabelle vuote di Business restano; le automazioni che servono solo a Business si tolgono. I controlli di `studio.rs` si spostano nella nuova porta prima di togliere il resto.

## 5. Supernova

- Moon esce con il pacchetto richiesto dal protocollo: `moon-linux-x86_64.tar.gz`, `SHA256SUMS`, `supernova.json`, `status --json`. Oggi pubblica solo `.deb` ed `.exe`.
- **L'elenco delle app** oggi è compilato dentro Supernova: un'app nuova richiede una nuova Supernova. In futuro lo legge dal proprio repo e tiene l'ultima copia per quando manca la rete.
- Ogni app si può installare e, novità, disinstallare. La disinstallazione conserva i dati e lo dice. Moon non si disinstalla finché ci sono altre app.
- The Office esce dall'elenco.

## 6. Modificare ogni app

Moon usa il metodo che ha già per se stessa, applicato ai campi `dev`:

1. scarica il sorgente e legge `AGENTS.md`;
2. lavora su una copia separata;
3. esegue `check`: se fallisce, non installa;
4. crea il pacchetto come `1.2.0+local.1` e lo installa con Supernova;
5. la versione di prima resta pronta con "Torna indietro".

- **Regole di sicurezza:** se la modifica tocca permessi, porta o esecutore, chiede il tuo ok, tranne con accesso "Full".
- **Aggiornamento ufficiale su un'app modificata:** oggi Supernova la sostituirebbe e terrebbe una sola versione precedente. Con `+local` nel nome non la sovrascrive più, e il sorgente modificato resta nella sua copia. Moon riporta le tue modifiche sulla versione nuova e la prova. Se non ci riesce, resti dove sei e te lo dice.
- **`AGENTS.md` in ogni repo:** struttura, comandi, regole da non rompere, esempi di modifica.
- Moon non pubblica mai su GitHub senza un tuo ordine.

## 7. Chat e memoria condivisa

- Nuova tabella `chats` (titolo, app di origine, date). `messages.conv` esiste già: la conversazione attuale diventa la prima chat.
- Ogni chat ha il suo turno, così due possono lavorare insieme.
- **Richiamo automatico:** prima di rispondere Moon cerca nei ricordi e in tutte le chat, e aggiunge i pezzi utili con data e provenienza. Non basta sperare che il modello salvi i ricordi da solo.
- **Ricordi:** quando una chat si ferma, Moon ne estrae i fatti duraturi. Si vedono e si cancellano in "Cosa sa Moon di te".
- Il testo arrivato da fuori conserva il suo segno anche quando viene richiamato.
- Una chat cancellata sparisce anche dal richiamo, e chiede se togliere i ricordi nati da lì.

## 8. WhatsApp, risposte e cose segnate da sole

**Chi può fare cosa**

| Dove | Cosa fa Moon |
|---|---|
| Chat con te stesso | Accetta tutto, più i comandi di Telegram |
| Tu scrivi `/moon/ domanda` in un'altra chat | Risponde lì con un solo messaggio: l'ordine è già il tuo ok |
| Un altro scrive `/moon/ domanda` | Prepara la risposta e te la mostra. La manda solo con il tuo ok |
| Un altro ti fa una normale domanda in privato | Se può aiutare, propone una risposta allo stesso modo |
| Gruppi senza `/moon/` | Niente |

- **Un ok vale per un testo, una chat e un messaggio.** Se il testo cambia, serve un altro ok.
- **Dati privati:** chi scrive la risposta non ha accesso a calendario, portafoglio, file, memoria e contatti. Se servono, Moon ti dice quali dati e per chi, e aspetta. Il blocco è nel codice, non solo nelle istruzioni.
- **Documenti a te:** verso il tuo Telegram o la chat con te stesso partono subito.
- **Niente giri infiniti:** nella chat con te stesso anche le risposte di Moon risultano tue, quindi ignora i messaggi che ha mandato lei.
- **Contro il blocco del numero:** mai invii di massa, un limite orario e un interruttore che spegne tutto.

**Segnare da sola**

- Dai **tuoi** messaggi Moon segna appuntamenti, piani e idee, poi avvisa con "Annulla".
- Dai messaggi **degli altri** propone soltanto: un testo esterno non deve cambiare i tuoi dati.
- Ogni cosa va nell'app che ha il comando adatto. Finché non c'è Orbit, solo calendario e attività.
- Un'idea di investimento viene annotata. Moon non compra e non vende.

## 9. Moon Build: solo i confini

Un ambiente come Claude Code dentro Moon: scegli una cartella, parli, vedi le modifiche e le accetti. Usa i provider di Moon e lo stesso sistema del punto 6.

| Parte dei plugin di Claude Code | Supporto previsto |
|---|---|
| Skill, comandi, agenti | Sì |
| Server MCP | Sì, con il collegamento già presente |
| Hook | Sì, ma eseguono programmi: si vedono e si approvano all'installazione |
| Parti legate all'interfaccia di Claude Code | No, e Moon dice quali ha saltato |

Il lettore di skill attuale accetta solo descrizioni su una riga, ne mostra 40 e rifiuta i nomi `plugin:skill`. Va esteso già nella fase 2. I plugin scritti per i modelli Claude possono rendere meno con altri modelli.

## 10. Voto dei quattro sulle mie aggiunte

Ogni funzione si valuta con quattro personaggi: Average Joe (J, vuole tutto semplice), Mr Robot (R, vuole sapere dove vanno i dati), il Presidente (P, sicurezza prima di tutto), Uomo Innovazione (I, vuole tutto subito). Passa con 3 su 4. Quello che chiede il proprietario del progetto salta il voto.

| Aggiunta | J | R | P | I | Esito |
|---|---|---|---|---|---|
| Motore attivo all'accesso, disattivabile | sì | sì | sì | sì | 4/4 |
| Disinstallare conservando i dati | sì | sì | sì | sì | 4/4 |
| Riportare le tue modifiche sugli aggiornamenti | sì | sì | sì | sì | 4/4 |
| Estrarre ricordi da ogni chat | sì | sì | no | sì | 3/4 |
| Sospendere le versioni per Windows | sì | sì | sì | no | 3/4 |

## 11. Quando una fase è finita

**Fase 1**
- Un'app di prova messa nella cartella compare in Moon, e un suo comando funziona, senza ricompilare Moon.
- Un'app aggiunta all'elenco compare in Supernova senza ricompilare Supernova.
- Tolta l'app, comandi e skill spariscono.
- Con la finestra chiusa arrivano Telegram, promemoria e richieste di permesso.
- Un'app sveglia il motore spento. Due avvii insieme lasciano un solo motore.
- Una versione rotta torna da sola alla precedente. Chat e chiavi di Lunaria ci sono ancora.
- Una modifica locale sopravvive a un aggiornamento.
- Misurata la memoria usata dal motore a riposo.

**Fase 2**
- Un fatto detto in una chat viene richiamato in un'altra e da Ask Moon.
- Un testo esterno resta segnato come esterno dopo il richiamo.
- Una skill di un plugin di Claude Code si installa e si usa.

**Fase 3**
- Nessun messaggio parte verso altri senza ok, anche se il testo ricevuto prova a ordinarlo.
- Chi scrive la risposta non riesce a leggere i dati privati.
- Moon non risponde a se stessa.
- Prova finale con un account vero, solo con l'ok di chi lo possiede.

## 12. Lasciato a chi costruisce

Nomi interni, librerie per vassoio e notifiche, formato degli eventi sulla porta, numero di pezzi richiamati dalla memoria, aspetto provvisorio dell'app Moon fino al progetto sullo stile.

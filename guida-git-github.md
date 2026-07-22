# Guida Git + GitHub — Collegare il repository locale al remoto

Riepilogo della sessione: come agganciare un repository Git locale a GitHub, autenticazione (HTTPS e SSH), push/pull, e gestione delle credenziali.

---

## Indice

1. [Autenticazione: HTTPS vs SSH](#1-autenticazione-https-vs-ssh)
2. [Creare un repository locale e collegarlo a GitHub](#2-creare-un-repository-locale-e-collegarlo-a-github)
3. [Simulare una modifica esterna e scaricarla con `git pull`](#3-simulare-una-modifica-esterna-e-scaricarla-con-git-pull)
4. [Gestione delle credenziali HTTPS](#4-gestione-delle-credenziali-https)
5. [Passaggio a SSH](#5-passaggio-a-ssh)
6. [Cambiare un remote esistente da HTTPS a SSH](#6-cambiare-un-remote-esistente-da-https-a-ssh)
7. [Pulizia post-migrazione](#7-pulizia-post-migrazione)
8. [Tabella riassuntiva dei nuovi comandi](#8-tabella-riassuntiva-dei-nuovi-comandi)
9. [Domanda frequente — La SSH vale per tutti i repository?](#9-domanda-frequente--la-ssh-vale-per-tutti-i-repository)

---

## 1. Autenticazione: HTTPS vs SSH

Quando fai `git push`, GitHub deve sapere che sei tu. Ci sono due strade:

**HTTPS (token)**
- Usi l'URL `https://github.com/utente/repo.git`
- Alla prima `push` chiede username e password — ma GitHub non accetta più la password vera dal 2021, serve un **Personal Access Token (PAT)**, generato da GitHub e usato al posto della password.
- Pro: setup rapido, funziona ovunque anche su reti che bloccano SSH.
- Contro: il token va gestito e rigenerato se scade.

**SSH (chiave)**
- Usi l'URL `git@github.com:utente/repo.git`
- Si genera una coppia di chiavi (pubblica/privata) una volta sola, si carica la chiave pubblica su GitHub, e da lì in poi non chiede più nulla.
- Pro: zero attriti dopo il setup iniziale.
- Contro: il setup iniziale è un po' più lungo.

**Scelta fatta in sessione:** si è partiti con HTTPS per la rapidità di setup, poi si è passati a SSH per eliminare la richiesta ripetuta del token.

---

## 2. Creare un repository locale e collegarlo a GitHub

### Setup del token (per HTTPS)

GitHub → foto profilo → **Settings → Developer settings → Personal access tokens (classic) → Generate new token (classic)**, permesso **repo**, copiare il token subito (viene mostrato una sola volta).

### Repository in locale

```bash
mkdir sito-web
cd sito-web
git init

echo "<h1>Home page</h1>" >> index.html
git add index.html
git commit -m "Creata home page"
```

### Repository gemello su GitHub

Su GitHub: **New repository**, stesso nome (`sito-web`), **senza** spuntare "Add a README" — altrimenti GitHub crea già un commit e il locale diverge subito da zero.

### Collegare locale e remoto

```bash
git remote add origin https://github.com/tuo-utente/sito-web.git
git remote -v
```

**Cos'è `git remote -v`:** mostra l'elenco dei remote configurati nel repository, con il relativo URL. La `-v` ("verbose") mostra i dettagli; senza, si vedrebbero solo i nomi. È un comando di sola verifica, non modifica nulla — serve a controllare che il collegamento sia stato configurato con il nome e l'URL giusti prima di procedere.

**Concetto chiave — cos'è un `remote`:** `origin` **non è il nome del repository** (quello è `sito-web`, visibile nell'URL, su GitHub, nella cartella). `origin` è solo un **soprannome locale**, un'etichetta che il proprio Git usa per non dover scrivere l'URL intero ogni volta — un po' come la voce "Casa" salvata in rubrica al posto di un numero di telefono. Si potrebbe chiamare in qualunque modo (es. `git remote add sitogithub ...`); `origin` è solo la convenzione standard che tutti usano per abitudine.

```bash
git push -u origin master
```

**Cosa fa `git push -u origin master`:** sono due operazioni distinte, nell'ordine:
1. **`push`** → invia davvero i commit locali al remoto. Prima di questo comando, su GitHub non c'era ancora nulla di questi file.
2. **`-u origin master`** (`--set-upstream`) → stabilisce un collegamento permanente ("tracking") tra il branch locale `master` e il branch `master` su `origin`. Grazie a questo, dalle volte successive basta scrivere `git push` o `git pull` senza specificare altro.

Distinzione utile: con `git remote add` si dice a Git *dove si trova* il repository giusto (si prepara l'indirizzo, ma non si invia ancora nulla); con `git push -u` i dati viaggiano davvero **e** si stabilisce il collegamento di tracking, nello stesso comando.

Alla richiesta di credenziali (con HTTPS):
- **Username** → il proprio username GitHub
- **Password** → si incolla il **token**, non la password reale dell'account

---

## 3. Simulare una modifica esterna e scaricarla con `git pull`

Per simulare un collaboratore esterno che modifica il codice, si modifica un file **direttamente dall'interfaccia web di GitHub** (icona matita su un file → modifica → Commit changes, direttamente sul branch `master`).

A questo punto GitHub ha un commit che il locale non ha ancora visto: le due storie sono divergenti, in modo analogo a due branch locali divergenti — solo che uno dei due "branch" vive su GitHub.

```bash
git pull
```

**Cosa fa `git pull`:** è la combinazione di due comandi:
- `git fetch` → scarica i nuovi commit dal remoto, ma non li applica ancora ai file locali
- `git merge` → li fonde nel branch locale (stesso meccanismo dei merge già visti tra branch locali)

Se in locale non si sono fatti commit nel frattempo, il risultato è un **fast-forward**: Git sposta semplicemente il puntatore in avanti, senza creare un merge commit — esattamente il concetto già visto nella guida base per i merge senza divergenza.

Dopo un fast-forward riuscito, `git log --oneline --graph --all` mostra `HEAD -> master` e `origin/master` sullo stesso commit: branch locale e remoto sono perfettamente allineati.

---

## 4. Gestione delle credenziali HTTPS

Con HTTPS, di norma il token viene richiesto ad ogni `push`/`pull`, a meno di dire al sistema di ricordarlo.

```bash
git config --global credential.helper store
```

- Salva le credenziali (username + token) in **`~/.git-credentials`**, un file **globale**, situato nella home dell'utente — **non** dentro la cartella `.git` del singolo repository. Questo perché il credential helper con `--global` vale per tutti i repository presenti e futuri, non solo per uno specifico.
- Il contenuto è salvato **in chiaro**, non cifrato: chiunque abbia accesso all'utente su quel computer può leggerlo con un semplice `cat ~/.git-credentials`.
- **Non ha una propria scadenza**: il file resta valido finché è valido il **token stesso**, in base alla scadenza scelta su GitHub al momento della creazione (es. 90 giorni, oppure "No expiration" se scelto così). Se il token scade, GitHub lo rifiuta e viene richiesto di reinserirne uno nuovo.

Alternativa più prudente (cache temporanea invece che permanente):

```bash
git config --global credential.helper 'cache --timeout=3600'
```

Ricorda le credenziali per un'ora (3600 secondi), poi le richiede di nuovo.

**Trade-off HTTPS + store:**

| Aspetto | `credential.helper store` |
|---|---|
| Dove | `~/.git-credentials`, globale, non cifrato |
| Comodità | Massima, non chiede mai finché il token è valido |
| Sicurezza | Bassa — chiunque acceda all'utente legge il token in chiaro |
| Scadenza | Solo quella impostata sul token |

---

## 5. Passaggio a SSH

```bash
ssh-keygen -t ed25519 -C "tuaemail@esempio.com"
```

Genera una coppia di chiavi: premendo Invio alle tre domande si accettano i default (percorso, passphrase vuota o meno).

- **Chiave pubblica** (`~/.ssh/id_ed25519.pub`): può essere condivisa liberamente, è quella da registrare su GitHub.
- **Chiave privata** (`~/.ssh/id_ed25519`, senza estensione): non va mai condivisa con nessuno, resta solo sul proprio computer.

```bash
cat ~/.ssh/id_ed25519.pub
```

Il contenuto va incollato su GitHub in: **Settings → SSH and GPG keys → New SSH key** (titolo a piacere, es. nome del laptop).

Verifica:

```bash
ssh -T git@github.com
```

Alla prima esecuzione chiede conferma dell'identità del server (rispondere `yes`). Se tutto va bene, risponde con un messaggio di autenticazione riuscita.

---

## 6. Cambiare un remote esistente da HTTPS a SSH

Non serve riclonare il repository: basta cambiare l'URL a cui punta il remote già esistente.

```bash
git remote set-url origin git@github.com:tuo-utente/repository.git
git remote -v
```

L'etichetta `origin` resta la stessa, cambia solo l'indirizzo a cui punta (da `https://...` a `git@github.com:...`).

Da questo momento, `git push` e `git pull` non richiedono più credenziali: passano silenziosamente attraverso la chiave SSH registrata.

---

## 7. Pulizia post-migrazione

Passare a SSH **non disattiva automaticamente** un eventuale token HTTPS creato in precedenza: il token resta valido su GitHub finché non viene revocato manualmente o finché non arriva la sua scadenza naturale.

Per revocarlo (operazione da fare su GitHub, non da terminale):

1. GitHub → foto profilo → **Settings**
2. **Developer settings → Personal access tokens (classic)**
3. Individuare il token → **Delete**

Se in precedenza era stato attivato `credential.helper store`, conviene ripulire anche il file locale che conteneva il token in chiaro:

```bash
cat ~/.git-credentials   # verifica cosa contiene prima di cancellare
rm ~/.git-credentials    # non più necessario, ora si usa SSH
```

---

## 8. Tabella riassuntiva dei nuovi comandi

| Comando | Cosa fa |
|---|---|
| `git remote add <nome> <url>` | Crea un'etichetta locale (di solito `origin`) che punta a un URL remoto |
| `git remote -v` | Mostra i remote configurati e i relativi URL (fetch/push) |
| `git remote set-url <nome> <nuovo-url>` | Cambia l'URL a cui punta un remote già esistente |
| `git push -u origin master` | Invia i commit al remoto e collega il branch locale a quello remoto (tracking) |
| `git push` | Invia i nuovi commit (una volta già impostato il tracking) |
| `git pull` | Scarica e integra i commit nuovi dal remoto (equivale a `fetch` + `merge`) |
| `git config --global credential.helper store` | Salva le credenziali in chiaro in `~/.git-credentials` |
| `git config --global credential.helper 'cache --timeout=N'` | Ricorda le credenziali temporaneamente, per N secondi |
| `ssh-keygen -t ed25519 -C "email"` | Genera una coppia di chiavi SSH (pubblica + privata) |
| `ssh -T git@github.com` | Verifica che l'autenticazione SSH con GitHub funzioni |

---

## 9. Domanda frequente — La SSH vale per tutti i repository?

**Domanda:** *"Se ho configurato Git per usare SSH su un repository, e poi creo un secondo repository completamente staccato dal primo, devo rifare qualcosa o la SSH vale comunque?"*

**Risposta breve:** **Sì, la SSH vale automaticamente anche per il secondo repository.** Non devi rigenerare chiavi, non devi ricaricare nulla su GitHub, non devi riconfigurare Git.

**Spiegazione:**

La chiave SSH **non è legata al progetto**, ma a due cose:
1. **Il tuo computer** (dove risiede la chiave privata, in `~/.ssh/`)
2. **Il tuo account GitHub** (dove hai caricato la chiave pubblica)

Quando crei un nuovo repository, l'unica cosa che devi fare è configurargli il remote con l'URL SSH:

```bash
# Primo repository
mkdir progetto-1
cd progetto-1
git init
git remote add origin git@github.com:tuo-username/progetto-1.git
git push -u origin main   # ✅ funziona con la SSH

# Secondo repository (completamente staccato, in un'altra cartella)
cd ..
mkdir progetto-2
cd progetto-2
git init
git remote add origin git@github.com:tuo-username/progetto-2.git
git push -u origin main   # ✅ funziona ANCORA con la STESSA SSH
```


**Cosa NON devi fare:**
- Rigenerare una nuova chiave SSH
- Ricaricare la chiave pubblica su GitHub
- Riconfigurare Git
- Fare nulla di diverso


**L'unica condizione:**
La SSH funziona per tutti i repository che **appartengono al tuo account GitHub** (o a cui hai permessi di scrittura).

---

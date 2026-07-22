# Guida Git — Trasferire file, branch e cronologia tra locale e remoto

Riferimento pratico per tutti i comandi che spostano dati tra il repository locale e quello remoto (GitHub o altro): push, pull, fetch, singoli file, singoli branch, e casi limite/critici.

Da leggere insieme a `guida-git-base.md` e `guida-git-github.md`, che coprono i concetti di base (staging, branch, merge) e il setup dell'autenticazione.

---

## Indice

1. [Concetto chiave: fetch vs pull vs push](#1-concetto-chiave-fetch-vs-pull-vs-push)
2. [Come leggere la sintassi `<remote> <src>:<dst>`](#2-come-leggere-la-sintassi-remote-srcdst)
3. [Push: mandare dati al remoto](#3-push-mandare-dati-al-remoto)
4. [Fetch e Pull: scaricare dati dal remoto](#4-fetch-e-pull-scaricare-dati-dal-remoto)
5. [Trasferire un singolo file (non tutto il branch)](#5-trasferire-un-singolo-file-non-tutto-il-branch)
6. [Trasferire un intero branch](#6-trasferire-un-intero-branch)
7. [Storie non collegate: `--allow-unrelated-histories`](#7-storie-non-collegate---allow-unrelated-histories)
8. [Casi critici e di emergenza](#8-casi-critici-e-di-emergenza)
9. [Tabella riassuntiva completa](#9-tabella-riassuntiva-completa)
10. [Errori comuni e come leggerli](#10-errori-comuni-e-come-leggerli)

---


## 1. Concetto chiave: fetch vs pull vs push

Prima di tutto, tre parole che si confondono facilmente:

| Comando | Direzione | Cosa fa davvero |
|---|---|---|
| `git fetch` | remoto → locale | Scarica i nuovi commit e li mette "in disparte" (nel branch `origin/<nome>`), **senza toccare** i tuoi file o il tuo branch locale |
| `git pull` | remoto → locale | `fetch` + `merge` (o `rebase`) automatico: scarica **e** unisce subito nel branch corrente |
| `git push` | locale → remoto | Invia i tuoi commit locali al remoto |

**Perché questa distinzione conta:** `fetch` è sempre sicuro, non modifica mai il tuo lavoro — puoi guardare cosa è arrivato (`git log origin/main`) prima di decidere se unirlo. `pull` invece unisce subito: comodo, ma se ci sono conflitti te li ritrovi in faccia senza preavviso. Nei casi delicati (repository condivisi, cronologie divergenti) conviene sempre `fetch` prima, ispezionare, poi `merge` manualmente.

---

## 2. Come leggere la sintassi `<remote> <src>:<dst>`

Questa è la parte che genera più ambiguità, quindi va fissata una volta per tutte.

```
git push <remote> <src>:<dst>
git pull <remote> <src>:<dst>
```

- **`<remote>`** → il nome del remote configurato (di solito `origin`), cioè "a quale indirizzo parlo".
- **`<src>`** (source) → il branch **di partenza**.
- **`<dst>`** (destination) → il branch **di arrivo**.
- **`:`** → separatore, si legge letteralmente "va a finire in / prende da".

La direzione della freccia cambia a seconda del comando, perché `push` e `pull` vanno in versi opposti:

### Con `push` (locale → remoto)

```bash
git push origin master:main
```

Si legge: *"prendi il mio branch locale `master`, e mandalo/scrivilo sul branch `main` del remote `origin`"*.

- `src` = branch **locale**
- `dst` = branch **sul remote**

Questo è utilissimo quando il branch locale e quello remoto hanno **nomi diversi** (es. locale ancora `master` per abitudine, remoto già migrato a `main`, come da convenzione GitHub odierna).

### Con `pull` (remoto → locale)

```bash
git pull origin main:master
```

Si legge: *"vai sul remote `origin`, prendi il suo branch `main`, e fondilo (o scrivilo) nel mio branch locale `master`"*.

- `src` = branch **sul remote**
- `dst` = branch **locale**

⚠️ **Attenzione, è il punto più insidioso:** la sintassi `<src>:<dst>` è identica nei due comandi, ma **"chi è locale" e "chi è remoto" si invertono** a seconda che tu stia facendo `push` o `pull`. Non è un'incoerenza di Git: è sempre "da dove leggo → dove scrivo", solo che con `push` parti da locale, con `pull` parti dal remoto.

### Caso senza `:`

```bash
git pull origin main
```

Qui non c'è nessun `:dst` esplicito: significa "scarica `main` dal remote e fondilo **nel branch su cui mi trovo ora**" (qualunque esso sia — Git non lo forza a chiamarsi allo stesso modo). È la forma più comune, usata quando i nomi combaciano o non importa specificarli.

---

## 3. Push: mandare dati al remoto

| Comando | Lettura | Effetto |
|---|---|---|
| `git push origin master` | "manda il mio `master` al `master` di origin" | Push semplice, stesso nome dei branch |
| `git push origin master:main` | "manda il mio `master` al `main` di origin" | Push con **rinomina**: utile per la transizione master→main |
| `git push -u origin master` | push + `--set-upstream` | Come sopra, ma imposta anche il collegamento di tracking (da quel momento basta `git push`) |
| `git push` | (nessun argomento) | Funziona solo se il tracking è già impostato: usa l'upstream configurato |
| `git push origin --delete <branch>` | "cancella `<branch>` sul remoto" | Elimina un branch **remoto** (non tocca la copia locale) |
| `git push origin :<branch>` | forma equivalente e più vecchia | Stesso effetto di `--delete` — `src` vuoto significa "non mandare nulla", quindi il `dst` viene cancellato |
| `git push --all origin` | — | Manda **tutti** i branch locali al remoto in un colpo solo |
| `git push --tags` | — | Manda tutti i tag locali non ancora presenti sul remoto |
| `git push --force` (o `-f`) | ⚠️ pericoloso | Sovrascrive la cronologia remota anche se diverge dalla tua — vedi sezione 8 |
| `git push --force-with-lease` | ⚠️ meno pericoloso di `-f` | Sovrascrive solo se nessun altro ha pushato nel frattempo; si rifiuta altrimenti |

---

## 4. Fetch e Pull: scaricare dati dal remoto

| Comando | Lettura | Effetto |
|---|---|---|
| `git fetch origin` | "scarica tutto da origin" | Aggiorna tutti i riferimenti `origin/<branch>`, senza toccare i file locali |
| `git fetch origin main` | "scarica solo `main` da origin" | Come sopra, ma solo per quel branch |
| `git pull origin main` | "scarica `main` e fondilo qui" | `fetch` + `merge` nel branch corrente |
| `git pull origin main:master` | "scarica `main`, scrivilo nel mio `master`" | Utile se sei su un branch diverso da quello in cui vuoi il risultato |
| `git pull --rebase origin main` | come sopra ma con `rebase` invece di `merge` | Riapplica i tuoi commit locali **sopra** quelli scaricati, invece di creare un merge commit — cronologia più lineare, ma riscrive i commit locali (evitare su branch già condivisi) |
| `git pull --ff-only` | "solo se è un fast-forward" | Si rifiuta di fare pull se servirebbe un vero merge — modo sicuro per accorgersi subito se le storie sono divergenti |
| `git pull --allow-unrelated-histories` | vedi sezione 7 | Permette di unire due storie che non hanno un antenato comune |

---

### 4.1 Caso d'uso di `git fetch origin`  —  vedere modifiche fatte su github in locale prima di fare merge nella propria Working Area

```bash
# 1. Scarica gli aggiornamenti
git fetch origin

# 2. Vedi quali branch sono cambiati
git branch -r                    # Elenca i branch remoti

# 3. Vedi i commit nuovi
git log origin/main --oneline    # Guarda i commit su origin/main
git log HEAD..origin/main --oneline  # Cosa c'è di nuovo che tu non hai

# 4. Vedi le differenze
git diff HEAD origin/main        # Confronta il tuo lavoro con il remoto

# 5. Solo ora decidi se fare il merge
git merge origin/main            # Ora unisci (equivale a git pull)

```

## 5. Trasferire un singolo file (non tutto il branch)

A volte non serve sincronizzare tutto un branch, ma solo recuperare/mandare un file specifico. Git non ha un "push di un file", perché push/pull lavorano per commit — ma ci sono strumenti equivalenti.

### Prendere un file da un altro branch (locale o remoto) senza fare merge

```bash
git checkout origin/main -- percorso/file.txt
```

Si legge: *"prendi `percorso/file.txt` esattamente come si trova su `origin/main`, e mettilo nella working directory del branch in cui sono ora"*. Già visto nella guida base per branch locali (`git checkout <branch> -- <file>`) — qui è lo stesso comando, applicato a un riferimento remoto invece che locale. Il file finisce in staging, pronto per `git commit`.

Versione più moderna (Git ≥ 2.23), stessa cosa:

```bash
git restore --source origin/main -- percorso/file.txt
```

### Scaricare un file da un URL grezzo di GitHub (senza usare Git)

Non è un comando Git, ma spesso è la via più rapida per un singolo file pubblico:

```bash
curl -O https://raw.githubusercontent.com/utente/repo/main/percorso/file.txt
```

Utile per esempio se non vuoi clonare tutto il repository solo per un file.

### "Push di un solo file" — perché non esiste davvero

Non si può inviare un singolo file senza un commit: il flusso corretto è comunque `add` → `commit` → `push`, ma limitando `add` a quel file soltanto:

```bash
git add percorso/file.txt
git commit -m "Aggiorna solo file.txt"
git push origin master
```

Il push invierà comunque **tutti** i commit non ancora presenti sul remoto, ma se hai fatto commit mirato a un solo file, l'effetto percepito è quello di "aver spostato solo quel file".

---

## 6. Trasferire un intero branch

### Portare un branch locale sul remoto per la prima volta

```bash
git push -u origin nome-branch
```

Crea il branch `nome-branch` anche sul remoto (se non esiste già) e lo collega in tracking.

### Scaricare un branch remoto che non esiste ancora in locale

```bash
git fetch origin
git switch nome-branch origin/nome-branch
```
Da Git 2.23 in poi, se esiste un solo remote e il branch `origin/nome-branch` esiste, `git switch nome-branch` (o il più vecchio `git checkout nome-branch`) lo crea automaticamente in locale già agganciato in tracking — non serve `git checkout -b`.

**Attenzione:** questa forma senza `-c` funziona solo perché in questo caso specifico Git indovina che vuoi creare il branch (non trova `nome-branch` in locale, vede che esiste `origin/nome-branch`, e si comporta come se avessi scritto `-c`). Non è il comportamento normale di `git switch nome-branch`: se il branch esistesse già in locale, quel comando si limiterebbe a spostarti lì, senza creare nulla. `-c` invece è sempre esplicito: forza la creazione, e fallisce con un errore se il branch esiste già.

Forma esplicita, se preferisci essere inequivocabile (fa esattamente la stessa cosa, ma dichiarando l'intento invece di lasciarlo dedurre a Git):

```bash
git fetch origin
git switch -c nome-branch origin/nome-branch
```

Forma esplicita, se preferisci essere inequivocabile:

```bash
git checkout -b nome-branch origin/nome-branch
```

Si legge: *"crea un branch locale chiamato `nome-branch`, partendo dal contenuto di `origin/nome-branch`"*.

### Rinominare un branch durante il trasferimento

```bash
git push origin nome-locale:nome-remoto
```

Già visto in sezione 2 — utile per pubblicare un branch locale con un nome diverso.

### Cancellare un branch, sia locale sia remoto

```bash
git branch -d nome-branch              # cancella il branch locale (rifiuta se ha commit non mergiati)
git branch -D nome-branch              # come sopra, ma forza (⚠️ perde i commit non mergiati)
git push origin --delete nome-branch   # cancella il branch remoto
```

Sono **due comandi separati e indipendenti**: cancellare il branch locale non tocca quello remoto, e viceversa.

---

## 7. Storie non collegate: `--allow-unrelated-histories`

Questo è il caso dei tuoi esempi:

```bash
git merge origin/main --allow-unrelated-histories
git pull origin main --allow-unrelated-histories
```

**Quando serve:** normalmente Git, per fare un merge, cerca un "antenato comune" tra le due cronologie (l'ultimo commit che entrambe condividono). Se non lo trova — tipicamente perché **hai inizializzato due repository separatamente** invece di clonarne uno (es. `git init` in locale + repository creato su GitHub con un README che genera già un commit) — Git si rifiuta di unirli, perché dal suo punto di vista potrebbero essere due progetti completamente estranei, e fonderli "alla cieca" rischia di essere un errore.

`--allow-unrelated-histories` dice esplicitamente: *"so che sono due storie diverse, fondile comunque"*. Git farà un merge commit con due genitori, esattamente come un merge normale — solo che salta il controllo di parentela.

**Nota importante:** questo è collegato a quanto già visto in `guida-git-github.md`, sezione 2 — creare il repository su GitHub **senza** spuntare "Add a README" evita esattamente questo problema alla radice, perché in quel caso il repository remoto parte vuoto e la prima `push` non troverà mai storie divergenti da conciliare.

`git fetch origin` da solo (come nel tuo terzo blocco) **non richiede mai** questo flag: `fetch` non fa nessun merge, si limita a scaricare — il problema si presenta solo al momento di `merge` o `pull`.

---

## 8. Casi critici e di emergenza

Situazioni meno frequenti ma da conoscere, perché quando servono di solito è già "tardi" per improvvisare.

| Situazione | Comando | Attenzione |
|---|---|---|
| Ho pushato per sbaglio, voglio "ritirare" l'ultimo push senza cambiare la cronologia | `git revert <hash>` poi `git push` | Crea un nuovo commit che annulla l'altro — sicuro anche su branch condivisi, non riscrive nulla |
| Devo riscrivere la cronologia remota (es. rimosso un commit sbagliato con `rebase`) | `git push --force-with-lease` | Da preferire sempre a `--force` puro: si rifiuta se qualcun altro ha pushato nel frattempo, evitando di cancellare lavoro altrui a tua insaputa |
| Il pull fallisce perché ho modifiche locali non salvate | `git stash` → `git pull` → `git stash pop` | Mette da parte temporaneamente le modifiche locali, permette il pull pulito, poi le riapplica |
| Voglio vedere cosa scaricherebbe un pull, senza applicarlo | `git fetch origin` poi `git log HEAD..origin/main --oneline` | Mostra solo i commit che sono su `origin/main` ma non ancora nel tuo `HEAD` |
| Voglio annullare un pull appena fatto (merge non ancora commesso) | `git merge --abort` | Funziona solo se il merge è ancora "in corso" (es. bloccato da conflitto) — già visto nella guida base |
| Voglio annullare un pull già completato (merge commit già creato) | `git reset --hard HEAD~1` | ⚠️ **Distruttivo**: cancella anche eventuali modifiche locali non salvate altrove. Da usare solo se sei certo di cosa stai buttando via |
| Serve scaricare **solo** i tag, non i commit | `git fetch --tags` | Utile per repository con release taggate ma branch enormi |
| Il repository remoto ha branch che il locale non conosce ancora | `git fetch --all` poi `git branch -r` | `-r` elenca i branch remoti conosciuti, senza scaricarne il contenuto file per file |
| Voglio scaricare **solo l'ultimo commit** di un branch enorme (clone superficiale) | `git fetch --depth=1 origin main` | Utile per repository molto grandi quando non serve tutta la cronologia |
| Un push viene rifiutato con "rejected — non-fast-forward" | `git pull` (o `fetch`+`merge`) prima di ripushare | Significa che qualcuno ha pushato sul remoto dopo il tuo ultimo `fetch`: va prima integrato il lavoro altrui |

---

## 9. Tabella riassuntiva completa

| Comando | Direzione | Sintassi generale | Lettura |
|---|---|---|---|
| `git fetch <remote>` | remoto → locale (solo scarica) | `git fetch origin` | Aggiorna `origin/*` senza toccare i file locali |
| `git fetch <remote> <branch>` | remoto → locale | `git fetch origin main` | Scarica solo quel branch |
| `git pull <remote> <src>` | remoto → locale (scarica + unisce) | `git pull origin main` | Scarica `main` da origin e lo fonde nel branch corrente |
| `git pull <remote> <src>:<dst>` | remoto → locale | `git pull origin main:master` | Scarica `main` da origin, scrive/fonde nel locale `master` |
| `git pull --rebase <remote> <src>` | remoto → locale | `git pull --rebase origin main` | Come pull, ma riapplica i commit locali sopra invece di un merge commit |
| `git push <remote> <src>` | locale → remoto | `git push origin master` | Manda il locale `master` al remoto `master` |
| `git push <remote> <src>:<dst>` | locale → remoto | `git push origin master:main` | Manda il locale `master` al remoto `main` (rinomina) |
| `git push -u <remote> <branch>` | locale → remoto | `git push -u origin master` | Push + imposta tracking permanente |
| `git push <remote> --delete <branch>` | cancella sul remoto | `git push origin --delete contatti` | Elimina un branch remoto |
| `git checkout <ref> -- <file>` | copia mirata (qualsiasi verso) | `git checkout origin/main -- file.txt` | Prende un file da un branch/riferimento specifico, senza merge |
| `git merge <ref> --allow-unrelated-histories` | unione forzata | `git merge origin/main --allow-unrelated-histories` | Fonde due storie senza antenato comune |
| `git clone <url>` | remoto → locale (copia iniziale) | `git clone git@github.com:utente/repo.git` | Crea da zero una copia locale completa, con `origin` già configurato |

**Come leggere `<src>:<dst>` senza ambiguità, in una riga:** *con `push`, `src` è sempre "il mio" e `dst` è sempre "il loro"; con `pull`, è l'esatto contrario.*

---

## 10. Errori comuni e come leggerli

| Messaggio | Significato | Cosa fare |
|---|---|---|
| `fatal: refusing to merge unrelated histories` | Le due cronologie non hanno un antenato comune | Aggiungere `--allow-unrelated-histories`, solo se sei certo che sia voluto (vedi sezione 7) |
| `! [rejected] master -> master (non-fast-forward)` | Il remoto ha commit che tu non hai ancora | Fare `git pull` (o `fetch` + `merge`) prima di ripushare |
| `error: failed to push some refs` | Variante del messaggio sopra | Stessa soluzione: sincronizzarsi prima di pushare |
| `Your branch is ahead of 'origin/main' by N commits` | Hai commit locali non ancora pushati | Normale: basta `git push` quando vuoi |
| `Your branch is behind 'origin/main' by N commits` | Il remoto ha commit che tu non hai scaricato | `git pull` (fast-forward automatico se non hai divergenze) |
| `Your branch and 'origin/main' have diverged` | Entrambi avete commit che l'altro non ha | Serve un vero merge (o rebase): `git pull` aprirà un merge commit o segnalerà conflitti |


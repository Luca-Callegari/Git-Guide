# Guida Git — Percorso di apprendimento da zero

Riepilogo completo degli esercizi svolti, con soluzioni, spiegazioni e tabella comandi.

---

## Indice

1. [Setup iniziale](#1-setup-iniziale)
2. [Esercizi svolti](#2-esercizi-svolti)
3. [Tabella riassuntiva dei comandi](#3-tabella-riassuntiva-dei-comandi)
4. [Esercizio finale: Missione Sito Web](#4-esercizio-finale-missione-sito-web)

---

## 1. Setup iniziale

Verifica installazione:

```bash
git --version
```

Configurazione identità (necessaria prima di ogni commit):

```bash
git config --global user.name "Il Tuo Nome"
git config --global user.email "tuaemail@esempio.com"
git config --global --list   # verifica
```

> 💡 Consiglio: i repository moderni usano `main` invece di `master` come nome del branch principale. Per impostarlo come default nei prossimi repository:
> ```bash
> git config --global init.defaultBranch main
> ```

---

## 2. Esercizi svolti

### Gioco #1 — Il primo repository

**Obiettivo:** creare una cartella e trasformarla in un repository Git.

```bash
mkdir ~/git-palestra
cd ~/git-palestra
git init
git status
```

**Spiegazione:**
- `git init` crea una sottocartella nascosta `.git` che contiene tutta la cronologia, i branch, le configurazioni — è il "cervello" del repository.
- `git status` è il comando bussola: dice sempre su che branch sei, cosa è tracciato, cosa no, cosa è pronto per il commit.

---

### Gioco #2 — Il primo file tracciato

```bash
echo "Il mio primo file" > diario.txt
git status
```

**Risultato atteso:** Git segnala `diario.txt` come **file non tracciato**. Esiste sul disco ma Git non lo sta ancora "seguendo": nessuna modifica futura verrà registrata finché non lo aggiungi esplicitamente.

**Concetto chiave — i 3 stadi di un file in Git:**

```
1. Working Directory  →  2. Staging Area  →  3. Repository (commit)
   (i file reali)          (l'anticamera)       (cronologia salvata)
```

- **Working directory**: la cartella reale dove modifichi i file.
- **Staging area**: zona intermedia dove "prepari gli scatoloni" prima del salvataggio.
- **Repository**: quando fai `commit`, tutto ciò che è in staging viene fissato per sempre nella storia.

---

### Gioco #3 — Il primo commit

```bash
git add diario.txt      # sposta il file in staging
git status               # ora appare "nuovo file: diario.txt"
git commit -m "Primo commit: aggiunto diario.txt"
git status               # "l'albero di lavoro è pulito"
git log                  # mostra la cronologia
```

**Spiegazione:**
- `git add` sposta il file dalla working directory allo staging.
- `git commit -m "..."` scatta la fotografia definitiva, con un messaggio descrittivo obbligatorio (buona pratica).
- Il primo commit di un repository si chiama **"commit radice"**.
- Ogni commit ha un **hash univoco** (es. `10021b0740588d37...`) che lo identifica per sempre.
- `HEAD -> master` in `git log` indica dove ti trovi ora nella storia.

**Comando bonus scoperto:** `git rm --cached <file>` toglie un file dallo staging *senza cancellarlo dal disco* — utile per "ripensarci" prima del commit.

---

### Gioco #4 — Modifica e confronto (`git diff`)

```bash
echo "Seconda riga del diario" >> diario.txt
git status     # ora il file risulta "modificato" (non più "non tracciato")
git diff       # mostra le differenze riga per riga
```

**Come leggere `git diff`:**

```
--- a/diario.txt      ← versione "prima" (ultimo commit)
+++ b/diario.txt      ← versione "dopo" (working directory)
 Il mio primo file    ← riga invariata (nessun simbolo)
+Seconda riga del diario   ← riga AGGIUNTA (simbolo +)
```

- `+` = riga aggiunta
- `-` = riga rimossa
- nessun simbolo = riga di contesto, invariata

---

### Gioco #5 — Ciclo completo + `git diff --staged`

**Concetto chiave — differenza tra i due `diff`:**

| Comando | Cosa confronta |
|---|---|
| `git diff` | working directory ↔ staging area |
| `git diff --staged` | staging area ↔ ultimo commit |

Se hai appena fatto `git add`, `git diff` risulta **vuoto** (perché working directory e staging sono identici in quel momento) — bisogna usare `git diff --staged` per vedere cosa cambierà nel prossimo commit.

**Comandi scoperti per annullare modifiche:**

| Comando | Effetto |
|---|---|
| `git restore <file>` | annulla le modifiche nella working directory, riportando il file com'era nell'ultimo commit |
| `git restore --staged <file>` | toglie il file dallo staging (senza toccare il contenuto reale) |

Chiusura del ciclo:

```bash
git add diario.txt
git diff --staged             # mostra la modifica in arrivo
git commit -m "Aggiunta seconda riga al diario"
git log --oneline             # versione compatta della cronologia
```

---

### Gioco #6 — Crea e naviga tra branch

```bash
git branch                 # lista branch esistenti (asterisco = branch corrente)
git branch esperimento     # crea un nuovo branch (NON ci sposta dentro)
git branch                 # ora ne vedi due, ma l'asterisco è ancora sul vecchio
git switch esperimento     # ci si sposta dentro
git branch                 # asterisco ora su "esperimento"
```

**Concetto chiave:** un branch è una "fotocopia" della storia da un certo punto in poi. Creare un branch non sposta l'asterisco (cioè HEAD); serve `switch` per spostarsi davvero.

---

### Gioco #7 — Far divergere la storia

```bash
# Sul branch "esperimento"
echo "Riga scritta nel branch esperimento" >> diario.txt
git add diario.txt
git commit -m "Modifica fatta nel branch esperimento"

# Torniamo su master
git switch master
cat diario.txt     # la riga aggiunta su "esperimento" QUI NON C'È
```

**Spiegazione:** ogni branch ha una timeline indipendente. Le modifiche fatte in un branch non toccano gli altri branch finché non li unisci con un merge.

Visualizzazione grafica:

```bash
git log --oneline --all --graph
```

```
* 079cea7 (esperimento) Modifica fatta nel branch esperimento
* cee9b27 (HEAD -> master) Aggiunta seconda riga al diario
* 10021b0 Primo commit: aggiunto diario.txt
```

---

### Gioco #8 — Il primo merge (fast-forward)

```bash
git switch master          # ci si mette sul branch che RICEVE le modifiche
git merge esperimento       # <branch> = quello che si "dà in pasto"
```

**Output tipico:**
```
Aggiornamento di cee9b27..079cea7
Fast-forward
```

**Spiegazione — cos'è un Fast-forward:** succede quando il branch di destinazione (`master`) non ha fatto nuovi commit nel frattempo. Git si limita a spostare in avanti il puntatore, senza creare un vero "commit di merge" e senza nessun rischio di conflitto.

Pulizia branch non più necessario:

```bash
git branch -d esperimento
```

---

### Gioco #9 — Creare (e risolvere) un conflitto

**Quando nasce un conflitto:** quando **la stessa riga** dello stesso file viene modificata in modo diverso in due branch. Git non ha criteri per scegliere quale versione tenere, quindi si ferma e chiede a te di decidere. Non è "vince l'ultimo che salva": Git blocca tutto finché non risolvi tu manualmente.

**Setup del conflitto:**

```bash
git switch -c nuovo-esperimento     # -c crea E sposta nel branch in un solo comando

# Modifica riga 1 in questo branch
sed -i '1s/.*/RIGA MODIFICATA nel branch nuovo-esperimento/' diario.txt
git add diario.txt
git commit -m "Modificata prima riga in nuovo-esperimento"

git switch master

# Modifica la STESSA riga 1, ma diversamente
sed -i '1s/.*/RIGA MODIFICATA nel branch master/' diario.txt
git add diario.txt
git commit -m "Modificata prima riga in master"
```

**Il merge che genera conflitto:**

```bash
git merge nuovo-esperimento
```

```
Merge automatico di diario.txt in corso
CONFLITTO (contenuto): conflitto di merge in diario.txt
Merge automatico fallito; risolvi i conflitti ed esegui il commit del risultato.
```

**Come appare il file con i marcatori di conflitto:**

```
<<<<<<< HEAD
RIGA MODIFICATA nel branch master
=======
RIGA MODIFICATA nel branch nuovo-esperimento
>>>>>>> nuovo-esperimento
Seconda riga del diario
Riga scritta nel branch esperimento
```

- `<<<<<<< HEAD` → inizia la versione del branch corrente
- `=======` → separatore
- `>>>>>>> nome-branch` → fine della versione dell'altro branch

**Risoluzione manuale:** si apre il file con un editor (es. `nano diario.txt`), si elimina tutto il blocco con i marcatori e si decide il contenuto finale, ad esempio:

```
RIGA MODIFICATA E POI RISOLTA MANUALMENTE
```

**Completamento del merge:**

```bash
git add diario.txt      # segna il conflitto come risolto
git commit               # apre un messaggio pre-scritto, oppure usa -m "..."
git log --oneline --graph --all
```

**Risultato:**

```
*   ca3fbca (HEAD -> master) Merge branch 'nuovo-esperimento'
|\  
| * 975a5af (nuovo-esperimento) Modificata prima riga in nuovo-esperimento
* | 541fc32 Modificata prima riga in master
|/  
* 079cea7 Modifica fatta nel branch esperimento
```

**Concetto chiave — merge commit:** a differenza dei commit normali (un solo genitore), un merge commit come `ca3fbca` ha **due genitori** — la prova storica che due linee temporali si sono fuse.

---

## 3. Tabella riassuntiva dei comandi

| Comando | Cosa fa | Varianti utili |
|---|---|---|
| `git init` | Trasforma la cartella corrente in un repository Git | — |
| `git config` | Imposta configurazioni (identità, branch di default, ecc.) | `--global` = vale per tutti i repository futuri |
| `git status` | Mostra lo stato attuale: branch, file tracciati/non tracciati, staging | — |
| `git add <file>` | Sposta un file nella staging area | `git add .` aggiunge tutti i file modificati/nuovi nella cartella |
| `git rm --cached <file>` | Toglie un file dalla staging area **senza cancellarlo dal disco** | — |
| `git commit -m "msg"` | Fissa nella storia tutto ciò che è in staging | Senza `-m` apre un editor per scrivere il messaggio |
| `git log` | Mostra la cronologia dei commit (formato esteso) | `--oneline` = versione compatta, un commit per riga; `--graph` = disegna il grafo dei branch; `--all` = mostra tutti i branch, non solo quello corrente |
| `git diff` | Mostra le differenze tra working directory e staging area | `--staged` = mostra le differenze tra staging area e ultimo commit |
| `git restore <file>` | Annulla le modifiche nella working directory, tornando all'ultimo commit | `--staged <file>` = toglie il file dallo staging senza toccarne il contenuto |
| `git branch` | Elenca i branch esistenti (l'asterisco `*` indica quello corrente) | `git branch <nome>` = crea un nuovo branch senza spostarcisi; `-d <nome>` = elimina un branch |
| `git switch <branch>` | Sposta HEAD (e i file reali) su un altro branch | `-c <nome>` = crea il branch E ci si sposta subito, in un solo comando (equivalente a `branch` + `switch`) |
| `git checkout <branch>` | Comando più vecchio, alternativo a `switch` per cambiare branch | Ha anche altri usi storici (ripristino file, ecc.) |
| `git merge <branch>` | Unisce il branch indicato dentro quello su cui ti trovi attualmente | Se non ci sono nuovi commit sul branch di destinazione → **fast-forward** (nessun merge commit); se entrambi i branch hanno commit propri → **merge commit** con due genitori; se stessa riga modificata diversamente → **conflitto** da risolvere a mano |
| `git merge --abort` | Annulla un merge in corso (utile se un conflitto ti confonde e vuoi ricominciare) | — |
| `git checkout <branch> -- <name_file> ` | Prende <name_file> esattamente come si trova in <branch> e lo mette nella working directory del branch corrente
---

## 4. Esercizio finale: Missione Sito Web

Scenario completo per mettere in pratica tutto il percorso, dal repository vuoto fino al merge di due branch con file diversi.

### Missione 1 — Repository pulito

```bash
cd ~/Documenti
mkdir sito-web
cd sito-web
git init
```

### Missione 2 — Primo commit

```bash
echo "<h1>Home page</h1>" >> index.html
git add index.html
git commit -m "Creata riga -Home page-"
```

### Missione 3 — Nuova funzionalità in un branch

```bash
git branch contatti
git switch contatti
echo "<h1>Pagina contatti</h1>" >> contatti.html
git add contatti.html
git commit -m "Creazione pagina contatti"
```

### Missione 4 — Modifica in parallelo su master

```bash
git switch master
echo "<p>Benvenuto nel sito</p>" >> index.html
git add index.html
git commit -m "Cambiamento del main"
```

A questo punto la cronologia è già divergente:

```bash
git log --oneline --graph --all
```
```
* 683565c (HEAD -> master) Cambiamento del main
| * e7348b0 (contatti) Creazione pagina contatti
|/  
* 10e328a Creata riga -Home page-
```

### Missione 5 — Il merge

**Domanda chiave:** i due branch hanno modificato **file diversi** (`index.html` su master, `contatti.html` su contatti) — niente sovrapposizione sulla stessa riga dello stesso file. Previsione corretta: **nessun conflitto**, merge automatico.

```bash
git merge contatti
```

```
Merge made by the 'ort' strategy.
 contatti.html | 1 +
 1 file changed, 1 insertion(+)
 create mode 100644 contatti.html
```

Nota il `create mode`: prima del merge, `contatti.html` non esisteva su `master` — esisteva solo sul branch `contatti`. Il merge lo ha portato dentro.

### Missione 6 — Verifica finale

```bash
ls
# contatti.html  index.html

cat index.html
# <h1>Home page<h1>
# <p>Benvenuto nel sito<p>

cat contatti.html
# <h1>Pagina contatti<h1>

git log --oneline --graph --all
```

```
*   a3003b8 (HEAD -> master) Merge branch 'contatti'
|\  
| * e7348b0 (contatti) Creazione pagina contatti
* | 683565c Cambiamento del main
|/  
* 10e328a Creata riga -Home page-
```

**Punto chiave dell'esercizio — perché non c'era conflitto:**
A differenza del Gioco #9 (dove la stessa riga dello stesso file era stata modificata in due modi diversi), qui i due branch hanno toccato **file completamente separati**. Git è in grado di combinare automaticamente modifiche che non si sovrappongono, anche quando i branch sono realmente divergenti (cioè non è un semplice fast-forward, ma un vero merge commit con due genitori).

**Verifica extra — file "come li vede" ogni branch:**

```bash
git switch contatti
cat index.html
# <h1>Home page<h1>          ← SENZA la riga "Benvenuto", perché quel commit
                              #   esiste solo sul ramo di master, non su contatti
```

Questo dimostra che `git switch` cambia realmente i file sul disco in base a quale branch stai visitando, e conferma la lettura corretta del grafo: il commit "Cambiamento del main" si trova solo sul ramo `master`, quindi non è visibile stando su `contatti` finché non avviene il merge.

---


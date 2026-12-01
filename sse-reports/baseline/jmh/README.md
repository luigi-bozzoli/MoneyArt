# Analisi delle Prestazioni a Livello Micro (JMH) – Baseline MoneyArt

## 1. Obiettivo e Contesto
**JMH (Java Microbenchmark Harness, v1.37)** è stato utilizzato per eseguire microbenchmark su componenti selezionate del backend di **MoneyArt**, con l’obiettivo di misurare le prestazioni computazionali, la scalabilità e l'impatto della contesa concorrente su singoli metodi e percorsi critici della business logic in modo isolato e riproducibile.

L'analisi si concentra esclusivamente sulle operazioni eseguite in CPU e memoria centrale all'interno del package `it.unisa.c02.moneyart.bench`, complementando i test di carico end-to-end effettuati con Apache JMeter ed escludendo le latenze di rete e di I/O verso il database relazionale MySQL.

---

## 2. Metodologia e Architettura dei Test

### 2.1 Isolamento e Simulazione in Memoria
Per evitare che le chiamate JDBC falsassero le misurazioni a livello di nanosecondi, la persistenza è stata isolata tramite tre accorgimenti:
1. **Inizializzazione `@Setup(Level.Trial)` e `@Setup(Level.Iteration)`:** prima dell'avvio delle misurazioni vengono istanziati in memoria i bean del modello (`Utente`, `Opera`, `Asta`, `Partecipazione`, `Notifica`) con dati deterministici scalati in base ai parametri `@Param`, ripristinando lo stato iniziale ad ogni iterazione.
2. **Stub anonimi dei DAO:** i DAO reali (`UtenteDaoImpl`, `AstaDaoImpl`, `OperaDaoImpl`, `PartecipazioneDaoImpl`, `NotificaDaoImpl`) vengono estesi tramite classi anonime passando `null` come `DataSource` e sovrascrivendo i metodi invocati dai service affinché restituiscano direttamente le strutture dati pre-allocate in RAM (con copia difensiva `new ArrayList<>(...)` per evitare di misurare ordinamenti o inserimenti su liste alterate nelle iterazioni precedenti).
3. **Prevenzione della *Dead Code Elimination*:** tutti i valori restituiti dai metodi sotto test vengono passati a `Blackhole.consume(...)` per impedire al compilatore JIT di rimuovere codice ritenuto inutilizzato.

### 2.2 Componenti Misurati
La suite è suddivisa in **4 classi di benchmark**, ciascuna dedicata a un dominio applicativo specifico:

* **`AstaServiceBenchmark`** (`AstaServiceImpl`):
  * `baseline_getAuctionsSortedByArtistFollowers`: aggregazione dei metadati delle aste attive (`Opera`, `Artista`, follower, `Partecipazioni`) e ordinamento per numero di follower dell'artista.
  * `baseline_getAuctionsSortedByPrice`: aggregazione dei metadati delle aste attive e ordinamento in base all'offerta più alta.
  * *Parametri:* `auctionCount` (10, 100, 500), `sortOrder` (ASC, DESC).
* **`PartecipazioneAstaBenchmark`** (`AstaServiceImpl`):
  * `baseline_partecipateAuction_singleThread`: esecuzione sequenziale (`@Threads(1)`) dell'intero flusso di puntata su un'asta (verifica stato asta, controllo saldo utente, confronto offerta precedente, creazione `Partecipazione` e invio notifica).
  * `baseline_partecipateAuction_contended8Threads`: esecuzione concorrente (`@Threads(8)`) sulla medesima asta per quantificare il degrado dovuto alla contesa sul lock gestito da `AstaLockingSingleton`.
  * *Parametri:* `existingBidsCount` (1, 50, 200 offerte preesistenti).
* **`UtenteServiceBenchmark`** (`UtenteServiceImpl`):
  * `baseline_checkUser`: calcolo del digest crittografico **SHA-256** della password e confronto byte-a-byte per la verifica delle credenziali di autenticazione.
  * *Parametri:* `passwordLength` (8, 32, 128 caratteri).
* **`AstaLockingBenchmark`** (`AstaLockingSingleton`):
  * `baseline_lockAndUnlock`: acquisizione e rilascio del `ReentrantLock` associato a ciascuna asta in assenza di contesa (`@Threads(1)`).
  * *Parametri:* `distinctAuctions` (10, 100, 1000 aste distinte).

### 2.3 Configurazione Sperimentale e Automazione
* **Ambiente di esecuzione:** Windows, JDK 21 (`21.0.12.1`, Java HotSpot 64-Bit Server VM).
* **Parametri JMH:**
  * Modalità: `AverageTime` (`ns/op`, tempo medio per singola operazione).
  * Warmup: `5` iterazioni da `300 ms` ciascuna (stabilizzazione del compilatore JIT).
  * Measurement: `10` iterazioni da `400 ms` ciascuna.
  * Fork: `2` processi JVM indipendenti per configurazione (`Cnt = 20` campioni totali per riga).
* **Automazione e Artefatti:** i risultati sono organizzati in `sse-reports/baseline/jmh/<NomeClasse>/`:
  * `results.json`: metriche strutturate, medie, percentili e dati grezzi compatibili con JMH Visualizer.
  * `jmh.log`: log completo delle iterazioni di warmup/measurement e tabella riepilogativa.
  * `metadata.txt`: timestamp, versione JVM e specifiche hardware della CPU.

---

## 3. Risultati della Baseline

La tabella seguente riporta i tempi medi di esecuzione (`Score`), la mediana (`50%`) e l'intervallo di confidenza al 99.9% (`Error`) rilevati su `Cnt = 20` misurazioni per ciascuna combinazione parametrica:

| Classe Benchmark | Metodo | Parametri / Thread | Score (ns/op) | Mediana (ns/op) | Errore ±99.9% (ns/op) |
| :--- | :--- | :--- | :---: | :---: | :---: |
| `AstaServiceBenchmark` | `baseline_getAuctionsSortedByArtistFollowers` | `auctionCount=10, sortOrder=ASC` | **245,458** | 238,389 | ± 17,324 |
| `AstaServiceBenchmark` | `baseline_getAuctionsSortedByArtistFollowers` | `auctionCount=10, sortOrder=DESC` | **278,325** | 278,242 | ± 6,245 |
| `AstaServiceBenchmark` | `baseline_getAuctionsSortedByArtistFollowers` | `auctionCount=100, sortOrder=ASC` | **2.451,008** | 2.054,731 | ± 1.375,774 |
| `AstaServiceBenchmark` | `baseline_getAuctionsSortedByArtistFollowers` | `auctionCount=100, sortOrder=DESC` | **2.600,951** | 2.417,649 | ± 702,408 |
| `AstaServiceBenchmark` | `baseline_getAuctionsSortedByArtistFollowers` | `auctionCount=500, sortOrder=ASC` | **10.769,307** | 10.682,619 | ± 1.652,055 |
| `AstaServiceBenchmark` | `baseline_getAuctionsSortedByArtistFollowers` | `auctionCount=500, sortOrder=DESC` | **13.349,904** | 11.937,519 | ± 3.673,420 |
| `AstaServiceBenchmark` | `baseline_getAuctionsSortedByPrice` | `auctionCount=10, sortOrder=ASC` | **314,196** | 281,865 | ± 75,737 |
| `AstaServiceBenchmark` | `baseline_getAuctionsSortedByPrice` | `auctionCount=10, sortOrder=DESC` | **324,608** | 321,154 | ± 21,224 |
| `AstaServiceBenchmark` | `baseline_getAuctionsSortedByPrice` | `auctionCount=100, sortOrder=ASC` | **2.334,752** | 2.293,374 | ± 139,553 |
| `AstaServiceBenchmark` | `baseline_getAuctionsSortedByPrice` | `auctionCount=100, sortOrder=DESC` | **3.105,409** | 2.832,593 | ± 503,199 |
| `AstaServiceBenchmark` | `baseline_getAuctionsSortedByPrice` | `auctionCount=500, sortOrder=ASC` | **12.908,525** | 11.370,303 | ± 4.577,439 |
| `AstaServiceBenchmark` | `baseline_getAuctionsSortedByPrice` | `auctionCount=500, sortOrder=DESC` | **15.464,931** | 12.677,499 | ± 9.085,166 |
| `PartecipazioneAstaBenchmark` | `baseline_partecipateAuction_singleThread` | `existingBidsCount=1` (1 thread) | **94,931** | 95,000 | ± 12,350 |
| `PartecipazioneAstaBenchmark` | `baseline_partecipateAuction_singleThread` | `existingBidsCount=50` (1 thread) | **104,100** | 92,706 | ± 27,450 |
| `PartecipazioneAstaBenchmark` | `baseline_partecipateAuction_singleThread` | `existingBidsCount=200` (1 thread) | **87,453** | 85,684 | ± 7,956 |
| `PartecipazioneAstaBenchmark` | `baseline_partecipateAuction_contended8Threads` | `existingBidsCount=1` (8 thread) | **1.427,421** | 1.445,640 | ± 116,277 |
| `PartecipazioneAstaBenchmark` | `baseline_partecipateAuction_contended8Threads` | `existingBidsCount=50` (8 thread) | **1.493,460** | 1.499,232 | ± 156,716 |
| `PartecipazioneAstaBenchmark` | `baseline_partecipateAuction_contended8Threads` | `existingBidsCount=200` (8 thread) | **1.299,091** | 1.302,100 | ± 82,973 |
| `UtenteServiceBenchmark` | `baseline_checkUser` | `passwordLength=8` | **416,425** | 378,445 | ± 111,889 |
| `UtenteServiceBenchmark` | `baseline_checkUser` | `passwordLength=32` | **370,880** | 371,051 | ± 14,160 |
| `UtenteServiceBenchmark` | `baseline_checkUser` | `passwordLength=128` | **554,031** | 540,681 | ± 120,975 |
| `AstaLockingBenchmark` | `baseline_lockAndUnlock` | `distinctAuctions=10` | **79,817** | 71,648 | ± 23,014 |
| `AstaLockingBenchmark` | `baseline_lockAndUnlock` | `distinctAuctions=100` | **85,543** | 85,316 | ± 3,023 |
| `AstaLockingBenchmark` | `baseline_lockAndUnlock` | `distinctAuctions=1000` | **82,254** | 81,436 | ± 2,636 |

---

## 4. Osservazioni Principali e Collegamento con JMeter

* **Scalabilità lineare $O(N)$ in `AstaServiceImpl`:** passando da 10 a 100 aste ($\times 10$) il tempo cresce di circa $\times 10$ (~`250 ns` $\rightarrow$ ~`2.450 ns`), e da 100 a 500 ($\times 5$) cresce di circa $\times 4,5\text{--}5$ (~`11–15 µs`). Il costo dominante risiede nel ciclo di aggregazione dei metadati collegati a ciascuna asta (`getAuctionsByState`), rendendo questo componente il candidato principale per eventuali ottimizzazioni di refactoring.
* **
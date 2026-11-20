## Due tipi di dati

 - **Dati di gioco** (quali oggetti, mostri, dungeon esistono; mappa del villaggio): sono i file nelle *resources* del progetto; di sola lettura
 - **Dati della partita** (eroe, zaino, dungeon completati): sono i file di salvataggio, ciò che effettivamente viene salvato; di lettura e scrittura

Tenerli separati permette di modificare il bilanciamento del gioco senza toccare il codice e senza invalidare i salvataggi.

## Dati di gioco (`src/main/resources`)
| File | Contenuto |
|---|---|
| `items.json` | armi, armature, pozioni |
| `monsters.json` | mostri e boss |
| `dungeons.json` | dungeon: numero di stanze, mostri possibili, boss, ricompense, danno delle trappole |
| `village.txt` | mappa del villaggio (una riga di testo = una riga di caselle) |
| `style.css` | aspetto grafico dell'interfaccia |


Legenda del file `village.txt`: `T` albero, `H` edificio, `.` prato, `@` punto di partenza, `I` locanda, `S` negozio,
`W` cristallo di salvataggio, `1`-`9` cancello del dungeon corrispondente (nell'ordine di `dungeons.json`).

### Come vengono letti
1. `JsonContentProvider` (implementa `ContentProvider`) legge i file con Gson e li trasforma in *record*
   (`ItemDefinition`, `MonsterTemplate`, `DungeonDefinition`).
2. `GameContent` costruisce il catalogo: una mappa id -> oggetto, una mappa id -> modello di mostro, la lista dei dungeon.
3. Quando serve, il catalogo crea gli oggetti di gioco (`createMonster(id)`, `item(id)`) e fornisce le righe del villaggio (`getVillageRows()`), che `MapParser`, nel package `generation`, trasforma nella mappa.

Il resto del gioco non sa che i dati arrivano da file JSON: usa solo `GameContent`.

## Strutture dati in memoria
- **Zaino** (`Inventory`): `LinkedHashMap<Item, Integer>`. Funziona perché `Item` ridefinisce `equals` e `hashCode` sull'id.
- **Mappa** (`GameMap`): matrice di `TileType`, matrice di booleani per le caselle esplorate e una `HashMap<Position, MapObject>`;
  `Position` è un `record` e quindi usabile come chiave.
- **Dungeon completati**: un `LinkedHashSet<String>` di id.

## Persistenza della partita
### Cosa si salva
Solo lo stato dell'eroe e l'avanzamento, in un `SaveData` (record):

| Campo | Significato |
|---|---|
| `playerName`, `playerClass` | nome e classe (es. `MAGE`) |
| `level`, `xp`, `hp`, `mana`, `gold` | progressi dell'eroe |
| `inventory` | mappa id oggetto -> quantità |
| `weaponId`, `armorId` | equipaggiamento (id) |
| `completedDungeons` | id dei dungeon completati |

Non si salvano le statistiche (derivano da classe e livello), né i dati degli oggetti (si salva solo l'id e si ricostruiscono
dal catalogo), né la mappa del dungeon (ogni ingresso genera un dungeon nuovo; si salva solo al villaggio).


### Come funziona
```
Game --usa--> SaveRepository (interfaccia) <--implementata da-- JsonSaveRepository
Game --usa--> SaveMapper (Player <-> SaveData)
```
1. `SaveMapper` converte l'eroe in un `SaveData` (e viceversa).
2. `SaveRepository` scrive/legge un `SaveData` in uno **slot**, senza sapere come è fatto l'eroe.
3. L'implementazione (`JsonSaveRepository`) sceglie il formato.

### Un salvataggio per ogni classe di eroe
Lo slot è il nome della classe dell'eroe: ogni classe ha il proprio file (`save_warrior.json`, `save_mage.json`,
`save_rogue.json`). Salvare con un eroe non cancella i progressi degli altri. Nel menu iniziale, "Continua" è attivo solo se
per la classe selezionata esiste un salvataggio. Esiste quindi **una sola partita salvata per classe**.

### Quando si salva
Solo camminando contro il **cristallo di salvataggio** nel villaggio. Non c'è salvataggio automatico: i progressi fatti dopo
l'ultimo passaggio dal cristallo si perdono se si chiude il gioco.

### Dove si salva
Nella cartella `saves/`(creata da DungeonApp). La cartella viene creata automaticamente al primo salvataggio.

### Formati
- **JSON** (Gson): formato usato dal gioco.

### Gestione degli errori
Errori di lettura o scrittura vengono segnalati con `PersistenceException`. Un salvataggio illeggibile o incompatibile non
manda in errore il gioco: `Game.loadGame` restituisce `false` e l'interfaccia lo comunica.

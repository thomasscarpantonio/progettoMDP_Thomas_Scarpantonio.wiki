
## Idea di fondo
Il progetto è diviso in strati con **un solo verso di dipendenza**: l'interfaccia conosce il motore di gioco, il motore
conosce il modello, ma il modello non sa nulla dell'interfaccia.
```
   gui, gui.graphics                       (JavaFX: finestre, tasti, disegno)
          |
        engine                             (Game: coordina, applica le regole di flusso, avvisa gli osservatori)
          |
   generation, persistence, content        (generazione dei dungeon, salvataggi, dati di gioco)
          |
        model                              (regole: entity, item, combat, world)
```

Conseguenza: la logica di gioco non contiene nessuna riga di grafica. Per portare il gioco su un altro dispositivo
(mobile, web) basta scrivere una nuova interfaccia che chiama `Game` e ascolta `GameListener`.

I package sono relativi alla radice `it.unicam.cs.mpgc.rpg129518`.

## Responsabilità individuate
| Responsabilità | Package / classe che se ne occupa|
|---|--------------------------------------------------------|
| Rappresentare creature, statistiche e punti ferita | `model.entity` (`Entity`, `Player`, `Monster`, `Boss`)|
| Rappresentare oggetti, equipaggiamento e zaino | `model.item`|
| Regole del combattimento, calcolo dei danni, abilità | `model.combat`|
| Rappresentare mappe, caselle, oggetti sulla mappa, stanze | `model.world`|
| Generare i dungeon | `generation.DungeonGenerator`|
| Costruire il villaggio da file di testo | `generation.MapParser`|
| Leggere i dati di gioco (oggetti, mostri, dungeon) | `content`|
| Salvare e caricare le partite | `persistence`|
| Orchestrare la partita, gestire le fasi, notificare la grafica | `engine.Game`|
| Mostrare finestre, pulsanti, zaino, negozio, registro | `gui`|
| Disegnare mappa, personaggi, mostri, scena di combattimento | `gui.graphics`|

## Pattern e scelte di progettazione
| Pattern / tecnica | Dove | A cosa serve |
|---|---|---|
| **Facade** | `Game` | unico punto d'ingresso per qualsiasi interfaccia utente |
| **Observer** | `GameListener` | il motore avvisa la grafica dei cambiamenti senza conoscerla |
| **Strategy** | `Ability` e le sue implementazioni | ogni classe ha la propria abilità, intercambiabile |
| **Polimorfismo / Template** | `Room` e sottoclassi | ogni tipo di stanza decide cosa accade quando ci si interagisce |
| **Factory Method** | `MonsterTemplate.create()`, `ItemDefinition.toItem()` | costruire oggetti di gioco a partire dai dati |
| **Repository** | `SaveRepository` | nasconde dove e come si salva (JSON, in futuro altro) |
| **DTO + Mapper** | `SaveData`, `SaveMapper` | separare gli oggetti di gioco dal formato di salvataggio |
| **Macchina a stati** | `GamePhase` | `HUB`, `EXPLORING`, `COMBAT`, `GAME_OVER`: ogni azione è valida solo in certe fasi |
| **Composition root** | `DungeonApp` | l'unico punto in cui si scelgono le implementazioni concrete |
| **Dependency Injection** | `DungeonApp`, `Game` | le dipendenze (salvataggio, generatore di dungeon, Random) vengono passate a Game dall'esterno

## Principi SOLID
- **S - Single Responsibility:** ogni classe ha un compito. `DamageCalculator` calcola solo i danni, `SaveMapper` solo la
  conversione verso il formato di salvataggio, `Dungeon` descrive un dungeon mentre `DungeonGenerator` lo costruisce.
- **O - Open/Closed:** nuove stanze, abilità, tipi di oggetto, mostri e dungeon si aggiungono con nuove classi o nuovi
  dati, senza riscrivere quelle esistenti (vedere [Estendibilità](Estendibilita)).
- **L - Liskov:** `Boss` si usa ovunque si usi `Monster`; `BossRoom` ovunque si usi `EnemyRoom`; le due implementazioni di
  `SaveRepository` sono intercambiabili.
- **I - Interface Segregation:** interfacce piccole e mirate (`Consumable`, `Equippable`, `Ability`, `GameListener`).
- **D - Dependency Inversion:** `Game` dipende dalle interfacce `SaveRepository` e (tramite `GameContent`) da
  `ContentProvider`; le implementazioni concrete vengono scelte solo in `DungeonApp`. Inoltre ItemUser e AbilityCatalog invertono due dipendenze che altrimenti sarebbero state circolari. Game dipende dalle interfacce SaveRepository e DungeonFactory, che riceve dal costruttore; le implementazioni concrete si scelgono solo in DungeonApp. Resta una dipendenza diretta da GameContent, MapParser e Combat.
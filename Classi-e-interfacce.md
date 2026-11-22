
## `model.entity` - creature
| Classe | Tipo | Responsabilità |
|---|---|---|
| `Entity` | classe astratta | stato comune di ogni creatura: nome, punti ferita (`protected hp`), subire danni, curarsi; lascia alle sottoclassi le statistiche |
| `Player` | classe finale | l'eroe: livello, esperienza, mana, oro, zaino, arma e armatura equipaggiate; le statistiche derivano da classe e livello |
| `Monster` | classe | nemico comune con ricompense (XP, oro) e comportamento d'attacco per turno |
| `Boss` | classe | nemico speciale: ogni terzo turno raddoppia l'attacco |
| `PlayerClass` | enum | classi giocabili (Guerriero, Mago, Ladro): statistiche iniziali e arma di partenza |

## `model.item` - oggetti
| Classe / interfaccia | Tipo | Responsabilità |
|---|---|---|
| `Item` | classe astratta | dati comuni (id, nome, descrizione, valore); `equals`/`hashCode` basati sull'id |
| `Weapon` | classe | arma con bonus all'attacco |
| `Armor` | classe | armatura con bonus alla difesa |
| `Potion` | classe | pozione che ripristina PV e/o MP |
| `Consumable` | interfaccia | oggetto che si consuma quando usato |
| `Equippable` | interfaccia | oggetto che si può equipaggiare |
| `ItemUser` | interfaccia | chi può usare o equipaggiare gli oggetti (la implementa `Player`): evita che gli oggetti dipendano dalle creature |
| `ItemStack` | record | coppia oggetto/quantità (vista di sola lettura) |
| `Inventory` | classe | zaino: mappa oggetto -> quantità, aggiunta, rimozione, ricerca per id |

## `model.combat` - combattimento
| Classe / interfaccia | Tipo | Responsabilità |
|---|---|---|
| `Combat` | classe | svolgimento dello scontro a turni (attacco, abilità, difesa, uso oggetti, fuga, ricompense); restituisce solo messaggi |
| `DamageCalculator` | classe | calcolo dei danni fisici e magici; riceve il `Random` dall'esterno (test deterministici) |
| `Hit` | record | risultato di un colpo (danno, critico sì/no) |
| `CombatState` | enum | `ONGOING`, `VICTORY`, `DEFEAT`, `FLED` |
| `Ability` | interfaccia | abilità speciale: nome, costo in mana, calcolo del danno |
| `PowerStrike`, `Fireball`, `DoubleStrike` | classi | le tre abilità delle classi giocabili |
| `AbilityCatalog` | classe | associa a ogni classe giocabile la sua abilità speciale |

## `model.world` - mondo di gioco
| Classe / interfaccia | Tipo | Responsabilità |
|---|---|---|
| `GameMap` | classe | griglia di caselle, oggetti posati (`HashMap<Position, MapObject>`), caselle esplorate (nebbia di guerra) |
| `Position` | record | coordinata (x, y), usata come chiave di mappa |
| `Direction` | enum | le quattro direzioni di movimento |
| `TileType` | enum | tipo di casella: pavimento/prato, muro, edificio, albero |
| `ObjectType` | enum | tipo di oggetto sulla mappa: nemico, boss, scrigno, fontana, trappola, locanda, negozio, cristallo, cancello |
| `MapObject` | classe | oggetto su una casella: tipo, stato attivo/consumato, eventuale stanza associata |
| `Room` | classe astratta | cosa accade quando il giocatore interagisce con un oggetto di dungeon |
| `EnemyRoom`, `BossRoom` | classi | incontro con un mostro / con il boss |
| `TreasureRoom`, `RestRoom`, `TrapRoom` | classi | scrigno, fontana curativa, trappola |
| `RoomOutcome` | record | esito di un'interazione: messaggi ed eventuale mostro da combattere |
| `Dungeon` | classe | un dungeon generato: nome, mappa, ricompensa finale |
| `DungeonRun` | classe | esplorazione in corso (nemici rimasti) |

## `content` - dati di gioco
| Classe / interfaccia | Tipo | Responsabilità |
|---|---|---|
| `ContentProvider` | interfaccia | fonte dei contenuti di gioco |
| `JsonContentProvider` | classe | legge i contenuti dai file JSON e dal file del villaggio |
| `GameContent` | classe | catalogo di oggetti, mostri, dungeon e righe di testo del villaggio |
| `ItemDefinition`, `MonsterTemplate`, `DungeonDefinition` | record | "schede" lette dai file JSON; sanno costruire l'oggetto di gioco corrispondente |
| `ItemType` | enum | tipo di oggetto nei file JSON (arma, armatura, pozione) |

## `generation` - generazione dei dungeon e del villaggio
| Classe | Responsabilità |
|---|---|
| `DungeonGenerator` | genera stanze, corridoi e contenuto di un dungeon a partire da una `DungeonDefinition` |
| `MapParser` | costruisce la mappa del villaggio dalle righe di `village.txt` |
| `DungeonFactory` | interfaccia che costruisce un Dungeon a partire da una `DungeonDefinition` |

## `persistence` - salvataggi
| Classe / interfaccia | Tipo | Responsabilità |
|---|---|---|
| `SaveRepository` | interfaccia | salvare, caricare, verificare ed eliminare un salvataggio identificato da uno "slot" |
| `JsonSaveRepository` | classe | implementazione su file JSON |
| `SaveData` | record | istantanea serializzabile della partita (solo dati semplici) |
| `SaveMapper` | classe | conversione tra `Player` e `SaveData` |
| `PersistenceException` | classe | errore di lettura/scrittura dei salvataggi |

## `engine` - motore di gioco
| Classe / interfaccia | Tipo | Responsabilità |
|---|---|---|
| `Game` | classe | Facade: stato della partita, movimento, interazioni, combattimento, negozio, salvataggio; notifica gli osservatori |
| `GamePhase` | enum | fasi del gioco: `NOT_STARTED`, `HUB`, `EXPLORING`, `COMBAT`, `GAME_OVER` |
| `GameListener` | interfaccia | osservatore: riceve messaggi e cambi di stato (e la richiesta di apertura del negozio) |

## `gui` - schermate JavaFX
| Classe | Responsabilità |
|---|---|
| `Launcher` | contiene il `main` e avvia l'applicazione |
| `DungeonApp` | crea la finestra e sceglie le implementazioni concrete (composition root) |
| `MainMenuView` | menu iniziale: nome, classe con anteprima, nuova partita, continua |
| `GameView` | schermata di gioco: pannelli, tastiera, collegamento con `Game` |
| `ShopDialog` | finestra del negozio |

## `gui.graphics` - disegno
| Classe | Responsabilità |
|---|---|
| `MapView` | mappa vista dall'alto: camera, nebbia, minimappa, riquadri informativi, movimento fluido |
| `TileRenderer` | disegno delle caselle di terreno per ogni tema |
| `ObjectRenderer` | disegno di mostri, scrigni, fontane, trappole e punti di interesse |
| `Sprites` | disegno dell'eroe e dei mostri |
| `ScenePanel` | scena animata del combattimento |
| `Backdrop` | sfondi della scena di combattimento |
| `SceneModel` | dati che descrivono cosa mostrare nella scena di combattimento |
| `Draw` | funzioni di utilità per disegnare forme e testo con cache dei colori |

## Test (`src/test`)
| Classe | Cosa verifica                                                                                               |
|---|-------------------------------------------------------------------------------------------------------------|
| `InventoryTest` | impilamento degli oggetti uguali, rimozione                                                                 |
| `CombatTest` | ricompense, salita di livello, attacco del boss, fuga, costo delle abilità                                  |
| `PersistenceTest` | salvataggio e caricamento in JSON e ricostruzione dell'eroe                                                 |
| `GameFlowTest` | dungeon con boss e oggetti raggiungibili, villaggio, movimento, ingresso nei dungeon, percorso fino al boss |

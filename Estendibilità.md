Il progetto è pensato perché le aggiunte più comuni richiedano **nuove classi o nuovi dati**, non la riscrittura di quelle
esistenti. Ecco i meccanismi messi a disposizione e cosa fare in ciascun caso.

## 1. Più dispositivi (desktop, mobile, web)
La logica di gioco (`model`, `content`, `generation`, `persistence`, `engine`) **non dipende da JavaFX**. Una nuova interfaccia deve solo:
1. creare un `Game`, passandogli i contenuti (`GameContent`, letto da un `ContentProvider`), un `SaveRepository`, un `DungeonFactory` e un `Random`;
2. implementare `GameListener` per ricevere messaggi e cambi di stato;
3. tradurre i comandi dell'utente in chiamate a `Game` (`move`, `attack`, `useItem`...);
4. leggere lo stato tramite i metodi di sola lettura (`getPlayer`, `getMap`, `getPosition`, `getCombat`...).

Non serve modificare nessuna classe del modello.

## 2. Nuovi contenuti, senza scrivere codice (solo file)
| Cosa | Come |
|---|---|
| Nuovo oggetto (arma, armatura, pozione) | aggiungere una voce a `items.json` |
| Nuovo mostro o boss | aggiungere una voce a `monsters.json` |
| Nuovo dungeon | aggiungere una voce a `dungeons.json` e un cancello (cifra) in `village.txt` |
| Modificare il bilanciamento | cambiare i numeri nei file JSON |

Se per un mostro o un tema manca il disegno, il gioco usa un'immagine di ripiego (un mostro generico, il tema della cripta);
per un aspetto dedicato si aggiunge un caso nel metodo di disegno corrispondente (`Sprites`, `TileRenderer`, `Backdrop`).

## 3. Nuove funzionalità di gioco (con nuove classi)
| Obiettivo | Cosa aggiungere |
|---|---|
| **Nuova abilità** | una classe che implementa Ability, collegata alla classe giocabile in `AbilityCatalog` |
| **Nuova classe giocabile** | una costante in PlayerClass, la sua abilità in AbilityCatalog e il disegno in `Sprites` |
| **Nuovo tipo di stanza o evento** (es. enigma, mercante) | una sottoclasse di `Room` e un nuovo `ObjectType` (con il suo disegno in `ObjectRenderer`) |
| **Nuovo tipo di oggetto** (es. anello, chiave) | una sottoclasse di `Item`, eventualmente con `Consumable` o `Equippable`, un valore in `ItemType` e un caso in `ItemDefinition.toItem()` |
| **Nuovo comportamento di un nemico** | una sottoclasse di `Monster`, sul modello di `Boss` |
| **Nuovo generatore di dungeon** (es. a caverna, mappe disegnate a mano) | una classe che implementa `DungeonFactory` (package `generation`), da passare a `Game` in `DungeonApp` |

## 4. Nuove fonti di dati e di salvataggio
- **Salvataggio su database o server:** nuova classe che implementa `SaveRepository`, poi si cambia una riga in `DungeonApp`.
- **Contenuti da un'altra fonte** (database, rete): nuova classe che implementa `ContentProvider`.

## 5. Dove si sceglie cosa usare
Tutte le scelte di implementazione concreta (quale `ContentProvider`, quale `SaveRepository`, quale `DungeonFactory`, quale interfaccia grafica) sono in un unico punto, `DungeonApp`. `Game` riceve dall'esterno il salvataggio e il generatore di dungeon (*dependency injection*) e dipende dalle loro interfacce, non dalle implementazioni.

## Limiti noti

- `PlayerClass` è un `enum`: aggiungere una classe richiede di modificarlo e di associarle l'abilità in `AbilityCatalog`.
- Un nuovo `ObjectType` o `ItemType` richiede di aggiungere un caso nei punti che li distinguono (`MapObject.isBlocking`,
  `ObjectRenderer`, `ItemDefinition.toItem`). I `switch` sono concentrati in pochi punti.
- `Game` crea ancora direttamente `Combat` e usa `MapParser` e `GameContent` senza interfacce: potrebbero essere astratti per rendere il motore ancora più sostituibile.
- Le abilità e le statistiche iniziali delle classi sono nel codice, non nei file JSON.

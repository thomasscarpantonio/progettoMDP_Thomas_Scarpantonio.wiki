
# Dungeon Busters

Gioco di ruolo (RPG) in Java con mappa esplorabile vista dall'alto, realizzato per l'esame di *Metodologie di Programmazione*.
Il giocatore sceglie un eroe, cammina nel villaggio, esplora dungeon generati a caso, combatte mostri e boss a turni,
raccoglie tesori, compra equipaggiamento e sale di livello.

## Struttura del progetto
```
progettoMDP_Thomas_Scarpantonio/
├── build.gradle.kts           configurazione di Gradle (Java 25, JavaFX, Gson, JUnit)
├── settings.gradle.kts
├── gradlew, gradlew.bat       wrapper di Gradle
├── saves/                     salvataggi (creata al primo salvataggio, non versionata)
└── src/
    ├── main/
    │   ├── java/it.unicam.cs.mpgc.rpg129518/
    │   │   ├── content/         lettura dei dati di gioco da file
    │   │   ├── engine/     Game: coordina la partita
    │   │   ├── generation/    generazione dei dungeon e costruzione del villaggio
    │   │   ├── gui/  interfaccia JavaFX (e gui/graphics per il disegno)
    │   │   ├── model/       regole di gioco: entity, item, combat, world
    │   │   └── persistence/            salvataggio e caricamento (JSON, XML)
    │   └── resources/         items.json, monsters.json, dungeons.json, village.txt, style.css
    └── test/java/it.unicam.cs.mpgc.rpg129518/       test JUnit
```

## Struttura del gioco
- **3 eroi** giocabili: Guerriero, Mago, Ladro, ognuno con un'abilità speciale.
- **Villaggio camminabile** con locanda, negozio, cristallo di salvataggio e tre cancelli.
- **3 dungeon** (Cripta, Caverne, Fortezza) generati a caso a ogni ingresso, con **nebbia di guerra** e minimappa.
- **Combattimento a turni** con attacco, abilità, difesa, fuga e uso di pozioni.
- **12 tipi di mostri** e 3 boss, oggetti, equipaggiamento, negozio, esperienza e livelli.
- **Salvataggio** in JSON, uno per ogni eroe.

## Come si gioca
**Obiettivo:** completare i tre dungeon sconfiggendo il boss di ciascuno.

1. **Menu iniziale:** scegli nome e classe. "Continua" è attivo solo se per quella classe esiste un salvataggio.
2. **Villaggio:** cammina e urta i punti di interesse per usarli.
   - *Negozio*: compra armi, armature e pozioni; dallo zaino puoi vendere gli oggetti a metà del loro valore.
   - *Locanda*: per 10 monete ripristina vita e mana.
   - *Cristallo azzurro*: **salva la partita**. Non c'è salvataggio automatico.
   - *Cancelli*: ognuno apre un dungeon; i successivi si sbloccano completando il precedente.
3. **Dungeon:** esplora stanze e corridoi, raccogli scrigni, usa le fontane curative, evita le trappole nascoste. Urtando un
   nemico inizia il combattimento. Sconfiggi il boss nell'ultima stanza per completare il dungeon e ricevere una ricompensa.
4. **Torna al villaggio**, prepara l'equipaggiamento e salva.

## Comandi di gioco
| Tasto | Azione |
|---|---|
| `W A S D` / frecce | muoversi (tenendo premuto si cammina) |
| urtare un nemico | inizia il combattimento |
| urtare Locanda, Negozio, cristallo, cancelli | interagire |
| `1` `2` `3` `4` | in combattimento: attacco, abilità, difesa, fuga |
| `H` / `M` | pozione di cura / pozione di mana |
| mouse | zaino (usa, equipaggia, vendi) e pulsanti |

## Indice della Wiki
1. [Funzionalità implementate](Funzionalità)
2. [Responsabilità e architettura](Responsabilità-e-architettura)
3. [Classi e interfacce](Classi-e-interfacce)
4. [Organizzazione dei dati e persistenza](Dati-e-persistenza)
5. [Estendibilità: come integrare nuove funzionalità](Estendibilità)
6. [Dichiarazione di utilizzo di strumenti di AI](Dichiarazione-uso-AI)
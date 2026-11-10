# Dungeon Busters

Gioco di ruolo (RPG) in Java con mappa esplorabile vista dall'alto, realizzato per l'esame di *Metodologie di Programmazione*.
Il giocatore sceglie un eroe, cammina nel villaggio, esplora dungeon generati a caso, combatte mostri e boss a turni,
raccoglie tesori, compra equipaggiamento e sale di livello.

## Come si gioca
- **3 eroi** giocabili: Guerriero, Mago, Ladro, ognuno con un'abilità speciale.
- **Villaggio camminabile** con locanda, negozio, cristallo di salvataggio e tre cancelli.
- **3 dungeon** (Cripta, Caverne, Fortezza) generati a caso a ogni ingresso, con **nebbia di guerra** e minimappa.
- **Combattimento a turni** con attacco, abilità, difesa, fuga e uso di pozioni.
- **12 tipi di mostri** e 3 boss, oggetti, equipaggiamento, negozio, esperienza e livelli.
- **Salvataggio** in JSON (o XML), uno per ogni eroe.
- **Grafica disegnata da codice** (nessuna immagine esterna), movimento da tastiera.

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

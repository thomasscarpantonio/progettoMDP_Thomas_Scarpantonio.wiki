# Funzionalità implementate

## Eroi (classi giocabili)
Alla creazione della partita si sceglie un nome e una classe. Ogni classe ha statistiche iniziali, un'arma di partenza e
un'**abilità speciale** che costa punti mana (MP).

| Classe | PV | MP | Attacco | Difesa | Abilità | Costo | Effetto |
|---|---|---|---|---|---|---|---|
| Guerriero | 40 | 10 | 6 | 4 | Colpo Possente | 4 MP | colpo con attacco raddoppiato |
| Mago | 28 | 25 | 4 | 2 | Palla di Fuoco | 5 MP | danno magico che ignora la difesa |
| Ladro | 32 | 15 | 5 | 3 | Doppio Fendente | 3 MP | due colpi consecutivi |

**Progressione:** si guadagna esperienza sconfiggendo i mostri; servono `20 × livello` XP per salire. A ogni livello:
+6 PV massimi, +3 MP massimi, +1 attacco, +1 difesa ogni due livelli. Salendo di livello vita e mana tornano al massimo.

## Villaggio (hub)
Il villaggio è una mappa camminabile. Urtando i punti di interesse si interagisce con essi:
- **Locanda**: per 10 monete d'oro ripristina tutti i PV e gli MP.
- **Negozio**: acquisto di armi, armature e pozioni; vendita degli oggetti dello zaino a metà del loro valore.
- **Cristallo di salvataggio**: unico modo per salvare la partita.
- **Tre cancelli**: ognuno porta a un dungeon. Il primo è sempre aperto, gli altri si sbloccano completando il precedente.

## Dungeon
| Dungeon | Livello consigliato | Stanze | Boss |
|---|---|---|---|
| Cripta dei Dimenticati | 1 | 6 | Re Scheletro |
| Caverne dei Goblin | 3 | 7 | Troll delle Caverne |
| Fortezza Oscura | 6 | 8 | Drago Antico |

- **Generazione casuale:** a ogni ingresso la mappa è diversa (stanze rettangolari collegate da corridoi).
- **Nebbia di guerra:** si vede solo entro 5 caselle dall'eroe; le zone già visitate restano visibili ma oscurate.
- **Minimappa** in alto a destra e riquadro con il nome del dungeon e i nemici rimasti.
- **Oggetti sulla mappa:** mostri (1-2 per stanza), un boss nell'ultima stanza, scrigni con oggetti e oro, fontane che
  curano, trappole nascoste che infliggono un danno fisso.
- **Completamento:** sconfiggere il boss completa il dungeon, dà una ricompensa casuale e riporta al villaggio.
- È sempre possibile abbandonare il dungeon (senza ricompensa).

## Combattimento a turni
Si inizia urtando un nemico sulla mappa. Azioni disponibili:
- **Attacco**: danno fisico.
- **Abilità speciale**: consuma MP.
- **Difesa**: dimezza il prossimo colpo ricevuto (minimo 1 danno).
- **Fuga**: 50% di successo, impossibile contro un boss.
- **Uso di una pozione**: consuma il turno.

**Formula del danno fisico:** `max(1, attacco - difesa) + valore casuale da 0 a 2`, con il 10% di probabilità di
colpo critico (danno raddoppiato). L'attacco dell'eroe somma statistica di classe, livello e bonus dell'arma; la difesa
somma statistica di classe, livello e bonus dell'armatura. Il boss, ogni terzo turno, raddoppia il proprio attacco.
A fine turno l'eroe recupera 1 MP.

## Oggetti
- **Armi** (bonus attacco) e **armature** (bonus difesa), da equipaggiare dallo zaino.
- **Pozioni** di cura, di mana e un elisir raro, usabili anche in combattimento.
- Gli oggetti uguali si impilano nello zaino.

## Salvataggio
- Un salvataggio **per ogni classe di eroe**, effettuato **solo** al cristallo di salvataggio.
- Nel menu iniziale, "Continua" è attivo solo se per l'eroe selezionato esiste un salvataggio.
- Formato JSON: vedere [Dati e persistenza](Dati-e-persistenza).

## Interfaccia grafica
- Mappa vista dall'alto con camera che segue l'eroe e movimento fluido.
- Scena di combattimento animata con eroe, mostro, barre della vita e numeri di danno.
- Personaggi, mostri, sfondi e oggetti sono **disegnati da codice** (Canvas): nessuna immagine esterna.
- Pannelli per statistiche, zaino e registro degli eventi; tema grafico scuro tramite foglio di stile CSS.

## Test automatici
Test JUnit su inventario, combattimento, salvataggio (JSON), generazione dei dungeon e flusso di gioco completo.

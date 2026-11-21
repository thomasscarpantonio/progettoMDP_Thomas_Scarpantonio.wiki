## Strumenti utilizzati

- Claude

- Gemini
## Scopi per cui ho usato l'AI
### 1. Risoluzione di errori di compilazione e di avvio
Ho sottoposto all'AI messaggi di errore e avvisi incontrati durante lo sviluppo chiedendogli le cause e le correzioni:
- errori di compilazione e di configurazione di Gradle e JavaFX;
- avvisi della JVM mostrati all'avvio con JavaFX e con Gradle;
- errori "Cannot resolve symbol" mostrati da intellij dopo aver provato a clonare il progetto, 
dove non venivano riconosciute alcune classi quando in realtà esistevano, il nome era corretto e non contenevano errori, il quale
si è rivelato essere solo un bug visivo(problema dell'indice di IntelliJ), infatti compilazione e avvio funzionavano lo stesso;
una semplice risincronizzazione di gradle bastava per eliminare gli errori (specificato anche nel readme);

### 2. Aiuto nella realizzazione della grafica
L'AI mi ha aiutato a realizzare l'interfaccia grafica: la mappa vista dall'alto con camera, nebbia di guerra e minimappa, il
disegno dell'eroe, dei mostri, degli oggetti e degli sfondi, la scena di combattimento animata e la gestione dei tasti.
Tutta la grafica è disegnata da codice (Canvas JavaFX); l’aspetto dei componenti dell’interfaccia (pulsanti, pannelli, colori)
è definito da un foglio di stile CSS scritto per il progetto. Non ho usato immagini, icone, font o altri file grafici di terzi.

### 3. Suggerimenti sulla struttura del codice e sulle dipendenze tra classi
Ho chiesto all’AI come organizzare il progetto in modo da rispettare i requisiti della consegna (principi SOLID, estendibilità,
possibilità di usare il gioco su più dispositivi) e quali dipendenze dovessero avere le varie classi. La scelta principale è stata dividere il codice in strati con un solo verso di dipendenza: l’interfaccia grafica conosce il motore di gioco, il motore conosce il modello, ma il modello non sa nulla dell’interfaccia. In questo modo la logica non contiene grafica e potrebbe essere riusata da un client mobile o web. 
Per tenere le classi indipendenti dalle scelte concrete, l’AI mi ha suggerito di usare delle interfacce:
Game non conosce il formato dei salvataggi né l’origine dei dati, ma solo SaveRepository e ContentProvider, 
e le implementazioni vengono scelte in un solo punto, DungeonApp. Allo stesso modo GameListener permette al motore di avvisare la grafica dei cambiamenti senza dipendere da essa.
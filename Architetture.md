# Architettura di alto livello

![]([[https://github.com/Enrico-Rinaldi-JCMaxwell-5AI/HexagonProject/tree/master/Hexagon/Immagine.png|alt=Diagramma]])

Per il progetto è stato utilizzato il motore grafico **Unity 5.5.0f3**.

La divisione principale delle macro aree è avvenuta in 4 cartelle **SplitScreen, Multiplayer, Menu, e Crossover components**. Ogni cartella al suo interno ulteriori divisioni per micro aree o direttamente di tipo di file (scripts, textures, ecc..)

La realizzazione del gioco richiede la creazione di file script in C# che dovranno essere collegati ai componenti (GameObject) e per essere eseguiti dovranno essere istanziati nella scena in esecuzione. 

Il gioco richiederà dei semplici modelli 3D per il corretto funzionamento di esso. Unity genera in automatico le collisioni quindi sarà solamente necessario importare modelli con relative texture annesse.

Per quanto riguarda l'interfaccia grafica (HUD) è stata utilizzata la legacy GUI di Unity. Textures e font sono invece importati dall'esterno.

L'area riguardante i comandi è stata gestita tramite la creazione di uno script per la gestione degli input da tastiera o joystick.

Tutte le preferenze vengono salvate tramite l'utilizzo dei PlayerPrefs (vedere wiki di unity per maggiori informazioni). Vengono salvate le preferenze riguardanti i tasti per gli input e per la risoluzione preferita dello schermo.

I suoni sono stati creati e importati in Unity. Per la riproduzione di essi vengono utilizzate liberie interne di Unity.

# Architettura di basso livello


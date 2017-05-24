## Game.unity
La scena, quindi l'ambiente 3D, viene impostata inserendo tutti gli oggetti statici nella scena di gioco.
La scena viene salvata con il nome Game e l'estensione .unity.

## MenuGUI.cs

Per il menu è stato realizzato uno script chiamato MenuGUI.cs in cui viene gestito tramite la legacy GUI di Unity.
Sono state utilizzate texture importate, create con Gimp. 
Il menu principale presenta tre scelte principali :"gioco splitscreen" "opzioni" "gioco multiplayer"
è presente nel menu principale il titolo: "Hexagon Project" che sfarfalla ed il font utilizzato nel menu principale è scaricato dalla rete .
Le opzioni sono divise in due blocchi: grafica e comandi.
Tramite l'interfaccia creata nello script MenuGUI.cs sarà possibile configurare gli input desiderati, per quanto riguarda il comparto grafico è possibile scegliere e salvare la risoluzione del gioco.
Il menu ha risoluzione fissa 800x450 , qualsiasi risoluzione in gioco deve avere 16/9 come proporzione.

## InputPreferences.cs

Per i comandi è stato realizzato uno script InputPreferences.cs che si occupa di ascoltare gli interrupt e di configurare il tasto premuto sull'azione desiderata dall'utente (abilità o altro) e salvarli su disco.

## InputManager.cs 

Quando si clicca sulla modalità splitscreen verrà utilizzato lo script lo script InputManager.cs insieme allo script MenuGUI.cs (il primo per la gestione dei joystick il secondo per l'interfaccia grafica) che saranno poi disponibili in gioco. Quando almeno due joystick saranno collegati e configurati per le rispettive porte verrà data la possibilità di iniziare la partita instanziando un prefab che contiente il GameController.cs ,SplitScreenView.cs e SplitScreenModel.cs .


## GameController.cs

Per gestire tutti gli avvenimenti durante la partita verrà utilizzato lo script GameController.cs che si occupa del numero di palline in campo, dei cannoni laterali, della torretta centrale, dello spawn delle bombe, il reverse e i punteggi dei giocatori. Seguendo il modello MVC si interfaccia con due script pricipali **SplitScreenView.cs** e **SplitScreenModel.cs** e script minori: Abilities.cs, BallScript.cs, Bomb.cs, ExplosionScript.cs, ExplosionSphere.cs, LimitController.cs, NavController.cs, ParticlesScript.cs, RepulsionScript.cs e ShieldScript.cs.

## SplitScreenView.cs

Gestisce gli input dei controller muovendo le navette e gestisce l'interfaccia grafica.

## SplitScreenModel.cs

Si occupa di tenere tutte le informazioni della partita, sia costanti che variabili, come il numero di palline in campo, il punteggio di ogni giocatore. Non è un Monobehaviour ma è una classe.
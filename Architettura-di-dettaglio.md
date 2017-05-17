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

Quando si clicca sulla modalità splitscreen verrà utilizzato lo script lo script InputManager.cs insieme allo script MenuGUI.cs (il primo per la gestione dei joystick il secondo per l'interfaccia grafica) che saranno poi disponibili in gioco. Quando almeno due joystick saranno collegati e configurati per le rispettive porte verrà data la possibilità di iniziare la partita

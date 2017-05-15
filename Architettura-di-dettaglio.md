## Menu 

Per il menu è stato realizzato uno script chiamato MenuGUI.cs in cui viene gestito tramite la legacy GUI di Unity.
Sono state utilizzate texture importate, create con Gimp. 
Il menu principale presenta tre scelte principali :"gioco splitscreen" "opzioni" "gioco multiplayer"
è presente nel menu principale il titolo: "Hexagon Project" che sfarfalla ed il font utilizzato nel menu principale è scaricato dalla rete .
Le opzioni sono divise in due blocchi: grafica e comandi.
Per i comandi è stato realizzato uno script InputPreferences.cs che si occupa di ascoltare gli input e salvarli su disco.
Tramite l'interfaccia creata nello script MenuGUI.cs sarà possibile configurare gli input desiderati, per quanto riguarda il comparto grafico è possibile scegliere e salvare la risoluzione del gioco.
Il menu ha risoluzione fissa 800x450 , qualsiasi risoluzione in gioco deve avere 16/9 come proporzione.
Quando si clicca sulla modalità splitscreen verrà utilizzato lo script 
## 
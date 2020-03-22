# Klasse Connect4
# Klasse Connect4_alt
/src/aufg1/Connect4_alt.java
## Klassen-variablen
_pos_ - __private char__[8][8], nicht initialisiert  
_pos_ speichert die Positionen der bereits gesetzten Token auf dem Brett des gerade laufenden Spiels. _pos_ hat folgende Zeilen- und Spaltenauflösung: _pos_[Zeile][Spalte]

_empty_ - __private char__, initialisiert mit '.'  
Platzhalter für unbelegte Positionen auf dem Brett

_player1_,_player2_ - __private char__, initialisiert
_player1_ und _player2_ sind die Token-Repräsentation für den jeweiligen Spieler. Spieler 1 hat Token 'O' und Spieler 2 hat Token 'X'

_player1Turn_ - __private boolean__, initialized with true  
Notiert, ob Spieler 1 gerade am Zug ist

_gameEnded_ - __private boolean__, initialized with false  
Notiert ob das Spiel bereits gewonnen ist. Es ended wenn ein Spieler gewonnen hat oder kein Spieler mehr Tokens setzen kann.
##Konstruktor
Default Java constructor
##Funktionen
_start()_ throws Exception - __public void__  
Initialisiert das Spiel und startet es

_game()_ throws Exception - __public void__  
Liest den Konsoleninput und checkt, ob er gültig ist  
_Gültiger Input_  
q oder Q - Spiel beenden  
Nummern 1 bis 8 - Setzt einen Token des Spielers der gerade am Zug ist in die jeweilge Spalte (von 8)

_display()_ - __private void__  
Gibt des Brett mit Spaltennummern oben und unten aus 

_toString()_ -  __public String__  
gibt die Stringrersäsentation zurück

_winner()_ - __private String__  
Gibt den Gewinner oder ein Unentschieden zurück

_Wieso wir das nicht objektorientiert gelöst haben?_ - __private String__  
Wieso sollten wir.

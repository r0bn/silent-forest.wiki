# Project silent-forest

## Refactoring

Rollen
* King
* Hill
* Player

Inputs
* Simple Funk Input (radio.available)
* XBEE Funk Input (Serial1.available)
* Buttons

Outputs
* Simple Funk (Payload)
* XBEE Funk (Serial1.write)
* LED's

Game Stats

* Ini
* Start
* Play
* End

Wiederholende Funktionen
* jede Sekunde
  * Player sendet
  * Hill Update
  * King Update
* Aktualisierung LED anzeigen

### Konzept 1 Refactoring

* Top Level Inputs
  * Second Level Roles

### Konzept 2 Library

* Eine Klasse per Rolle
* KingRoleClass
  * send_global_status()
* HillRoleClass
  * send_hill_status()
  * receive_stuff()

* Nachteil Klassen müssen Funk Librarys implementieren

### Konzept 3 

* Library handelt entsprechend Game Stats

* Input Xbee
  * Paket entpacken
    * If Funktion jeweilige Library Funktion mit Parametern aufrufen

* Input Simple Funk
  * Paket entpacken
    * If Funktion jeweilige Library Funktion mit Parametern aufrufen

* Buttons abrufen
  * LED's aktualiseren

* Game Zyklus (momentan 1s)
  * Based on Role
    * Update Hill
    * Update King
    * Update Player
  * Reaktion based on Game Stat
    * Status versenden

#### Library Konzept

* KingClass
  * receive_hill_status(hillId, timestamp) 
  * update()
    * verbeitet eingangene events
    * aktualisert spielstände
    * aktulisiert ggf. spielstand
  * get_global_status()
    * Wird im Rekations Bereich aufgerufen, draus dann ein Paket und versendet


### Konzept 4

main.cpp

* readRadio
  * paket paket payload
  * if hill
    * if type = 2
      * hill.doSomenthing()
  * if player
  * if king

* readXbee


* game status in der classe
* PlayerClass (player verwendet nur playerClass)
  * globale spielstände für anzeigen

* HillClass
* KingClass

* 2 Teams
<<<<<<< HEAD
# Master Mind – Gioco in Flutter

Benvenuto in **Master Mind**, un’implementazione moderna e personalizzabile del celebre gioco di logica per indovinare codici segreti, sviluppata interamente in **Flutter**.

## Cos'è Master Mind?

Master Mind è un gioco da tavolo classico in cui un giocatore deve indovinare un **codice segreto** composto da una sequenza di colori. Dopo ogni tentativo, il giocatore riceve un feedback:
- **Rosso**: colore corretto nella posizione corretta.
- **Bianco**: colore corretto, ma in posizione sbagliata.
- **Grigio**: nessun suggerimento.

L’obiettivo è **indovinare l’intero codice** nel minor numero di tentativi possibile, prima di esaurire i tentativi a disposizione.

## Funzionalità

- **Personalizzazione della difficoltà** prima di iniziare:
  - Numero di tentativi (da 6 a 12)
  - Numero di colori disponibili (da 6 a 8)
  - Lunghezza del codice segreto (da 4 a 6)
- Feedback visivo chiaro dopo ogni tentativo
- Interfaccia responsive e supporto per tema chiaro/scuro
- Regole del gioco accessibili in qualsiasi momento
- Riprova facilmente con un solo clic

## Requisiti

- Flutter SDK ≥ 3.0
- Dart SDK ≥ 2.17

## Personalizzazione

Puoi facilmente estendere il gioco modificando:

- allAvailableColors per aggiungere nuovi colori
- I range degli slider per regolare ulteriormente la difficoltà

## Licenza
Questo progetto è distribuito sotto la licenza **MIT**.

## Come eseguire il gioco

1. Clona il repository:
   ```bash
   git clone https://github.com/Fankyostro17/MasterMindGame
   cd master_mind

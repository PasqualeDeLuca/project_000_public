# La Rosa e il Bambino

Un'applicazione interattiva sviluppata in Unity e C# come progetto di apprendimento avanzato per approfondire programmazione orientata agli oggetti, architettura software e sviluppo di interfacce utente.

    
## Overview

**La Rosa e il Bambino** è il primo progetto che ho sviluppato utilizzando Unity e C#.

L'obiettivo principale non era soltanto realizzare un videogioco completo, ma utilizzare il progetto come ambiente di apprendimento per acquisire esperienza pratica nella progettazione software, nella gestione dello stato applicativo, nello sviluppo di sistemi modulari e nella costruzione di interfacce utente interattive.

Il progetto è stato sviluppato interamente in autonomia nell'arco di oltre un anno, occupandomi di tutte le fasi del ciclo di sviluppo:

- Analisi e progettazione
- Architettura software
- Sviluppo in C#
- UI e UX
- Gestione dati
- Localizzazione
- Testing e debugging
- Asset creation e animazioni

## Software Engineering Highlights

### State-Driven Architecture

L'applicazione utilizza una gestione centralizzata dello stato tramite enumerazioni e state machine dedicate.

Tra gli stati gestiti:

- Application Lifecycle
- Navigation Flow
- Battle Flow
- Character States
- Tutorial States

Questo approccio ha permesso di mantenere il comportamento dell'applicazione prevedibile, modulare e facilmente estendibile.

### Data-Driven Content Management

La progressione narrativa è completamente separata dalla logica applicativa.

Eventi, dialoghi e configurazioni vengono caricati dinamicamente da file JSON strutturati.

Vantaggi:

- Separazione tra dati e codice
- Maggiore manutenibilità
- Contenuti facilmente modificabili
- Supporto nativo alla localizzazione

### Modular System Design

L'applicazione è organizzata in sistemi specializzati con responsabilità ben definite:

- GameManager
- DialogueManager
- BattleManager
- TutorialManager
- Localization Systems
- Save Systems

Ogni modulo gestisce un singolo dominio funzionale riducendo l'accoppiamento tra componenti.

### Persistence Layer

Implementazione di un sistema di persistenza tramite serializzazione binaria.

Dati salvati:

- Checkpoint
- Progressione
- Statistiche del personaggio
- Livello di difficoltà

Il sistema consente il recupero dello stato dell'applicazione tra sessioni differenti.

### Localization Architecture

Supporto multilingua completo mediante:

- Unity Localization Tables
- JSON localizzati
- Fallback automatici

Lingue supportate:

- Italiano
- Inglese
- Francese
- Tedesco
- Spagnolo

### Asynchronous Workflows

Utilizzo estensivo di Coroutines per la gestione di processi asincroni:

- Animazioni UI
- Sequenze narrative
- Tutorial guidati
- Transizioni
- Eventi temporizzati

## User Interface Development

Una parte significativa del progetto è stata dedicata alla progettazione e implementazione dell'interfaccia utente.

Funzionalità sviluppate:

- Main Menu
- Dialogue System
- Interactive Tutorial
- Combat HUD
- Health Indicators
- Power-Up Screens
- End Game Screens

Particolare attenzione è stata dedicata al feedback visivo e all'esperienza utente attraverso:

- Animazioni contestuali
- Transizioni fluide
- Effetti visivi
- Gestione degli input touch

## Technical Features

- Custom Dialogue System
- Typewriter Text Rendering
- Touch Input Handling
- Save & Load System
- Dynamic Resource Loading
- Animation State Management
- Custom Parallax System
- Event Sequencing Framework
- Data-Driven Story Progression
- Mobile-Oriented UI


## Screenshots

<p align="center">
  <img width="450" alt="Screenshot #1" src="https://github.com/user-attachments/assets/2155a3a8-bd21-457e-ae94-ae8dec2b08da" />
  <img width="450" alt="Screenshot #2" src="https://github.com/user-attachments/assets/c641773e-93d4-46d0-bebf-9619ab689377" />
</p>

## Technologies

### Languages

- C#

### Development

- Object-Oriented Programming
- State Machine Architecture
- Data-Driven Design
- Modular Architecture
- Serialization

### Engine & Tools

- Unity
- TextMeshPro
- Unity Localization

### Data Management

- JSON
- Binary Serialization

### UI Development

- Unity UI
- Mobile Touch Input
- Animation Controllers

## Key Skills Demonstrated

Questo progetto mi ha permesso di sviluppare competenze direttamente trasferibili allo sviluppo Front-End e Full-Stack:

- Software Architecture
- State Management
- UI Development
- User Experience Design
- Data Modeling
- Localization
- Modular Design
- Application Lifecycle Management
- Debugging & Troubleshooting
- Independent Project Ownership

## Project Status

Completed.

Released as a personal learning project and software engineering portfolio piece.

## Source Code

The source code is private.

This public repository exists as a showcase of the project and the software engineering concepts explored during development.

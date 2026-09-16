# The Rose and the Child

An interactive narrative game developed with Unity and C# as an advanced learning project focused on object-oriented programming, software architecture, state management, and interactive UI development.

## Overview

**The Rose and the Child** was my first project developed using Unity and C#.

The main goal was not only to create a complete interactive experience, but also to use the project as a practical learning environment for exploring software design, application state management, modular systems, data-driven development, and interactive user interfaces.

The project was developed independently over more than a year, covering the entire development lifecycle:

- Analysis and design
- Software architecture
- C# development
- UI and UX
- Data management
- Localization
- Testing and debugging
- Asset creation and animation

## Tech Stack

### Languages

- C#

### Engine & Frameworks

- Unity
- Unity UI
- TextMeshPro
- Unity Localization

### Data Management

- JSON
- Binary Serialization

### Software Engineering

- Object-Oriented Programming
- State Machine Architecture
- Data-Driven Design
- Modular Architecture
- Serialization
- Event-Driven Systems

### UI & Interaction

- Unity UI
- Mobile Touch Input
- Animation Controllers
- UI Animation
- Responsive Mobile-Oriented Interfaces

## Features

- Custom Dialogue System
- Data-Driven Story Progression
- Interactive Tutorial
- Turn-Based / State-Driven Combat Flow
- Custom Typewriter Text Rendering
- Save & Load System
- Dynamic Resource Loading
- Character State Management
- Animation State Management
- Custom Parallax System
- Event Sequencing Framework
- Multi-language Localization
- Mobile Touch Input
- Mobile-Oriented UI
- Visual Feedback and UI Transitions

## Software Engineering Highlights

### State-Driven Architecture

The application uses centralized state management through dedicated enumerations and state machines.

The main state flows include:

- Application Lifecycle
- Navigation Flow
- Battle Flow
- Character States
- Tutorial States

This approach helped keep application behavior predictable, modular, and easier to extend.

### Data-Driven Content Management

Narrative progression is separated from the application's core logic.

Events, dialogues, and configuration data are loaded dynamically from structured JSON files.

This provides:

- Separation between data and code
- Improved maintainability
- Easily editable content
- Support for localized content

### Modular System Design

The application is organized into specialized systems with clearly defined responsibilities:

- `GameManager`
- `DialogueManager`
- `BattleManager`
- `TutorialManager`
- Localization Systems
- Save Systems

Each module is responsible for a specific functional domain, helping reduce coupling between components and making the codebase easier to maintain.

### Persistence Layer

The project includes a persistence system based on binary serialization.

Persisted data includes:

- Checkpoints
- Game progression
- Character statistics
- Difficulty level

The system allows the application state to be restored across different sessions.

### Localization Architecture

The application includes a complete multi-language localization system based on:

- Unity Localization Tables
- Localized JSON data
- Automatic fallbacks

Supported languages:

- Italian
- English
- French
- German
- Spanish

### Asynchronous Workflows

Unity Coroutines are extensively used to coordinate asynchronous and time-dependent workflows, including:

- UI animations
- Narrative sequences
- Guided tutorials
- Scene and UI transitions
- Timed events

## User Interface

A significant part of the project was dedicated to designing and implementing the user interface.

The application includes:

- Main Menu
- Dialogue System
- Interactive Tutorial
- Combat HUD
- Health Indicators
- Power-Up Screens
- End Game Screens

Particular attention was given to visual feedback and user experience through:

- Contextual animations
- Smooth transitions
- Visual effects
- Touch input handling

## Screenshots

<p align="center">
  <img width="450" alt="Screenshot #1" src="https://github.com/user-attachments/assets/2155a3a8-bd21-457e-ae94-ae8dec2b08da" />
  <img width="450" alt="Screenshot #2" src="https://github.com/user-attachments/assets/c641773e-93d4-46d0-bebf-9619ab689377" />
</p>

## Key Skills Demonstrated

This project allowed me to develop skills that are transferable to software development beyond game development, particularly in Front-End and Full-Stack environments:

- Software Architecture
- Object-Oriented Programming
- State Management
- UI Development
- User Experience Design
- Data Modeling
- Data-Driven Development
- Localization
- Modular Design
- Application Lifecycle Management
- Serialization
- Asynchronous Programming
- Debugging & Troubleshooting
- Independent Project Ownership

## Project Status

**Completed**

Released as a personal learning project and software engineering portfolio piece.

## Source Code

The source code is private.

This public repository serves as a showcase of the project, its architecture, technical implementation, and the software engineering concepts explored throughout its development.

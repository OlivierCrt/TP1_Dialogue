# VoiceXML Meeting Room Reservation System

## Overview

This project is part of the "Spoken Human-Machine Interaction" course (DOHM - SRI 5A) at Université Paul Sabatier. The objective is to develop a VoiceXML-based application that interacts with users to manage meeting room reservations.

The system is implemented using:
- **VoiceXML (.vxml)** for dialogue management
- **SRGS grammars (.grxml)** for user input understanding
- **Optimtalk** tools for testing

## Project Structure

- `V0/` – Initial application version provided for understanding and extension
- `V1/` – First version with added features (date, time, room name, etc.)
- `V1_bis/` – Improved version with implicit confirmations and modular dialogue
- `grammars/` – Folder containing all .grxml grammar files
- `logs/` – Execution logs for debugging purposes

## Key Features

- **User authentication** (subscriber number between 1 and 2500)
- **Room reservation request** with the following slots:
  - Date
  - Start time
  - Duration
  - Room name and building (optional)
  - Meeting subject (optional)
- **Explicit and implicit confirmations**
- **Help and exit options at any point**
- **SQL query generation (simulated)** for inserting reservation data

## Tools Used

- `ot_grammar_tester.exe` — Test individual grammars
- `ot_vxml_interpreter.exe` — Run VoiceXML application offline

## How to Run

1. Open a terminal (cmd) in the Optimtalk directory.
2. Test a grammar: ot_grammar_tester.exe C:/path/to/grammar.grxml
3. Run the application: ot_vxml_interpreter.exe C:/path/to/application.vxml

# Redis Viewer / Editor

Voodis is a Redis data browser and editor written in the **Voo** programming language.

## Purpose

The application will provide a clear interface for connecting to Redis, browsing keys and data types, viewing values, and editing Redis data safely.

## Project Structure

- `code/datamodels/` - data shapes displayed and edited by the application
- `code/models/` - data access and storage logic
- `code/viewmodels/` - presentation state and actions exposed to the UI
- `code/views/` - Windows desktop UI and user interaction
- `code/Voodis.voo` - application entry point
- `tests/` - automated tests

## Status

The initial Windows desktop UI lists, views, creates, updates, and deletes sample keys in memory. It is not connected to a Redis server yet. Run it from the repository root with `voo run code\Voodis.voo`, or compile a Windows GUI executable with `voo compile code\Voodis.voo --windows-gui`.

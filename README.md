# Todo App

A simple command-line and GUI-based todo application built in Python.

## Features

- **Add**: Add new items to your todo list
- **Show**: Display all current todo items
- **Edit**: Modify existing todo items
- **Complete**: Remove completed items from the list
- **Persistent**: All todos are saved to a text file

## Project Structure

- `cli.py` - Command-line interface for managing todos
- `gui.py` - Graphical user interface (GUI-based) for managing todos
- `functions.py` - Core functions for reading/writing todos
- `todos_item.txt` - File that stores the todo items

## Installation

1. Clone or download this project
2. Create a virtual environment:
   ```bash
   python3 -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
    ```
3. Install required dependencies:
   ```bash
      pip install FreeSimpleGUI
   ```

## Usage

### Command-Line Interface
Run the CLI version:
```bash
python cli.py
``` 
Example commands:
- `add Buy groceries` - Adds a new todo item
- `show` - Displays all todo items
- `edit 1` - Edits the first todo item
- `complete 1` - Marks the first todo item as completed
- `exit` - Exits the application

### Graphical User Interface
Run the GUI version:
```bash
python gui.py
```
Use the buttons to add, show, edit, and complete todo items.

## Requirements
- Python 3.6+
- FreeSimpleGUI (for GUI version)

## Notes

- Todo items are stored in todos_item.txt in plain text format
- Each todo item appears on a new line
- The application displays the current date and time on startup

## Future Enhancements

- Add due dates to todos
- Add priority levels
- Add categories/tags
- Implement a database instead of text file storage
- Add persistence to GUI version

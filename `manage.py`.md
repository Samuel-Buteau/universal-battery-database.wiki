The following commands can be run in Command Prompt (Windows) or a Bash environment (Linux/macOS). Remember to [activate your Python environment](https://github.com/Samuel-Buteau/universal-battery-database/wiki/Creating-and-Activating-Python-Environments).

## Web Page

To see the web page and start developing, run
```
python3 manage.py runserver 0.0.0.0:8000
```
then visit `http://localhost:8000/` with a web browser.

## Background Tasks

When running the code in production, run
```bash
python3 manage.py process_tasks
```
in a separate terminal to allow background tasks (such as parsing data files). This will process the tasks as they are defined.
This is a quick tutorial for installing and activating a Python virtual environment `env`.

## Creating a new virtual environment

### Windows:
Enter the following in Command Prompt
```cmd
>mkvirvualenv env
```

### Unix (Linux and macOS):
Enter the following in a Bash environment (often via a Terminal emulator)
```bash
$ python3 -m venv env
```

### Use Anaconda (user-friendly, supports most platforms):
Alternatively, you can [install Anaconda](https://docs.anaconda.com/anaconda/install/) on Windows and Unix systems and create a virtual environment using its graphical user interface.

## Activating a virtual environment

### Windows:
```cmd
>workon env
```

If you don't remember the name of your virtual environment, you can list existing environments:

```cmd
>workon
```

### Unix:
```bash
$ source env/bin/activate
```
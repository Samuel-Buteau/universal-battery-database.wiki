This is a quick tutorial for installing and activating a Python virtual environment `env`.

## Creating a new virtual environment

### For Windows, open Command Prompt and enter the following:
```cmd
> mkvirvualenv env
```

### For a Unix-based system (Linux and macOS) open a Bash shell and enter the following:
```bash
$ python3 -m venv env
```

## Activating a virtual environment

## cmd (Windows):
```cmd
> workon env
```

If you don't remember the name of your virtual environment, you can list existing environments:

```cmd
> workon
```

## Bash (Unix):
```bash
$ source env/bin/activate
```
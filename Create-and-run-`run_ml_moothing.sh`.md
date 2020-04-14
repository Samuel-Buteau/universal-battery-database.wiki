Users are recommended to create a file called `run_smoothing.sh` that specifies the dataset version for convenience. `run_smoothing.sh` is already in the `gitignore`. The script should and take in two arguments - output path and notes (optional), then call `smoothing.sh`.

Example `run_ml_smoothing.sh`:
```bash
# $1 specifies the outputpath for figures and $2 is an optional text for notes
sh smoothing.sh $1 TESTING0 $2
```

Then run `sh run_smoothing.sh path-figures optional-note-to-self`.
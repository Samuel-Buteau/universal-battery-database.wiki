## Using this script...

To run `reload.bat`, enter the following into Command Prompt.
```cmd
>reload.bat database-name owner-name dataset-path
```

The command line argument `%1` is the name for the database; `%2` is the name of the owner (user from PostgreSQL); `%3` is the folder that contains the data files (this path might need to be put in quotes `"`).

When prompted by Postgres, as shown below, enter the password for the default user (the user used to create other users) for the database. This is **not** the same as the password in `cycling/config.ini`.
```
Password for user postgres:
```


## What this script does...

Destroy an existing database:
```cmd
Drop database %1;
```
Create a database:
```cmd
echo create database %1 with owner %2;
```
Create tables in the database:
```cmd
python manage.py makemigrations
python manage.py migrate
```
Populate tables in the database with various information defining the file names (e.g. what they mean, how they map to metadata, etc.):
```cmd
python manage.py edit_database_filename_database --mode add_category
python manage.py edit_database_filename_database --mode add_charger_drive_profile
python manage.py edit_database_filename_database --mode add_experiment_type
python manage.py edit_database_filename_database --mode display --model Category
python manage.py edit_database_filename_database --mode display --model ChargerDriveProfile
python manage.py edit_database_filename_database --mode display --model ExperimentType
```
Add the files from the data folder:
```cmd
python manage.py edit_database_filename_database --mode just_add_files --data_dir=%3
```
The above command above can be run as many times as necessary. For example, you could schedule this command to be run everyday at midnight. The program will go into the specified folder and check for changes, such as new, deleted, and modified files, and update the tables in the database in the program's memory (a virtual file system).

Process the file names in the virtual file system:
```cmd
python manage.py edit_database_filename_database --mode just_parse_database_files
```
For file formats that follow a lab's chosen convention, the process will succeed and valid metadata will be extracted. For other problematic files, the process stops, and though some metadata will still be extracted, not all will be valid.
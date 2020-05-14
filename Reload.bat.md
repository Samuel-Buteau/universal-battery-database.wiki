This is a description of various useful commands contained in this script. In this script; `%1` is the name for the database; `%2` is the name of the owner (user from PostgreSQL); `%3` is the folder that contains the data files.

To destroy an existing database:
```cmd
echo drop database %1;
```
To create a database:
```cmd
echo create database %1 with owner %2;
```
To create tables in the database:
```cmd
python manage.py makemigrations
python manage.py migrate
```
To populate tables in the database with various information defining the file names (e.g. what they mean, how they map to metadata, etc.):
```cmd
python manage.py edit_database_filename_database --mode add_category
python manage.py edit_database_filename_database --mode add_charger_drive_profile
python manage.py edit_database_filename_database --mode add_experiment_type
python manage.py edit_database_filename_database --mode display --model Category
python manage.py edit_database_filename_database --mode display --model ChargerDriveProfile
python manage.py edit_database_filename_database --mode display --model ExperimentType
```
To add the files from the data folder:
```cmd
python manage.py edit_database_filename_database --mode just_add_files --data_dir=%3
```
The above command above can be run as many times as necessary. For example, you could schedule this command to be run everyday at midnight. The program will go into the specified folder and check for changes, such as new, deleted, and modified files, and update the tables in the database in the program's memory (a virtual file system).

To process the file names in the virtual file system:
```cmd
python manage.py edit_database_filename_database --mode just_parse_database_files
```
For file formats that follow the lab's chosen convention, the process will succeed and valid metadata will be extracted. For other problematic files, the process stops, and though some metadata will still be extracted, not all will be valid.

```cmd
python manage.py import_and_process_raw_neware --DEBUG
```
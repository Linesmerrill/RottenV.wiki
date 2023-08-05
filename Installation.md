# How to install this and make it run correctly

## Steps:

1. Add the following resources as dependencies for RottenV
  - [oxmysql](https://github.com/overextended/oxmysql/releases) - For the MySQL drivers and packages
  - [pogressBar](https://github.com/SWRP-PUBLIC/pogressBar/releases)
  - MySQL database (need help, see below [How to install MySQL for FiveM](#how-to-install-mysql-for-fivem)

2. Start the server and verify that there are no errors in the logs

## How to Install MySQL for FiveM

### Prerequisites

- [XAMPP](https://www.apachefriends.org/) - For running the MySQL database
- [HeidiSQL](https://www.heidisql.com/download.php) - For viewing the tables and running SQL queries

> For a step-by-step guide to getting this up and running, check out this video [How to install & setup MySQL for FiveM](https://youtu.be/vD6jvqXDh58)

### Create a new MySQL Database

From inside the HeidiSQL UI. Click on Query -> New query tab (or Ctrl+T). Then run the following command to create a new Database

```
CREATE DATABASE `fivem`
```

### Populate the Database with the included `sql` file

Open the [database.sql](https://github.com/Linesmerrill/RottenV/blob/master/database.sql) file and run the included sql inside HeidiSQL to populate the database with the proper tables.

### Add Database Connection string to FiveM `server.cfg`

```
set mysql_connection_string "user=root;password=;host=localhost;port=3306;database=fivem"
```



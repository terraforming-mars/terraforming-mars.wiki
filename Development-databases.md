The system has three database options to choose from. This document talks about them from the perspective of local development, only.

1. Sqlite, the default development database
2. PostgreSQL, the preferred production database
3. LocalFilesystem, a fake database make from storing JSON files in a directory.

## SQLite

SQLite is so simple to use that you don't have to do anything, and you'll have a
working database. You can learn how to use SQLite online very easily. The important
thing to know about SQLite is that everything is stored in one file locally on your
filesystem. In fact, it's stored in your repo's directory in the file `./db/game.db`
(`./db` is in `.gitignore` for this purpose.)

## PostgreSQL

PostgreSQL is the preferred database for running on production. But how are you going
to test changes to PostgreSQL code without a local database? Here's how to create your
own local database. (This assumes you're using Ubuntu, but you can find the document
for your operating system anywhere.) I followed [these instructions]
(https://www.digitalocean.com/community/tutorials/how-to-install-and-use-postgresql-on-ubuntu-20-04)

(I'm no PostgreSQL expert here, so you're a bit on your own for details. But PLEASE update this document if you can.)

1. Make sure PostgreSQL is installed and up to date:

```
$ sudo apt update
$ sudo apt install postgresql postgresql-contrib
```

2. Create a user with a username, and give it admin priveleges (unless you are concerned about that, I suppose.)

```
$ sudo -u postgres createuser --interactive

Output
Enter name of role to add: sammy
Shall the new role be a superuser? (y/n) y
```

3. Give that new user a password
```
$ sudo -u postgres psql

postgres=# \du
postgres=# alter user sammp with password 'apassword';
```

4. Create the database.

```
sudo -u postgres createdb terraforming-mars
```

5. Then update your .env file to indicate you want to connect to that postgresql instance.

```
# .env file
POSTGRES_HOST=postgresql://sammy:apassword@localhost/terraforming-mars
```

## LocalFilesystem

LocalFilesystem is a bunch of files stored in `./db/files/` (and is also
therefore ignored by git) and stores files in readable JSON format. This
allows you to edit games on the fly. (Though you will have to stop the server,
edit the game file, and then restart the server.) It also stores game history
in `./db/files/history/` which means you can compare past versions by running
`diff` or perform undos by hand by copying files from the `history` directory,
replacing the top-level entry.
# For development, we will work with local databases.

## Initialization

1. Install postgres
   * I used http://postgresapp.com/
2. Create a local database
   * In a terminal, type the following 

   ```sh
    $ psql
    # create database <name_of_database>
    ```
3. In your env terminal (from README) set your personal databaseURL

    ```sh
    (env) server % export DATABASE_URL="postgresql://localhost/<name_of_database>"
    ```

4. Migrate to update your db (make sure you have latest changes pulled from GH)

   ```sh
    (env) server % python manage.py db init
    (env) server % python manage.py db migrate
    (env) server % python manage.py db upgrade
    ```

## Workflow

1. To make changes to db schemas, edit `models.py`

2. If you make changes, you must migrate the db

   ```sh
    (env) server % python manage.py db migrate -m "optional message"
    (env) server % python manage.py db upgrade
    ```
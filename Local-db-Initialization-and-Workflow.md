# For development, we will work with local databases.

## Initialization

1. Install postgres
   * I used http://postgresapp.com/
2. Create a local database
   * In a separate terminal, type the following 

   ```sh
    psql
    create database <name_of_database>
    ```
3. In your env terminal (from README) set your personal databaseURL

    ```sh
    export DATABASE_URL="postgresql://localhost/<name_of_database>"
    ```

4. Migrate to update your db (make sure you have latest changes pulled from GH)

   ```sh
    make create-db

    # or

    make db-init
    make db-migrate
    make db-upgrade

    # or

    python manage.py db init
    python manage.py db migrate
    python manage.py db upgrade
    ```
**Troubleshooting**: If you have problems updating or creating a database, try deleting the "migrations" folder and running `make create-db` again. You may also try just doing the `python manage.py db migrate` and `python manage.py db upgrade` commands.  

## Workflow

1. To make changes to db schemas, edit `models.py`

2. If you make changes, you must migrate the db

   ```sh
    (env) server % python manage.py db migrate -m "optional message"
    (env) server % python manage.py db upgrade
    ```
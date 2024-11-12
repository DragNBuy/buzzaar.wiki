# Buzzaar Backend Documentation

This guide will help you set up and run the backend for the Buzzaar project.

## Prerequisites
- [Python 3](https://www.python.org) installed on your system
- pip, pip-dev, pip-venv installed
- [Poetry](https://python-poetry.org) installed on your system (using a tool like pipx is highly recommended)

## Installation Steps

1. Clone the repository:

   ```bash
   git clone git@github.com:DragNBuy/buzzaar.git
   ```

2. Navigate to the backend directory:

   ```bash
   cd buzzaar-backend/buzzaar_core
   ```

3. Create a virtual environment and install all dependencies using Poetry:

   ```bash
   poetry install
   ```

4. Activate the virtual environment:
   - **Bash**:
     ```bash
     poetry shell
     ```

5. Install PostgreSQL and create the database:

   - Install PostgreSQL:
     ```bash
     sudo apt update
     sudo apt install postgresql postgresql-contrib
     ```

   - Switch to the PostgreSQL user and open the PostgreSQL prompt:
     ```bash
     sudo -i -u postgres
     psql
     ```

   - Create the database and user:
     ```sql
     CREATE DATABASE buzzaar_db;
     CREATE USER buzzaar_user WITH PASSWORD 'secure password';
     ```

   - Grant all privileges to the user on the database:
     ```sql
     GRANT ALL PRIVILEGES ON DATABASE buzzaar_db TO buzzaar_user;
     
     ```

   - Exit the PostgreSQL prompt:
     ```sql
     \q
     ```

   - Exit from the PostgreSQL user:
     ```bash
     exit
     ```

6. Navigate to the core application:

   ```bash
   cd buzzaar-core
   ```

7. Create a `.env` file in the directory with the following content:

   ```
   DEBUG=True
   SECRET_KEY=A Django secret key, that needs to be generated using from django.core.management.utils import get_random_secret_key
   ALLOWED_HOSTS=localhost,127.0.0.l

   POSTGRES_DB=buzzaar_db
   POSTGRES_USER=buzzaar_user
   POSTGRES_PASSWORD=secure password
   POSTGRES_HOST_AUTH_METHOD=md5
   DATABASE_PORT=5432
   ```

   To generate the `SECRET_KEY`, run the following commands:
   
   ```bash
   python3.12 manage.py shell
   ```
   
   Then, in the Python shell:
   
   ```python
   from django.core.management.utils import get_random_secret_key
   get_random_secret_key()
   ```
   
   Copy the generated key, and then press `CTRL+D` to exit the shell.

8. Apply migrations to set up the database:

   ```bash
   python3.12 manage.py makemigrations # Optional
   python3.12 manage.py migrate
   ```

9. Start the development server:

   ```bash
   python3.12 manage.py runserver
   ```

   You can also specify the port that it will run on like this:

   ```bash
   python3.12 manage.py runserver 0.0.0.0:{port}
   ```

10. The server should now be running and accessible at `http://127.0.0.1:8000/`.

## Extra tips

- Use automatic virtual environment managing software like [direnv](https://direnv.net).
- Use [black](https://github.com/psf/black) and [isort](https://github.com/pycqa/isort/) for formatting.
- Use pyright with django-stubs, here's an example pyrightconfig.json

```json
{
  "exclude": [ ".direnv", "__pycache__", "node_modules" ],
  "venvPath": "$HOME/.cache/pypoetry/virtualenvs",
  "venv": "buzzaar-core-cyE_URTw-py3.12",

  "reportTypeshedErrors": false,
  "reportMissingImports": true,
  "reportMissingTypeStubs": false,
  "reportIncompatibleVariableOverride": false,

  "executionEnvironments": [
    {
      "root": "./",
      "venv": "$HOME/.cache/pypoetry/virtualenvs/buzzaar-core-cyE_URTw-py3.12",
      "extraPaths": [
        "./buzzaar_core",
        "$HOME/.cache/pypoetry/virtualenvs/buzzaar-core-cyE_URTw-py3.12/lib/python3.12/site-packages"
      ]
    }
  ]
}
```
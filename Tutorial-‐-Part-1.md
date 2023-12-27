Let us create a new laravel project with the name banc. This will be our personal banking ussd for clients. Ensure you change the directory to where you keep your projects.

```bash
composer create-project laravel/laravel banc
```

Open the new application in the edit of your choice.

Change the following values in your .env

```.env
DB_CONNECTION=sqlite 
```

Lets install laravel-ussd package. Make sure you are in the same directory as your banc project and you are using the shell.
```bash
composer require sparors/laravel-ussd:3.x-dev
```
As now, You would need to manually edit the `/data/users.json` file to add new users. Here's how:

Method 1: Direct JSON File Editing
----------------------------------

1.  Navigate to your project directory and open `/data/users.json`
2.  The file structure looks like this:

json

```
{
    "admin": {
        "password": "$2y$10$...",
        "role": "admin"
    }
}
```

1.  To add a new user, you need to hash the password first. You can use PHP in shell:

bash

```
php -r "echo password_hash('your-password-here', PASSWORD_DEFAULT);"
```

1.  Then add the new user to the JSON:

json

```
{
    "admin": {
        "password": "$2y$10$...",
        "role": "admin"
    },
    "newuser": {
        "password": "$2y$10$[hashed-password-here]",
        "role": "user"
    }
}
```

Method 2: PHP Script for User Creation
--------------------------------------

Create a simple PHP script (`add_user.php`) to add users:

php

```
<?php
if ($argc < 3) {
    echo "Usage: php add_user.php <username> <password> [role]\n";
    exit(1);
}

$username = $argv[1];
$password = $argv[2];
$role = $argv[3] ?? 'user';

$users_file = 'data/users.json';
$users = file_exists($users_file) ? json_decode(file_get_contents($users_file), true) : [];

$users[$username] = [
    'password' => password_hash($password, PASSWORD_DEFAULT),
    'role' => $role
];

file_put_contents($users_file, json_encode($users, JSON_PRETTY_PRINT));
echo "User '$username' added successfully!\n";
?>
```

Then run:

bash

```
php add_user.php john mypassword123 user
```

Method 3: One-liner PHP Command
-------------------------------

bash

```
php -r "
\$users = json_decode(file_get_contents('data/users.json'), true);
\$users['newuser'] = ['password' => password_hash('newpassword', PASSWORD_DEFAULT), 'role' => 'user'];
file_put_contents('data/users.json', json_encode(\$users, JSON_PRETTY_PRINT));
echo 'User added!\n';
"
```

The simplest approach is Method 2 - creating the helper script that you can reuse whenever you need to add users.
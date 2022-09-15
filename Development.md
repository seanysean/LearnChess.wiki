<!--Coming soon? Remember to document how the member and puzzles/view folders are needed, and the config file.-->
Setting up this project is a bit of a nightmare so hopefully this helps. I won't help set up the server and MySql database, see if you can use XAMPP or MAMP if you need help like I do.
Once you have the project downloaded you will need to create two folders: `public_html/member/` & `public_html/puzzles/view`.
You will then need to navigate to `include/config.php` and set some variables:
```php
<?php
$devMode = true; // I honestly forget what this does
$databaseuser = 'root'; 
$databasepassword = '';
$database = 'learnchess'; // Make sure your created database matches these variables and good luck
```
Guess what, the pain continues because you have to manually add the sql changes every time the database structure changes because I don't know how to version control database structures. Speaking of that, head over to SQL Table Creation and *hope* it's up to date (it's not) https://github.com/seanysean/LearnChess/wiki/SQL-Table-Creation. Run it. You may find random errors like this that indicate that your version of the SQL database don't line up with mine. You can ask me for help with this if needed.
![image](https://user-images.githubusercontent.com/24863887/190460424-c0c1f593-e4b9-4a1a-8095-e114a09b8b2a.png)

If everything went well it should be running without errors for the most part. Let me know if you need help and if I have some time I'll see what I can do.

## Project: Docker

- This project involves us building and demonstrating our own docker compose configuration to deploy a container that uses both a web component and some sort of backend database component. Within the past few weeks, I worked in SEC-440 on a PHP/HTML server that uses redundant databases to perform lookups and add new entries, and I figured it would be fun to use that same application and containerize it! This is based on a modified version of a sample script given to us in SEC-440 that does a lookup on the 'pets' database with the 'cats' table, and I modified it to show the server it's running on, the backend database server it's using, as well as adding new entries to the database.
- Since these VMs that we are using for class are provisioned with very little resources and Elasticsearch needs at minimum 2gb of RAM to run, I am going to be using my own VMs - the instructions detailed below should remain the same. 
- Follow the setup commands listed in [this](https://github.com/squatchulator/Tech-Journal/wiki/Lab-02%3A-Docker) lab, all the way down to the Containerized Wordpress section.

### Build Configuration
- Create a new directory under your home directory. It can be named anything as long as you remember what it is. I just named mine server - it should have a directory structure similar to the following:

![image](https://github.com/squatchulator/Tech-Journal/assets/101014627/5a80419f-f1e9-4958-a947-46818a719a58)

- You should only need to edit these 4 files (docker-compose.yml, add_cat.php, birthday.php, and birthday.html) to get this project working. First, lets mess around with docker-compose.yml. Add the following to the file:
```
version: '3'

services:
  web:
    image: php:7.4-apache
    ports:
      - "8080:80"
    volumes:
      - ./php-files:/var/www/html

  php:
    build:
      context: .
      dockerfile: ./php-dockerfile
    volumes:
      - './php-files:/var/www/html'

  db:
    image: mariadb:latest
    environment:
      MYSQL_ROOT_PASSWORD: password
      MYSQL_DATABASE: pets
      MYSQL_USER: miles
      MYSQL_PASSWORD: password
    ports:
      - "3306:3306"
```
- This will spin up an Apache web server with PHP running using files located in the `./php-files` directory, and will temporarily store them in the `/var/www/html` directory where they would normally be. It also starts up a temporary database instance using the credentials you fill out here, and you can change the database name but since this is pet-related I recommend keeping it the same.
- All you'll need to add to the `php-dockerfile` file is:
```
FROM php:7.4-apache
RUN docker-php-ext-install mysqli
RUN docker-php-ext-enable mysqli
```
- Now, edit the `birthday.html` file and add the following:
```
<html>
<body>
  <form action="birthday.php" method="post">
    Currently running web interface on: (web server name here) </br>
    Look up your cat's birthday! </br>
    Cats Name: <input type="text" name="name"></br>
    <input type="Submit">
  </form>

  <form action="add_cat.php" method="post">
    Add a new cat:</br>
    Cat's Name: <input type="text" name="new_name"></br>
    Owner's Name: <input type="text" name="owner_name"></br>
    Cat's Birthday (YYYY-MM-DD): <input type="text" name="birthday"></br>
    <input type="Submit" value="Add Cat">
  </form>
</body>
</html>
```
- This will be our web interface. It will have 2 forms; one to perform a lookup in our pet database for cats matching the name the use enters in the web form, and the second form will allow the user to add a new entry to the cats table in our pets database.
- Now to edit the `birthday.php` file:
```
<?php
$username = "<your username here>";
$password = "<your user's password here>";
$database = "pets";

$name = $_POST['name'];

$mysqli=new mysqli('localhost', $username, $password, $database);

$query = "SELECT * from cats where name='".$name."'";
$result = $mysqli->query($query) or die($mysqli->error.__LINE__);

$hostnameQuery = "SELECT @@hostname";
$hostnameResult = $mysqli->query($hostnameQuery);
$hostnameRow = $hostnameResult->fetch_assoc();
$hosttname = $hostnameRow['@@hostname'];

if ($result->num_rows > 0) {
  while ($row=$result->fetch_assoc()) {
    echo "Database server currently in use: " . $hostname . "</br>";
    echo $row['name']."'s birthday is ".$row['birth']."</br>";
  }
}
else {
  echo 'NO RESULTS';'
}

?>
```
- This file is what the lookup part of our website will use. It's designed specifically to pass our name entry through as an SQL query and to return information in our table associated with that specific cat's name. 
- Finally, we need to edit our `add_cat.php` file:
```
<?php

$username = "<your username here>";
$password = "<your user's password here>";
$database = "pets";

$newName = $_POST['new_name'];
$newOwner= $_POST['new_owner'];
$newBirth= $_POST['new_birth'];

$mysqli = new mysqli('localhost', $username, $password, $database);
$query = "INSERT INTO cats (name, owner, birth) VALUES ('$newName', '$newOwner', '$newBirth')";

$mysqli->query($query) or die($mysqli->error.__LINE__);

$mysqli->close();

header("Location: birthday.html");
exit();
?>
```
- This one is what handles entering a new cat into the table. It takes 3 parameters, the name, owner, and birthday of the cat, and adds them as a new row in our cats table. Once it executes, the two lines at the bottom tell it to redirect back to the original `birthday.html` page. You should be able to perform a lookup right after adding it! 
- Now, it should be as easy as navigating to the directory your `docekr-compose.yml` file is located  and running `docker-compose up -d`. It will start your container, and at this point you should be able to visit `http://<your server ip>:8080/birthday.html` to view and use your website!
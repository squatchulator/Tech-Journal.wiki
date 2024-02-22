## Project: Docker

https://linuxiac.com/how-to-set-up-lamp-stack-with-docker-compose/

- This project involves us building and demonstrating our own docker compose configuration to deploy a container that uses both a web component and some sort of backend database component. I have worked often with Docker and more specifically, Elasticsearch with Docker - there is a script online by Github user Deviantony that pretty much deploys the whole stack, including Logstash, automatically using a compose file but I didn't want to just pull and run someone else's file. Instead, I found THIS guide online that shows you how to build it yourself.

- Since these VMs that we are using for class are provisioned with very little resources and Elasticsearch needs at minimum 2gb of RAM to run, I am going to be using my own VMs - the instructions detailed below should remain the same. 


- Follow the setup commands listed in [this](https://github.com/squatchulator/Tech-Journal/wiki/Lab-02%3A-Docker) lab, all the way down to the Containerized Wordpress section.
- Create a directory structure that looks similar to the following:

![image](https://github.com/squatchulator/Tech-Journal/assets/101014627/3d7aeeeb-946e-4c96-9491-27b898e4a13d)


- Add the following to the docker-compose.yml file:
```
version: '3.8'
services:
    php:
        build:
            dockerfile: php-dockerfile
        volumes:
            - './php-files:/var/www/html'
        depends_on:
            - mariadb
    nginx:
        image: nginx:latest
        ports:
            - 80:80
        links:
            - 'php'
        volumes:
            - './php-files:/var/www/html'
            - './nginx-conf:/etc/nginx/conf.d'
        depends_on:
            - php
    mariadb:
        image: mariadb:10.9
        environment:
            MYSQL_ROOT_PASSWORD: your_password
        volumes:
            - mysqldata:/var/lib/mysql
    phpmyadmin:
        image: phpmyadmin/phpmyadmin:latest
        ports:
            - 8080:80
        environment:
            PMA_HOST: mariadb
        depends_on:
            - mariadb
volumes:
  mysqldata:
```

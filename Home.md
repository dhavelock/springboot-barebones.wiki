Welcome to the springboot-barebones wiki!

Assumes a MySQL database with user: huser and password: hpassword

Run the following script to set up Database and Table:

`CREATE DATABASE BareBones;`

`USE BareBones`

`CREATE TABLE Hello (
id int NOT NULL,
content varchar(255) NULL,
PRIMARY KEY (id)
);`
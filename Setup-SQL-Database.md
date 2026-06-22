As mentioned on the [Running a server](Running-a-server) page, HISP consists of multiple parts; one of which is a SQL Database to store player information, 
 .. we would recommend using ``mariadb`` for this, however in theory Oracle SQL Server should also work;


# Installing mariadb
The following is instructions on how to install MariaDB, you can skip to configuration if you have already installed it or otherwise are already using mariadb for something else, 

## Linux

### Debian

you can install mariadb using apt-get;
``apt install mariadb-server``

## Windows
for windows, download MariaDB [from the MariaDB website](https://mariadb.org/download/?t=mariadb&p=mariadb&r=12.3.2&os=windows&cpu=x86_64&pkg=msi) and select the MSI installer

when installing make sure you enable the HediSQL client, this will make the configuration step a bit easier later; 


<img width="581" height="419" alt="image" src="https://github.com/user-attachments/assets/710f2133-77c6-4aff-b1bc-09ac1d228db3" />



after that, make sure 'Modify password for root user' is checked, and make sure you enter a password for the 'root' user .. that you will be able to remember,

take note of the ``TCP Port`` mentioned here, you might need it later when connecting to mariadb


<img width="569" height="418" alt="image" src="https://github.com/user-attachments/assets/fc83ae98-3f20-49ed-82de-e6d11c87af7b" />



once thats done it should be installed, 

# Configuring mariadb
Here is instructions on how to configure your mariadb databases so that HISP can connect to them,

## Command Line

TODO: write command line instructions

## HediSQL

open up HeidiSQL, and select the "New" button;

if you followed the steps earlier on installing, then the username should be ``root``, 
if the database is on the same computer your connecting from, you the default ``127.0.0.1`` hostname should be fine;

enter the port and the 'root password' you setup while installing;

it should look something like this;

<img width="726" height="508" alt="image" src="https://github.com/user-attachments/assets/d3b11c45-9fc3-48cf-a687-8505c1a8c673" />


click connect and it should connect you to your mariadb database;

the first thing you want to do for HISP is create 2 databases, one for the website, and for the game server and game site;
these can be called whatever you want, to create a database in HeidiSQL right click on the left-most listbox; 

then go Create New -> Database


<img width="473" height="722" alt="image" src="https://github.com/user-attachments/assets/ea6d5e60-5b28-4135-91c6-d79722e90705" />



first we will create the main website database, so call it something like hi1_main, and select "utf8mb4_unicode_ci" as the Collation;


<img width="410" height="305" alt="image" src="https://github.com/user-attachments/assets/b44c9a43-fa32-43de-b6b4-488fbe4b1b53" />


now go create another database, and this time for the game server & game site, call it something like "hi1_game" 


<img width="461" height="316" alt="image" src="https://github.com/user-attachments/assets/edaf39cf-7bbb-47b4-a15d-406a5854b8a2" />


if you did it right, you should now have the two database you created listed under the main server tab; in this case
"hi1_game" and "hi1_main" .. 

<img width="339" height="204" alt="image" src="https://github.com/user-attachments/assets/415c39fc-89e0-44cf-898f-1781359ca59c" />


after this is done, you want to also create a new user account for the HISP to use, and give it access to these databases, in HediSQL; you can do this by clicking the user manager button, which can be found in the quick shortcuts, its the two people icon;


<img width="153" height="121" alt="image" src="https://github.com/user-attachments/assets/e08c2035-0954-4737-a161-b54a46163666" />


this should open the user manager, which you then want to go Add -> User


<img width="515" height="442" alt="image" src="https://github.com/user-attachments/assets/599f5f12-c59a-413f-98ef-0e882111c0dc" />


then, set the username to something like 'horseisle', and then enter a password for it like so;

<img width="297" height="188" alt="image" src="https://github.com/user-attachments/assets/b406ba72-d929-4839-9d2f-253119e20ed8" />


under the privileges section, you want to click "add object" and then select your main database, (e.g 'hi1_main') like so 

<img width="340" height="415" alt="image" src="https://github.com/user-attachments/assets/29ca2769-2daf-47bb-9da5-dcf340c6f475" />


then do this again for the game server database (e.g 'hi1_game), once that's done;
select the checkbox next to hi1_main and hi1_game to grant all permissions to these databases for the horseisle user.

the privileges section should look like this if you do it right,

<img width="363" height="191" alt="image" src="https://github.com/user-attachments/assets/ca865712-0482-4067-8466-85cc832c10ab" />

after that click save and then close;

and you are done with database configuration; 

Continue to: 
 - Configuring Web Server


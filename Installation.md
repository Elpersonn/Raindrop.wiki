# Prerequisities
Docker
Docker-compose


# How to install Raindrop
1. Download a release package (if there is any) or clone this repository from the master branch
2. Put the entire repository into a single folder
## Configuration
docker-compose.yml:
Set `POSTGRES_PASSWORD` and all of the `DBPASS` to the same value.
You may also change the POSTGRES username and database but that will also require additional configuration which (for now) will not be covered in this guide.
Set `TOKEN` to the value of your discord token.
### **config.lua**
1. Change the value of `secret` to something long and random.
2. Change the value of `uplog` to the discord webhook link of your upload logging channel.
### **domains.lua**
Guide inside the file
### **apps/uploads.lua**
Replace the `https://elperson.pro/` with whatever your domain is.
### **apps/signup.lua**
Set the value of username on line 21 to whatever your gmail email is.
Set the value of password on line 22 to whatever your gmail password is.
**WARNING: To make the email system work you must first enable unsafe apps in your google account!**
### **apps/shorten.lua**
Replace any reference to `https://elperson.pro/s/` with your domain **REMEMBER TO ADD THE /s/**

***
After all configuration was completed you may now start building the containers
To do that simply open a terminal in the directory where you cloned Raindrop to and run `docker-compose up -d`
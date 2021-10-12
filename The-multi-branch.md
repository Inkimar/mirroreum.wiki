# branch 'multi'

# docker-compose.yml
```
version: '3.7'

volumes:
  data_sbdi:
  data_rstudio-home:

services:

  ide:
    image: ghcr.io/mskyttner/mirroreum
    ports:
      - "8787:8787"
    env_file: .Renviron
    environment: 
      - ROOT=true
      - USER=rstudio
      - PASSWORD=sbdi
    volumes:
      - data_sbdi:/root/.config/sbdi
      - data_rstudio-home:/home/rstudio
      - .Renviron:/home/rstudio/.Renviron:ro
      - ./login.html:/etc/rstudio/login.html:ro
      - ./rserver.conf:/etc/rstudio/rserver.conf
      - ./home/rstudio/accounts:/home/rstudio/accounts
      - ./home/rstudio/researchers:/home/rstudio/researchers
      - ./home/rstudio/skeleton:/home/rstudio/skeleton
    command: /init
```   
    
 1. docker-compose up
 2. http://nrm-shiny-esbase.nrm.se:8787/
 3. login , with credentials -> rstudio/sbdi

## the directory -> /home/ingierli/repos/mirroreum/home/rstudio 

```
rstudio@1c9e313dce41:~$ ll
total 40
drwxr-xr-x 7 rstudio rstudio 4096 Oct 12 14:01 ./
drwxr-xr-x 1 root    root    4096 Oct  4 09:58 ../
drwxrwxr-x 2 rstudio rstudio 4096 Oct 12 13:27 accounts/
-rw-r--r-- 1 rstudio rstudio  220 Feb 25  2020 .bash_logout
-rw-r--r-- 1 rstudio rstudio 3771 Feb 25  2020 .bashrc
drwxr-xr-x 3 rstudio rstudio 4096 Oct 12 13:56 .config/
drwxr-xr-x 3 rstudio rstudio 4096 Oct 12 13:56 .local/
-rw-r--r-- 1 rstudio rstudio  807 Feb 25  2020 .profile
-rw-rw-r-- 1    1002    1002    0 Oct 10 10:16 .Renviron
drwxr-xr-x 2 rstudio rstudio 4096 Oct 12 13:31 researchers/
drwxrwxr-x 2 rstudio rstudio 4096 Oct 10 10:16 skeleton/
-rw-r--r-- 1 rstudio rstudio    0 Oct 12 14:01 .sudo_as_admin_successful
``` 

# How to add users from RStudio
1.  Add researchers to the file researchers.csv, according to below pattern

```
Lastnames,Firstnames,Email
ingimar,erlingsson,ingimar.erlingsson@nrm.se
manash,shah,manash.shah@nrm.se

```

2. Rstudio -> RUN ->   setup-researchers-accounts.R 
The script creates 3 files  (a) user_add.sh, (b) user_del.sh och (c) credentials.csv

credentials.csv has the attributes from the researchers.csv-file AND 'login'&'pass'
```
"Lastnames","Firstnames","Email","Login","Pass"
"ingimar","erlingsson","ingimar.erlingsson@nrm.se","ingimar.erlingsson","T4sgTavH"
"manash","shah","manash.shah@nrm.se","manash.shah","5gyBgKsJ" 
```

3. Rstudio -> 'Run Script' user_add.sh
<- creates 2 accounts in the directory 'researchers'  ->  ingimar.erlingsson AND manash.shah

4. controlling the users, login to domain:8787 

# The users cannot login again after 'docker-compose down' 
- The users cannot login again after the following command is run 'docker-compose down' 
- The Accounts are still there, but the /etc/passwd has been replaced by a new /etc/passwd
 
************
## Fixing the problem with 'docker-compose down' 
 Migrate

 
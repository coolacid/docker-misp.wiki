How I (coolacid) got Let's Encrypt Certs into docker-misp.

Note 1: This instance is directly accessible to the internet, and only running MISP.
Note 2: I'll also be using HTTP-01 challenge verification.
Note 3: This is a work in progress
Note 4: $MISPDIR is the directory you have the docker-compose.yaml file in

Step 1: 
Add a volume mount to the misp instance which connects to a .well-known directory - IE:
`- "$MISPDIR/.well-known:/var/www/MISP/app/webroot/.well-known"`

Step 2: 
Install Certbot

Step 3: 
Run cert bot: `sudo certbot certonly --webroot`

Answer the questions, your webroot is the parent directory where you put $MISPDIR above

Step 4: 
Create file links (MUST NOT BE SymLinks!) in `$MISPDIR/ssl` similar to the files in `/etc/letsencrypt/live/$HOSTNAME`

Step 5:
Add the following line to `/etc/letsencrypt/cli.ini`
`deploy-hook = docker restart docker-misp_misp_1`

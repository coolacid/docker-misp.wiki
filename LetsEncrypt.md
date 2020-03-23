Getting Let's Encrypt SSL Certs working (Work in progress)

 - Note 1: This instance is directly accessible to the internet, and only running MISP. 
   
 - Note 2: I'll also be using HTTP-01 challenge verification. 

 - Note 3: $MISPDIR is the directory you have the docker-compose.yaml file in

**Step 1:** 

Add a volume mount to the MISP instance which connects to a `.well-known` directory:

`- "$MISPDIR/.well-known:/var/www/MISP/app/webroot/.well-known"`

**Step 2:** 

Install certbot

**Step 3:** 

Run certbot: `sudo certbot certonly --webroot`

Answer the questions, your webroot is $MISPDIR, not the `.well-known` directory

**Step 4:** 

Create file links in `$MISPDIR/ssl` similar to the files in `/etc/letsencrypt/live/$HOSTNAME` to the certificate files. Use the `fullchain1.pem` file with nginx

 - These must **not** be Symlinks as they will not link correctly inside the container
 - `ln -f /etc/letsencrypt/archive/$HOSTNAME/fullchain1.pem cert.pem`
 - `ln -f /etc/letsencrypt/archive/$HOSTNAME/privkey1.pem key.pem`

**Step 5:**

Add the following line to `/etc/letsencrypt/cli.ini` to restart the container on certificate updates
`deploy-hook = docker exec docker-misp_misp_1 /usr/sbin/nginx -s reload`

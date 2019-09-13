### Server: Ubuntu
### Web-server : Nginx
### Language: React-Js

B1: Install nginx, git, npm, node js
B2: Build project react -> build folder ./build
        -> npm run-script build
B3: Config file /etc/nginx/sites-available/default
        -> 
server {
   listen 80 default_server;
   root /var/www/[Your repo name]/build;
   server_name localhost;
   index index.html index.htm;
   error_page 404 /;
   location / {
   }
}
B4: Run nginx: sudo systemctl start nginx
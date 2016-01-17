## Ubuntu 14.04LTS with pm2

Install [Node v4+](http://nodejs.org/)  

Clone/ Download this project into `/opt/retrato-de-la-desigualdad`  
```bash
cd /opt/retrato-de-la-desigualdad
npm i --production
```

Create `config.json` and `data.json` and edit them with your settings.  

Install pm2 package:
```bash
npm i -g pm2
```
Create file `/opt/pm2-apps.json` with:
```json
{
  "apps" : [{
    "name"        : "retrato-de-la-desigualdad",
    "script"      : "bin/www",
    "watch"       : true,
    "merge_logs"  : true,
    "cwd"         : "/opt/retrato-de-la-desigualdad/",
    "env": {
        "NODE_PATH": "/opt/retrato-de-la-desigualdad/",
        "PORT": "3000",
        "DEBUG": "retrato-de-la-desigualdad:*"
    }
  }]
}
```
Start the server by running:
```bash
pm2 start /opt/pm2-apps.json
```

Once you see that is working fine, add the service to the SO:
```bash
pm2 startup ubuntu
```

* Check status with `pm2 monit retrato-de-la-desigualdad`
* Complete info with `pm2 info retrato-de-la-desigualdad`
* Restart the service with `pm2 restart retrato-de-la-desigualdad`

[More info of PM2](https://github.com/Unitech/pm2)

### Configure NGINX

```bash
sudo apt-get update
sudo apt-get install nginx
sudo vim /etc/nginx/sites-available/default
```

Replace the content with:
```bash
server {
    listen 80;

    # you can avoid the following line if you have no domain yet
    server_name your_host;

    location / {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }

    location ~ ^/(images/|img/|javascript/|js/|css/|stylesheets/|flash/|media/|static/|robots.txt|humans.txt|favicon.ico) {
          root /opt/retrato-de-la-desigualdad/public;
          access_log off;
          expires max;
    }
}
```

And restart NGNIX
```bash
sudo service nginx restart
```
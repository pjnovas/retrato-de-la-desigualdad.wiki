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

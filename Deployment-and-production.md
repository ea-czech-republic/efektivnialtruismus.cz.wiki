# Deployment
We have a deployment with following stack. 

## Gunicorn
Wagtail (basically `django` application) is ran by `gunicorn`. This script is invoked by script [gunicorn-start.sh](https://github.com/ea-czech-republic/efektivnialtruismus.cz/blob/master/bin/gunicorn-start.sh). If you run it from command line,
you probably need to run it with `sudo` as a different user, e.g. `sudo -E -u webdata bash bin/gunicorn-start.sh beta`. You will need to have appropriate variables exported and python environment activated, so a workflow may look like this:

```
set -a
source bin/beta-env.sh
source .venv/bin/activate
sudo -E -u webdata bash bin/gunicorn-start.sh beta
set +a 
```

## nginx
The `gunicorn` process ran by the above creates a socket in `run/beta-gunicorn.socket`. Now we need a web server to serve it. For that we use nginx. Config used can be found in backups as `production-efektivni-altruismus` and it is not here for security reasons.

## systemd
The gunicorn script is ran and appropriate nginx server part is enabled by a systemd unit. It can be again found in a backup script `ea-cz-gunicorn@.service`. It can be ran e.g. by:

```
systemctl start ea-cz-gunicorn@beta.service
```

# DNS records
Our domain and DNS records are on wedos.cz under Daniel Hnyk's account. 

# Hosting details
We are currently hosted on Daniel Hnyk's Raspberry pi home server. It is lightweight Archlinux ARM. 

# Backups
Data are backed up to google drive disk and the folder with backups can be shared by e.g. this:

```
gdrive --service-account eacr-gdrive-creds.json share --type user --email "daniel.hnyk@efektivni-altruismus.cz" --role writer 0BwgpG_Gt2nWnTG4zQ1NlYnI2VTA
```

only those with the credentials `json` file (currently only me, Daniel Hnyk) can manage sharing and download data.
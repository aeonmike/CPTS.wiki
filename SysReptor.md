## Install Sysreptor
[Install](https://docs.sysreptor.com/setup/installation/) SysReptor
Import all HTB Designs:

```
cd sysreptor/deploy
url="https://docs.sysreptor.com/assets/htb-designs.tar.gz"
curl -s "$url" | docker compose exec --no-TTY app python3 manage.py importdemodata --type=design
```
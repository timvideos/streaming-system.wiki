## Get the required packages
```bash
sudo apt-get update
sudo apt-get install postgresql python-pip python-setuptools gunicorn nginx
```

## Add the users needed to run the website

```bash
sudo addgroup --system website
sudo addgroup --system website-run
sudo adduser --ingroup website --shell /bin/bash --disabled-password --disabled-login --system website
sudo adduser --ingroup website-run --shell /bin/bash --disabled-password --disabled-login --system website-run
sudo addgroup website website-run
```

Add yourself to the website groups
```bash
sudo addgroup ubuntu website-run
sudo addgroup ubuntu website
```

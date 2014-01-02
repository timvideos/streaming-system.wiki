## Get the required packages
```bash
ubuntu@ip-172-31-15-152:~$ sudo apt-get update
ubuntu@ip-172-31-15-152:~$ sudo apt-get install postgresql python-pip python-setuptools gunicorn nginx
```

## Add the users needed to run the website

```bash
ubuntu@ip-172-31-15-152:~$ sudo addgroup --system website
ubuntu@ip-172-31-15-152:~$ sudo addgroup --system website-run
ubuntu@ip-172-31-15-152:~$ sudo adduser --ingroup website --shell /bin/bash --disabled-password --disabled-login --system website
ubuntu@ip-172-31-15-152:~$ sudo adduser --ingroup website-run --shell /bin/bash --disabled-password --disabled-login --system website-run
ubuntu@ip-172-31-15-152:~$ sudo addgroup website website-run
```

```bash
ubuntu@ip-172-31-15-152:~$ sudo addgroup ubuntu website-run
ubuntu@ip-172-31-15-152:~$ sudo addgroup ubuntu website
```

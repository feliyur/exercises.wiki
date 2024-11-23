### SSL Certificate

One free option is [Let's Encrypt](https://www.arubacloud.com/tutorial/how-to-secure-apache-with-lets-encrypt-on-ubuntu-18-04.aspx). 

#### Renewing 

```
sudo certbot renew
```

See [here](https://docs.digitalocean.com/support/how-can-i-renew-lets-encrypt-certificates/)

### Self-Hosted WebDAV via Docker
https://hub.docker.com/r/bytemark/webdav/



### Mediawiki


#### Running a docker instance
Docs: https://hub.docker.com/_/mediawiki/

Getting an instance up

`$ docker run --name some-mediawiki -p 8080:80 -d mediawiki`

Open `http://localhost:8080` and proceed with setup. Choose SQLite for database if not running a database separately. At the end of the process download the `LocalSettings.php` file and `docker cp` it into the container working dir (where index.php resides). 

Might need to add to the end of `LocalSettings.php`:
```
$wgUrlProtocols[] = "file://";
```
To this end chown it furst to `root:root` to make it editable (as well as `apt-get update` the system and `apt-get install vim`).

#### Authentication, retrieving and adding content

Get a login token, token returned in `query.tokens.logintoken` field.
```
curl -X POST -c cookies.txt -d "action=query&meta=tokens&type=login&format=json&lgname=Username&lgpassword=UserPassword"   https://<mediawiki address>/api.php
```
| Action | Command | 
| --- | --- |
| Get raw page content (markdown) | `curl -X GET "https://<my wiki url>/index.php?title=<page title>&action=raw"` |






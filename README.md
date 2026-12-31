# Docker practice 04

This site uses NGINX on Ubuntu. The browser checks /health before showing the online indicator.

## Run locally

From the directory containing the Dockerfile, run:

```sh
docker build -t web-lab:04 .
docker run -d --name web04 -p 127.0.0.1:8080:80 web-lab:04
docker exec web04 nginx -t
curl -i http://127.0.0.1:8080/health
```

Open http://127.0.0.1:8080/ and check the page. An unknown path such as /missing should return 404.

The Dockerfile copies index.html to /srv/www and installs mysite.conf in /etc/nginx/conf.d. NGINX runs in the foreground as the entrypoint. To remove the container, run `docker rm -f web04`.

## Verification

The GitHub Actions workflow builds and starts the container, checks the entrypoint and configuration, compares the HTTP response with index.html, tests the routes and records a browser screenshot.

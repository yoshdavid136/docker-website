# Docker website

A static page served by nginx from a container I built, for a software engineering lab.

![The page served from the container](docs/screenshot.webp)

```bash
docker build -t container-corner .
docker run -p 8080:80 container-corner
```

Open <http://localhost:8080>.

## How it works

The `Dockerfile` starts from the small `nginx:alpine` image and copies `index.html` into the folder nginx serves. To ship a change, edit the page, rebuild the image and start a new container.

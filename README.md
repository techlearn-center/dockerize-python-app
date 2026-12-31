# Dockerize a Python App

My solution to the TechLearn Center Docker challenge: packaging a Flask API in a small, secure container and running it with Redis.

**What I wrote:** the [`Dockerfile`](Dockerfile), [`docker-compose.yml`](docker-compose.yml) and [`.dockerignore`](.dockerignore).
**What TechLearn Center provided:** the API in [`src/app.py`](src/app.py), the grading scripts and the [challenge instructions](CHALLENGE.md).

## What the solution does

- **Multi-stage build:** dependencies are installed in one stage, and only the results are copied to the final image.
- **Non-root user:** the app runs as `appuser`, which limits the damage if it's compromised.
- **Health check:** Docker regularly calls `/health` to check that the app is responding.
- **Production server:** the image runs Gunicorn. Compose switches to Flask's development server so code changes reload.
- **Private Redis:** only the API can reach Redis, because its port isn't published.
- **Small build context:** `.dockerignore` keeps everything out of the build except the code and requirements.

## Run it

You need Docker with Compose.

```bash
git clone https://github.com/ArhinStein/dockerize-python-app.git
cd dockerize-python-app
docker compose up --build
```

Then try the API:

```bash
curl http://localhost:5000/health
curl http://localhost:5000/api/greeting/Ama
curl http://localhost:5000/api/counter
```

The counter goes up with each request, and Redis keeps the count when the containers restart.

The Compose file turns on debug mode, so use it only on your own computer. To run the production image without Redis:

```bash
docker build -t docker-challenge .
docker run --rm -p 127.0.0.1:5000:5000 docker-challenge
```

## Check the solution

`python run.py` runs the course's 10 checks. They cover the build, image size (under 200 MB), non-root user, health check and a running container.

Running the tests on any machine can be hard to configure consistently and may produce noisy test results, so it’s a good idea to package the performance tool into a [container](https://www.docker.com/resources/what-container). There are different containerization options, but we’ve gone with [Docker](https://www.docker.com/). 

We provide a Docker image for each k-NN service. The Dockerfiles can be found at `docker/<service>/Dockerfile`. Each image comes with an accompanying docker-compose.yml at docker/<service>/docker-compose.yml. To customize the docker compose settings, we provide an `.env` file at `docker/<service>/docker-compose.env` and to customize the performance tool, there is an `.env` file at `docker/<service>/container.env`. 

The entire Docker setup looks something like:

[[/images/docker.png|ALT TEXT]]


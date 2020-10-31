To run this project from within a docker container we provided a Dockerfile to build all resources into an image which can be run independently.

We advise to use docker-compose or perhaps docker-stack to keep make the adaptations easy. Also the Docker image can be built without the datatables editor and be mounted later at runtime in order to prevent distribution of licensed files.

To create the docker image of ISSM project it is necessary to execute the following command in the `docker` folder: `make clean && make build`

## Docker Compose

We recommend the use of docker-compose, so ISSM will remain easy to configure. There are two docker-compose files. Before ISSM can be started via docker-compose it is necessary to build the ISSM docker image. The corresponding commands can be found in the point above. 

### Development
One file is intended for further development, since here the `app*  directory is mounted directly from the host into the docker container. Also the interfaces, like WebDAV, can be reached under a different port. For more details please read our development. The development environment can be started via `docker-compose up -d -f docker-compose_dev.yml`.

### Productive
The other file is intended for productive use and allows the application to be made available in a closed form. It is recommended to secure the application with a proxy using an SSL certificate. The productive environment can be started via `docker-compose up -d -f docker-compose_prod.yml`.
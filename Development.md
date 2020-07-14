# Setup

In order to develop on this project it is advised to use a Docker environemnt, because this project uses a library which does not work yet on Windows. (uwsgi)

Having Docker installed, you can run ISSM following these steps:
* Run cmd/sh and change your working directory into the cloned repository
* Run `docker build -t issm .` => This will build the image, name it 'issm' and doesn't assign a version tag
* After completion, make sure that the issm image is available with `docker images` (should be on the top)

Now there are 2 possibilities how to run the image, either on command line with `docker run [...]` or with docker-compose.
If you prefer `docker run` then adapt the settings from the docker-compose file displayed below.

## Docker Compose Setup

If you are using docker-compose you need to place a docker-compose.yml file in the **parent directory of the cloned ISSM github repository**.
For now, name the file `docker-compose_issm_dev.yml`, since it might not be the only docker-compose file in that directory and we want to develop, not build the sources for deployment.

Then copy the following content into the docker-compose_issm_dev.yml file:
```
version: "3"

services:
  issm:
    image: issm:latest
    restart: "always"
    container_name: issm
    working_dir: /issm
    entrypoint: ""
    #command: /bin/sh -c "ls -la /issm && ls -la /issm/app"
    command: /bin/sh -c "./manage.py init_db && ./manage.py runserver --host=0.0.0.0" #for testing
    ports:
      - "8080:80"
      - "5000:5000"
    volumes:
        # mounted project for development purposes
      - ./image-segmentation-study-manager/app:/issm/app
      - ./image-segmentation-study-manager/docker/local_settings.py:/issm/app/local_settings.py # see Dockerfile, the file is per default copied, but we override the app dir for development
      - ./image-segmentation-study-manager/manage.py:/issm/manage.py
      # mount data (database & images) to outside of container
      - ./data:/data
    environment:
      - DEBUG=1
      - SECRET_KEY="changeme"
      - ADMINS=admin@issm.org  # Seems to not be used anyway from local_settings.py
      #  Flask-User Settings
      - APP_NAME=issm
      - EMAIL_SENDER_NAME=Anonymous
      - EMAIL_SENDER_EMAIL=no-one@anonymous.org
      #  Flask-Mail Settings
      - MAIL_SERVER=""
      - MAIL_PORT=587
      - MAIL_USE_SSL=0
      - MAIL_USE_TLS=1
      - MAIL_USERNAME=""
      - MAIL_PASSWORD=""
      #  Sendgrid Settings
      - SENDGRID_API_KEY=""
```
## Hot Reload

You will notice that we are mounting the directory _image-segmentation-study-manager_ from our current directory into the container. Assuming you didn't rename the cloned issm github repository you do not have to change this. Mounting parts of the github repository is necessary to make changes to the code immediately effective for your deployed instance of ISSM.

Also we are mounting the local directory `./data` into the container folder `/data`. This means we can directly see the project folders as well as the database file in our host system, in case we want to debug something on those files.

## Run ISSM

Now that we have our docker-compose file, we can run a cmd/sh again and change the working directory to the parent directory of the cloned ISSM github directory. Here we can run the following command to start ISSM:

`docker-compose -f docker-compose_issm_dev.yml up -d`

And to stop ISSM:

`docker-compose -f docker-compose_issm_dev.yml down`
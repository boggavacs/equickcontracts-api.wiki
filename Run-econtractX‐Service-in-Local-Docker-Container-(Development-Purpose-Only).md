### Run econtractX-Service in Local Docker Container (Development Purpose Only)
### Assumptions:

Docker and Docker Desktop (optional) are already installed and running on your local machine.

### Application Setup:

* Update **docker-compose.yml** : Ensure that your docker-compose.yml file contains the correct configuration values for your application. (Default configurations are already present in the file. If needed, add any additional configurations specific to your application's requirements.)

* **Apply the Configuration Changes**
After updating the docker-compose.yml file with the required configurations, run one of the following commands to start the service.

* ### Start Docker Containers:

> > If you have a single docker-compose.yml file
> > Run the following command to start the service in detached mode (background):

> > ### docker-compose up -d


> > If you have multiple docker-compose files and need to specify one
> > Use the -f flag to specify the specific version of the docker-compose file you wish to use:

> > ### docker-compose -f docker-compose-yourversion.yml up -d

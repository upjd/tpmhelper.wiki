---

---
—————————————————————————————————————————
![Infrastructure for EMM 1](https://github.com/upjd/tpmhelper/assets/16164243/a1d6ff59-c2f9-4648-adf5-12205b320284)

The accompanying software architecture diagram provides a overview of the system's foundational components. Based on the diagram, this document outlines steps and considerations for deploying the infrastructure. The following tasks are addressed in the subsequent sections:

✅  All installation files based on Docker
		all necessary environment files such as Docker Compose file, etc. for installation

✅  PostgreSQL Backup file
		Initialized database regarding Schema, Table, Record ( by PGAdmin )

✅  Application Installation and Configuration
		Software Installation 、Maintenance and Upgrades

**Note:*<mark style="background: #BBFABBA6;"></mark>* <mark style="background: #BBFABBA6;">All Linux commands and operations in this document are specific to Ubuntu 20.04 LTS.</mark>
# 1.Dockers Installation and Configuration

 ***Reference Links for docker Installation***: 
[Install Docker Engine on Debian]([Install Docker Engine on Debian | Docker Docs](https://docs.docker.com/engine/install/debian/))
[Install the Compose plugin | Docker Docs](https://docs.docker.com/compose/install/linux/)
## 1.1 Docker Installation
Prerequisites : Docker Community Edition(docker-ce) & Docker Compose(docker-compose) 
+ **step 1 : Set up Docker‘s apt repository**
~~~ bash
# Add Docker's official GPG key
sudo apt-get update
sudo apt-get install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

# Add the repository to Apt sources
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/debian \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get update
~~~
+ **step 2 : Install the latest version**
~~~ bash
sudo apt-get install docker-ce 
~~~
+ **step 3 : verify & ensure docker is running**
~~~ bash
# Verify the Installation is successful
sudo docker -v

# Migrate docker storage lib(if necessary)
# the default lib is located at /var/lib, which is part of OS Filesystem like ubuntu--vg-ubuntu-lv. if we have a custom location like /mnt, Please follow
sudo df -h
sudo mkdir -p /mnt/docker/data/
sudo chmod -R 750 /mnt/docker/data
sudo mkdir -p /mnt/docker/instance/  # for docker-compose
sudo ln -s /mnt/docker/data /var/lib/docker

# Modify kernel parameters
modprobe br_netfilter
vim /etc/sysctl.d/docker.conf 
	net.ipv4.ip_forward = 1
sysctl -p /etc/sysctl.d/docker.conf 

# Start and Enable Docker Service
systemctl start docker && systemctl enable docker 
~~~
+ **step 4 : install docker-compose**
	In step 2 , the Docker Compose plugin is installed by default. However, to ensure a smooth deployment process, we will manually install <mark style="background: #FFB86CA6;">a standalone version of docker-compose</mark>

|            |       v1       |       v2       |
| :--------: | :------------: | :------------: |
| standalone | docker-compose | docker-compose |
|   plugin   |       /        | docker compose |
~~~ bash
# Download docker-compose
wget https://github.com/docker/compose/releases/download/v2.24.6/docker-compose-linux-x86_64 -P /usr/local/bin/

# Making `docker-compose available as a command.
sudo chmod +x /usr/local/bin/docker-compose-linux-x86_64
ln -s /usr/local/bin/docker-compose-linux-x86_64 /usr/bin/docker-compose
docker-compose --version
~~~

## 1.2 Portainer Installation
   Portainer is an open-source lightweight management tool designed to <mark style="background: #FFB86CA6;">simplify the deployment and management of Docker containers</mark>. It provides a graphical interface that enables users to manage their Docker instances, images, networks, and volumes without the need for complex command-line operations.
+ **step 1 : Establish unique lib for each docker compose file**
~~~ bash
sudo mkdir -p /mnt/docker/instance/portainer
~~~
+ **step 2 : Run docker-compose.yml**
~~~yaml
version: "3"
services:
  portainer:
    image: portainer/portainer:latest
    container_name: portainer
    ports:
      - "9000:9000"
    volumes:
      - ./portainer-data:/data
      - ./portainer-config:/var/run/docker.sock
~~~

~~~ bash
/mnt/docker/instance/portainer# docker-compose up -d
~~~
+ **step 3 : initial password**                                                                                                                      Open your web browser and navigate to the Portainer URL, typically `http://<ServerIp>:9000`             Set an initial password
![1719905695081](https://github.com/upjd/tpmhelper/assets/16164243/c8fe373b-df41-4ad5-ac44-79c244dd3d26)


# 2.Database Installation and Configuration
 ***Reference Links for docker Images: 
[Explore Docker's Container Image Repository | Docker Hub](https://hub.docker.com/search?image_filter=official&operating_system=linux)

Before starting services via docker compose  
~~~ bash
# check docker status | active(running)
systemctl status docker

# check network port usage 
netstat -tunl
~~~

## 2.1 Installing InfluxDB
+ **step 1 : Establish unique lib for each docker compose file**
~~~ bash
sudo mkdir -p /mnt/docker/instance/influxdb
~~~
+ **step 2 : Run docker-compose.yml**
	Utilize an<mark style="background: #FFB86CA6;"> .env</mark> file to define and assign values for environment variables that will be referenced in the <mark style="background: #FFB86CA6;">docker-compose.yml</mark> file.
	<mark style="background: #FF5582A6;">PASSWORD should be added manually, and be advised that a simple password may result in startup errors due to insufficient complexity</mark>.
~~~ plaintext
INFLUXDB_USERNAME=iad
INFLUXDB_PASSWORD=<PASSWORD>
INFLUXDB_ORG=xxxORG
INFLUXDB_BUCKET=xxxbucket
INFLUXDB_ADMIN_TOKEN=xxxxx

GRAFANA_USERNAME=iad
GRAFANA_PASSWORD=<PASSWORD>
~~~

~~~yaml
version: '3' 
services: 
  influxdb: 
    image: influxdb:latest
    container_name: emm-influxdb 
	restart: always 
	ports: 
	  - "8086:8086" 
	environment: 
	  - DOCKER_INFLUXDB_INIT_MODE: "setup" 
      - DOCKER_INFLUXDB_INIT_USERNAME=${INFLUXDB_USERNAME}
      - DOCKER_INFLUXDB_INIT_PASSWORD=${INFLUXDB_PASSWORD}
      - DOCKER_INFLUXDB_INIT_ORG=${INFLUXDB_ORG}
      - DOCKER_INFLUXDB_INIT_BUCKET=${INFLUXDB_BUCKET}
      - DOCKER_INFLUXDB_INIT_ADMIN_TOKEN=${INFLUXDB_ADMIN_TOKEN}
	volumes: 
	  - "./influxdb-data:/var/lib/influxdb2" 
	  - "./influxdb-config:/etc/influxdb2/influxdb"
	  
  grafana:
    image: grafana/grafana:latest
	container_name: emm-grafana 
	ports:
	  - '3000:3000'
    volumes:
      - "./grafana-storage:/var/lib/grafana"
      - "./grafana-provisioning/povisioning:/etc/grafana/provisioning"
    depends_on:
      - influxdb
    environment:
      - GF_SECURITY_ADMIN_USER=${GRAFANA_USERNAME}
      - GF_SECURITY_ADMIN_PASSWORD=${GRAFANA_PASSWORD}
      - DOCKER_INFLUXDB_INIT_ORG=${INFLUXDB_ORG}
      - DOCKER_INFLUXDB_INIT_BUCKET=${INFLUXDB_BUCKET}
      - DOCKER_INFLUXDB_INIT_ADMIN_TOKEN=${INFLUXDB_ADMIN_TOKEN}
~~~

~~~ bash
/mnt/docker/instance/influxdb# docker-compose up -d

# command | login portainer
docker ps -a # show docker status
docker logs <CONTAINER ID> # show logs
~~~
## 2.2 Installing PostgreSQL
+ **step 1 : Establish unique lib for each docker compose file**
~~~ bash
sudo mkdir -p /mnt/docker/instance/postgresql
~~~
+ **step 2 : Run docker-compose.yml**
	<mark style="background: #FF5582A6;">PASSWORD should be added manually, and be advised that a simple password may result in startup errors due to insufficient complexity</mark>.
~~~yaml
version: '3' 
services: 
  postgres: 
    image: postgres:13.0
    container_name: emm-postgres
	restart: always 
	ports: 
	  - "5432:5432" 
    healthcheck:
      test: pg_isready -U postgres
      interval: 15s
    environment:
      # NOTE: Set POSTGRES_USER, POSTGRES_PASSWORD POSTGRES_DB for connecting
      # to the postgres as super user
      - "POSTGRES_USER=postgres"
      - "POSTGRES_PASSWORD=<PASSWORD>"
      - "POSTGRES_DB=postgres"
    volumes:
      - ./pg-data:/var/lib/postgresql/data/ 
~~~

~~~ bash
/mnt/docker/instance/postgresql# docker-compose up -d

# command | login portainer
docker ps -a # show docker status
docker logs <CONTAINER ID> # show logs
~~~

# 3.PostgreSQL Backup
## 3.1 Installing PGAdmin
+ **step 1 : Establish unique lib for each docker compose file**
~~~ bash
sudo mkdir -p /mnt/docker/instance/pgadmin
~~~
+ **step 2 : Run docker-compose.yml**
	<mark style="background: #FF5582A6;">PASSWORD should be added manually, and be advised that a simple password may result in startup errors due to insufficient complexity</mark>.
~~~ yaml
version: '3.9'
services:
  # pgAdmin 4 service
  pgadmin:
    image: dpage/pgadmin4:latest
    container_name: emm-pgadmin
    environment:
      # Default email for pgAdmin 4
      PGADMIN_DEFAULT_EMAIL: qzhang17@rockwellautomation.com
      # Password for pgAdmin 4
      PGADMIN_DEFAULT_PASSWORD: <PASSWORD>
    ports:
      # Map host port 5050 to container port 80
      - "5050:80"
    volumes:
      # Mount a volume to persist pgAdmin 4 data
      - ./pgadmin_data:/var/lib/pgadmin
    restart: always
~~~

~~~ bash
/mnt/docker/instance/pgadmin# mkdir pgadmin_data
/mnt/docker/instance/pgadmin# chmod 755 pgadmin_data
/mnt/docker/instance/pgadmin# docker-compose up -d

# command | login portainer
docker ps -a # show docker status
docker logs <CONTAINER ID> # show logs
~~~
+ **step 3 : Connect to PostgreSQL**
	Open your web browser and navigate to the pgAdmin URL, typically `http://<ServerIp>:5050`           At the login screen, enter the username and password that are specified in the `docker-compose.yml` file for the PostgreSQL service. 

![1719907397617](https://github.com/upjd/tpmhelper/assets/16164243/88645751-6e18-4ae9-a897-6a03846cde67)

Click "Add New Server" , Fill in the 'Connection' tab with the details in <mark style="background: #FFB86CA6;">docker-compose.yml</mark> file.
![1719908363388](https://github.com/upjd/tpmhelper/assets/16164243/aab6ca94-8b69-474b-81a1-65e2e2d468e6)

![1719908529115](https://github.com/upjd/tpmhelper/assets/16164243/9dfd925a-4887-409d-a5e1-f9a82ec623f9)

## 3.2 Backup Using PGAdmin
   Create a new database named <mark style="background: #FFB86CA6;">”rak_emmdb_2024“</mark>.
![1719910640659](https://github.com/upjd/tpmhelper/assets/16164243/d71a1ca5-2450-4e47-a88d-8edb276e24f3)

	Once the database is created, right-click on the <mark style="background: #FFB86CA6;">newly created database </mark>and select 'Restore...'.
	In the "Restore" dialog, select Click on the 'Filename' field to open the file selection dialog.
	Browse to the location where your backup file '<mark style="background: #FFB86CA6;">rak_emmdb_20240702.backup' was sent as an email attachment</mark>, you will need to first save it to a location on your computer.
	Review the restore options, ensuring that the 'Clean before restore' checkbox is selected. 
    Finally, Click 'Restore' to begin the process of importing the backup file into the selected database.!
![1719910991060](https://github.com/upjd/tpmhelper/assets/16164243/75e82923-be2e-462c-8476-53a0c19dbc69)

# 4. Application Installation and Configuration
	![1719915725956](https://github.com/upjd/tpmhelper/assets/16164243/32abf432-a3cb-4263-a9dc-c895dc656def)		
	After extracting <mark style="background: #FFB86CA6;">the zip file was sent as an email attachment</mark>, The `builder` section contains the Dockerfiles that define the configuration and dependencies for each image。
	


The Dockerfiles for the three services in this path are all standalone. To build each one, navigate to the respective 'builder' directory and execute the following command:
~~~bash
docker build -t <myimages>:v1 .
~~~
**Note:**
<mark style="background: #BBFABBA6;"> The space and the period at the end of command are essential and should not be omitted.</mark>
<mark style="background: #BBFABBA6;"> Replace myimages with the desired name in docker-compose.yml .</mark>
## 4.1 Rockiihub
### 4.1.1 Installation
<mark style="background: #FF5582A6;">Please ensure that the image names:tag in the docker-compose.yml match those specified in the docker build command.</mark>
~~~yaml
services:
  rockiihub:
    image: rockiihub:v1
    container_name: rockiihub-iad
    ports:
      - 1881:1881
    environment:
      TZ: Asia/Shanghai
    volumes:
      - ./RHUB/server/_appdata:/usr/src/app/RHUB/server/_appdata
      - ./RHUB/server/_db:/usr/src/app/RHub/server/_db
      - ./RHUB/server/_images:/usr/src/app/RHUB/server/_images
      - ./RHUB/server/_pkg:/usr/src/app/RHUB/server/_pkg
      - ./RHUB/client/main.js:/usr/src/app/RHUB/client/dist/main.js
      - ./RHUB/server/main.js:/usr/src/app/RHUB/server/main.js
~~~

~~~bash
/mnt/docker/instance/emm/rockiihub/RHUB# docker-compose up -d
~~~

## 4.2 RockiiEMM
Rockii EMM, built upon an Innovation Application Framework, is a comprehensive solution for <mark style="background: #FFB86CA6;">managing energy resources efficiently. cost savings, improved efficiency, and sustainability</mark>.
### 4.2.1 Installation
<mark style="background: #FF5582A6;">Please ensure that the image names:tag in the docker-compose.yml match those specified in the docker build command.</mark>
~~~yaml
version: '3.9'
services:
  rockiiapp:
    image: 'iemm:v1'
    container_name: iemm
    ports:
      - '3000:3000'
    environment:
      TZ: Asia/Shanghai
    command: sh -c "npx prisma generate;yarn start"
    volumes:
      - ./.env:/RockiiEMM/.env
      - ./uploads/:/RockiiEMM/uploads/
      - ./src:/RockiiEMM/src/
      - ./www:/RockiiEMM/www/
      - ./prisma:/RockiiEMM/prisma/
~~~

~~~bash
/mnt/docker/instance/emm/rockiihub/rockiiemm# docker-compose up -d
~~~
### 4.2.2 Upgrading
+ **.env file**                                                                                                                                                         This file needs to be updated with the new configurations for PostgreSQL and InfluxDB to align with the deployment requirements mentioned earlier
+ **prisma (/prisma)**                                                                                                                                  After making changes to the PGSQL database schema, it is necessary to execute the following commands to ensure the Prisma Client is updated and the database migrations are applied                 
~~~bash
# Stops and removes Docker containers, volumes, and networks
docker-compose down -v 

# Generates the Prisma Client and related files based on the updated schema
npx prisma generate        
~~~
+ **Source Code Update (/src)**                                                                                                                          Replace or update the contents of the `/src` directory with the latest source code to incorporate new features or bug fixes.
+ **Static Resources Update (/www)**                                                                                                                 Update the contents of the `/www` directory with the most recent static assets to ensure that the front-end remains current with the latest design and resource files.
## 4.3 RockiiEMMhistorian
RockiiEMMhistorian is used for the accumulation and measurement of historical data
### 4.3.1 Installation
<mark style="background: #FF5582A6;">Please ensure that the image names:tag in the docker-compose.yml match those specified in the docker build command.</mark>
~~~bash
/mnt/docker/instance/emm/rockiihub/rockiiemmhistorian# docker-compose up -d
~~~


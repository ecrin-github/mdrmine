# MDRMine
Clinical MetaData Repository based on Intermine, aggregating data from different sources into a common [metadata model](https://zenodo.org/records/8368709).

## Data sources
The data sources and their corresponding data files are defined in the `project.xml` file.

See the [sources wiki](https://github.com/ecrin-github/mdrmine-bio-sources/wiki) for more details regarding the parsing and merging of the various sources.

## Requirements
- The build process, especially for sources with big data files such as WHO, can use a lot of RAM, (40+ GB), so a machine with a lot of RAM is required to perform a full build
- If not to be used with Docker, required software is listed on the [InterMine Docs](http://intermine.org/im-docs/docs/get-started/tutorial/index/?highlight=update~publications#software)
    - In any case, Java is required to compile sources (`openjdk 11.0.23`)
    - Solr should be ran with a list of IPs allowed to query it, for example through the `SOLR_IP_ALLOWLIST` environment variable, for security reasons
- `iptables -A ufw-user-input -p tcp -m tcp --dport 8080 -j ACCEPT` and `iptables -A ufw-user-input -p udp -m udp --dport 8080 -j ACCEPT` firewall rules on the webapp machine for Tomcat (running on 8080) to allow BlueGenes queries (e.g. user login)
- [Forked version of InterMine](https://github.com/ecrin-github/intermine), compiling of JARs required (see [Usage](#usage))
- WHO data must be cleaned using `scripts/preprocess_who.sh`, the parsing will fail with errors otherwise
- Create `.intermine` folder in `home` user directory (`~`)
    - Create a `mdrmine.properties` file following the model here: [BioTestMine properties file](https://raw.githubusercontent.com/intermine/biotestmine/master/data/biotestmine.properties). Set the various credentials according to your PostgreSQL and Tomcat configurations. Replace all occurrences of "`biotestmine`" with "`mdrmine`". Add a `resolver.file.rootpath={path/to/data/folder}` line to specify the folder for the trial ID file for the ID resolver ((see [ID File generation](#before-building)))
    - Create `bluegenes.env` file in the same folder, with a config like this:
        ``` 
        BLUEGENES_DEFAULT_SERVICE_ROOT=http://{your_machine's_ip}:8080/mdrmine
        BLUEGENES_DEFAULT_MINE_NAME=mdrmine
        BLUEGENES_DEFAULT_NAMESPACE=mdrmine
        SERVER_PORT=8090
        ```
        If you want to change the ports used, you need to modify them here and in `compose.yaml` as well.
        You also need to define the ENTRA_TENANT_ID, ENTRA_CLIENT_ID, ENTRA_CLIENT_SECRET, CONTACT_FROM_EMAIL, CONTACT_TO_EMAIL variables using Microsoft Entra registered app credentials (set up to use the Microsoft Graph API Mail.Send permission) if you want the feedback form to work.

## Docker deployment
Note: the current GH action to build and deploy on a remote machine is outdated and should not be used. 
### Required configuration
- PostgreSQL configuration
    - Create a `postgresl.conf` file in the project's root with default/custom settings, or modify the `compose.yaml` file to not use this file at all.
    - Create a `pg_hba.conf` file in the project's root with default/custom settings, or modify the `compose.yaml` file to not use this file at all.
        - It is recommended to create it to restrict IPs allowed to connect to the database, like this: `host all all <your_ip>/32 scram-sha-256`. If you do so, you need to add a line to include the Docker subnet (see `compose.yaml`)
- Docker secrets files
    - Create `secrets` folder in the project's root
        - Create `postgres_user` `postgres_password` `tomcat_user` `tomcat_password` files in this folder with your Postgres and Tomcat credentials inside the various files
        - Create a `solr_ip_allowlist` file in this folder with a comma-separated list of IPs allowed to send queries to solr, must include Docker compose network IP range (see `compose.yaml`)
- InterMine properties
    - In the `.intermine` folder copy `mdrmine.properties` content to a `mdrmine_docker.properties` file if you need to keep `mdrmine.properties` or use it directly (`mdrmine_docker.properties` will be used if both exist). The `serverName` properties should be set to `db`, as that is the psql image name in the Docker compose file. The other various credentials should match the ones used in the `secrets/` files.
- **If to be used for local build and deployment on remote machine**:
    - In `secrets`, create an empty `solr_url_allowlist` file (unused, but Docker compose expects it)
    - For solr deployment, create a `solrconfig.xml` file in `solr/leader` (use the default solrconfig file), and add a request handler to define this server as leader:
    ```
    <requestHandler name="/replication" class="solr.ReplicationHandler">
        <lst name="leader">
        <str name="replicateAfter">commit</str>
        <str name="confFiles">managed-schema.xml,protwords.txt,stopwords.txt,synonyms.txt</str>
        </lst>
    </requestHandler>
    ```
    - Add the following properties to `mdrmine.properties` to connect to the psql instance on the remote machine and pg_restore the local build to the remote db: `remote.production.datasource.serverName`, `remote.production.datasource.databaseName`, `remote.production.datasource.user`, `remote.production.datasource.password`, `remote.production.datasource.port`
    - Add a `remote.user` property to `mdrmine.properties` corresponding to the username on the remote machine, whose hostname is taken from `remote.production.datasource.serverName`, to dump and transfer both the MDRMine DB and Solr cores as well as to build and run a docker container on the remote machine (with SSH) to re-deploy the webapp
    - Finally, you will need a ssh-agent running that allows to connect to the remote machine with just `ssh user@hostname`, see [guide here](https://www.ssh.com/academy/ssh/agent)
    - **IMPORTANT**: a MDRMine instance must be running on the remote machine for the remote deployment to work, you can build an empty MDRMine for this (see [Usage](#usage))
    - Currently, some properties regarding remote deployment are still hardcoded, see `scripts/deploy_remote.sh` for more details.
- **Instead, if MDRMine build and solr cores are to come from another server**: 
    - In `secrets`, create a `solr_url_allowlist` file containing `leader-ip:solr-port/solr` to allow fetching solr cores data from there
    - Create a `solrconfig.xml` file in `solr/follower` (use the default solrconfig file), and add a request handler to define this server as follower (replace leader-ip and solr-port):
    ```
    <requestHandler name="/replication" class="solr.ReplicationHandler">
      <lst name="follower">
          <str name="leaderUrl">http://leader-ip:solr-port/solr/${solr.core.name}</str>
      </lst>
    </requestHandler>
    ```

## Usage
### Before building
- `update_jars_local.sh` **in the InterMine fork folder** required to compile the forked InterMine code
- `update_jars_local.sh` from the [sources repository](https://github.com/ecrin-github/mdrmine-bio-sources) to generate the sources JARs and move them to the MDRMine folder
- `./gradlew buildIdFile -PlogDir={path/to/logDir} -PoutputDir={path/to/outputDir}` from the [sources repository](https://github.com/ecrin-github/mdrmine-bio-sources) to generate the trial primaryId/synonym IDs file to be used during parsing by the IdResolver, with the optional `-P` arguments to specify the log and output file directories 
    - After the file has been generated create a `clinicaltrial` symbolic link to the generated id file in the folder of the data
### Build the mine
- `docker compose build --no-cache && docker compose up` to build and run docker images
    - Use the `SOURCES` environment variable to choose sources to build (by default all sources defined in `project.xml` are used)
    - Use the `DEPLOY_REMOTE` environment variable with any value to deploy the build to a remote machine after the build is finished (see `scripts/deploy_remote.sh`)
    - Use the `EMPTY` environment variable with any value to build without any source (useful to start MDRMine on the remote machine and receive a build later)
    - **If MDRMine build and solr cores are to come from another server, build with this instead**: `docker compose -f compose.yaml -f compose.prod.yaml build --no-cache && docker compose -f compose.yaml -f compose.prod.yaml up`
- `docker compose down --volumes --rmi "local"` to stop and delete running docker images (+ volumes)
- `docker compose up -d --no-deps --build <service_name>` to re-build and run a specific service (image) on an already running MDRMine

### Other specific tasks

The main MDRMine Dockerfile (`Dockerfiles/main/Dockerfile`) has multiple stages based on the same base image with the environment required to run MDRMine. These various stages can be run individually to perform certain actions:
- `docker build -f Dockerfiles/main/Dockerfile --target <stage_name> -t <stage_name> .`
- `docker run --mount type=bind,src=<.intermine_folder_path>,dst=/root/.intermine_base --volume mdrmine_webapps:/webapps --network=mdrmine_default <stage_name>`
    - The destination folder for the .intermine bind mount must be /root/.intermine_base, to not modify the mounted properties files and modify copied ones instead

These are the stages:
- `mdrmine_build`, the default stage when building and running Docker compose, which builds MDRMine
- `mdrmine_builddb`, to rebuild the MDRMine DB, useful on a remote machine to update to a schema change before receiving a new build (used in `scripts/deploy_remote.sh`)
- `mdrmine_webapp`, to rebuild the webapp, for example after transfering a build to a remote machine (used in `scripts/deploy_remote.sh`)
- `mdrmine_postprocess`, to (re)run the Solr postprocesses; if you already ran them before, you need to delete everything in the cores first: https://solr.apache.org/guide/solr/latest/indexing-guide/reindexing.html
- `mdrmine_publications`, to run the `update-publications` source

## Caveats
- The list of sources in `.m2/org/intermine/bio-source-<source_name>` (or `sources_jars` for Docker usage) must match the configuration of `<sources>` in the `project.xml` file, other Intermine will throw errors.
- Most of the scripts are designed for use with Docker and untested for "regular" use.
- TODO: Probably other caveats regarding properties, build script, and compose file -> the various mounts and volumes

## Versioning
- v{[Model](dbmodel/resources/mdr.xml) changes}.{Data update} - {Day of month, 2 digits} {Month, 3-letter abbreviation} {Year} [UI {Major releases}.{New features/fixes}] (example: v1.0 - 03 Sep 2026 [UI 1.0])
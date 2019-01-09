## OpenLink Virtuoso Open Source Edition 7.2 Docker Image

Copyright (C) 2019 OpenLink Software

## QuickStart Guide

### Downloading the image

To pull the latest [Virtuoso](http://dbpedia.org/resource/Virtuoso_Universal_Server) 7.2 [docker](http://dbpedia.org/resource/Docker_%28software%29) image to your local system, you can use the following command: 

```sh
$ docker pull openlink/virtuoso-opensource-7
```

To check the version of the [Virtuoso](http://dbpedia.org/resource/Virtuoso_Universal_Server) binary, you can use the following command:

```sh
$ docker run openlink/virtuoso-opensource-7 version

This Docker image is using the following version of Virtuoso:
Virtuoso Open Source Edition (Column Store) (multi threaded)
Version 7.2.6-rc1.3230-pthreads as of Nov  2 2018 (4d226f4)
Compiled for Linux (x86_64-generic_glibc25-linux-gnu)
Copyright (C) 1998-2018 OpenLink Software

```


### Creating a sample Virtuoso instance

Here is a quick example of how to create a new virtuoso instance on your system:

```sh
$ mkdir my_virtdb
$ cd my_virtdb
$ docker run \
    --name my_virtdb \
    --interactive \
    --tty \
    --env DBA_PASSWORD=mysecret \
    --publish 1111:1111 \
    --publish  8890:8890 \
    --volume `pwd`:/database \
    openlink/virtuoso-opensource-7:latest
```

This will create a new [Virtuoso](http://dbpedia.org/resource/Virtuoso_Universal_Server) database in the `my_virtdb` subdirectory and starts a Virtuoso instance with the HTTP server listening on port `8890` and the [ODBC](http://data.openlinksw.com/oplweb/glossary-term/ODBC#this)  / [JDBC](http://data.openlinksw.com/oplweb/glossary-term/JDBC#this) / [ADO.Net](http://data.openlinksw.com/oplweb/glossary-term/ADONet#this) / [OLE-DB](http://data.openlinksw.com/oplweb/glossary-term/OLEDB#this) / ISQL data server listening on port `1111`.

The [docker](http://dbpedia.org/resource/Docker_(software)) image in running in foreground (with `-i` or `--interactive`) mode, so you can see what it is doing.

You should now be able to contact the [Virtuoso](http://dbpedia.org/resource/Virtuoso_Universal_Server) HTTP server using the following URL:

```
http://localhost:8890/
```

You can shut down [Virtuoso](http://dbpedia.org/resource/Virtuoso_Universal_Server) by pressing the *CTRL* and *C* buttons in that terminal session.


#### Passwords

When a new database is created, the docker image will use the *Environment* settings `DBA_PASSWORD` and `DAV_PASSWORD` to set passwords for the **`dba`** and **`dav`** user accounts.

If the `DBA_PASSWORD` *Environment* variable is not set, a random password will be assigned to the **`dba`** user account, and stored on the internal docker filesystem as `/settings/dba_password`.

If the `DAV_PASSWORD` *Environment* variable is not set, it will be set to the `DBA_PASSWORD` and stored as `/settings/dav_password`.

These files will only be readable by the user that started the image. Commands like the following may be used to reveal the randomised passwords:

```sh
$ docker exec -i -t my_virtdb cat /settings/dba_password
```

Without this password, you will not be able to log in to the `dba` account using either the `isql` tool or the Virtuoso Conductor.

**NOTE**: Users are advised to immediately change the password and then remove this file from the filesystem.


#### Persistent storage

In order to retain changes to the [Virtuoso](http://dbpedia.org/resource/Virtuoso_Universal_Server) database, the database documents should be stored on the host file system.

The [docker](http://dbpedia.org/resource/Docker_(software)) image exposes a `/database` volume that can be easily mapped to a local directory on the filesystem. If this directory is empty, the docker image will put an
initial `virtuoso.ini` into the mapped directory and then proceeds to create a new database.

### Stopping the image

When the [docker](http://dbpedia.org/resource/Docker_(software)) image is running in foreground mode (with `-i` or `--interactive`), you can shut down Virtuoso by pressing the *CTRL* and *C* buttons in that terminal session. You can also use the following command on a different terminal:

```sh
$ docker stop my_virtdb
```


### Restarting the image

Once the [docker](http://dbpedia.org/resource/Docker_(software)) image has been registered with the `docker run` or `docker create` command on your local system, you can start it in the background using:

```sh
$ docker start my_virtdb
```

If you prefer to run the instance in foreground mode, you can use:

```sh
$ docker start -i -a my_virtdb
```


###  Checking the startup log

If the [docker](http://dbpedia.org/resource/Docker_(software)) image is started in background (without `-i` or `--interactive`) mode, you can look at the recent output of the `virtuoso` process by running:

```sh
$ docker logs my_virtdb
```


### Using isql to connect

To connect to your running [Virtuoso](http://dbpedia.org/resource/Virtuoso_Universal_Server) instance, you can use the following command:

```sh
$ docker exec -i my_virtdb isql 1111
```

You will be prompted for the `dba` account password. 

**NOTE:** If you provide an incorrect password multiple times, Virtuoso will lock the `dba` account
for a couple of minutes.


### Using an existing database

If the mapped directory contains a `virtuoso.ini` and accompanying database documents, the new [docker](http://dbpedia.org/resource/Docker_(software)) image will attempt to use these.

**NOTE:** Directory paths referenced in the `virtuoso.ini` should be relative to the internal
directory structure of the [docker](http://dbpedia.org/resource/Docker_(software)) image in order to work.

# OpenLink Virtuoso Open Source Edition 7.2 Docker Reference

## Downloading the image

To pull the latest [Virtuoso](http://dbpedia.org/resource/Virtuoso_Universal_Server) 7.2 [docker](http://dbpedia.org/resource/Docker_(software)) image to your local system, you can use the following command: 

```sh
$ docker pull openlink/virtuoso-opendsource-7
```

To check the version of the [Virtuoso](http://dbpedia.org/resource/Virtuoso_Universal_Server) binary, you can use the following command:

```sh
$ docker run openlink/virtuoso-opensource-7 version

This Docker image is using the following version of Virtuoso:

Virtuoso Open Source Edition (Column Store) (multi threaded)
Version 7.2.6-rc1.3230-pthreads as of Nov  2 2018 (4d226f4)
Compiled for Linux (x86_64-generic_glibc25-linux-gnu)
Copyright (C) 1998-2018 OpenLink Software

```

## Configurable resources

The OpenLink [Virtuoso](http://dbpedia.org/resource/Virtuoso_Universal_Server) Open Source Edition docker image exposes a number of resources that can be configured or mapped to the local machine.

## Ports

### Port `1111`

This port can be mapped to provide external access to the [docker](http://dbpedia.org/resource/Docker_(software)) image to connect using any of the
[Virtuoso](http://dbpedia.org/resource/Virtuoso_Universal_Server) client providers such as **[ODBC](http://data.openlinksw.com/oplweb/glossary-term/ODBC#this),  [JDBC](http://data.openlinksw.com/oplweb/glossary-term/JDBC#this), [ADO.Net](http://data.openlinksw.com/oplweb/glossary-term/ADONet#this), [OLE-DB](http://data.openlinksw.com/oplweb/glossary-term/OLEDB#this), iSQL** from either the host
system or from another docker image.

In case you want to run multiple [docker](http://dbpedia.org/resource/Docker_(software)) images on the same host system you can use the `-p` or
`--publish` command-line option to map a free port on the local system (e.g. `1112`) to the default
isql port `1111` on the [docker](http://dbpedia.org/resource/Docker_(software)) system.

```sh
$ docker create .....
  ...
  --publish 1112:1111 \
  ...
```

### Port `8890`

This port can be mapped to provide external access to the [Virtuoso](http://dbpedia.org/resource/Virtuoso_Universal_Server) **HTTP** server.

In case you want to run multiple docker images on the same host system you can use the `-p` or
`--publish` command-line option to map a free port on the local system. E.g. if you want this image
to be the default web-server, you can map port `80` on the host to the default HTTP port `8890` on
the [docker](http://dbpedia.org/resource/Docker_(software)) system.

```sh
$ docker create .....
  ...
  --publish 80:8890 \
  ...
```

As soon as the [docker](http://dbpedia.org/resource/Docker_(software)) image has been started you can connect to [Virtuoso](http://dbpedia.org/resource/Virtuoso_Universal_Server) using the following URL in
your browser:

```
http://localhost/
```

## Volume(s)

### `/database`

This volume contains the `virtuoso.ini`, `virtuoso.lic` and all the files used by the [Virtuoso](http://dbpedia.org/resource/Virtuoso_Universal_Server) database.

When creating or running any [docker](http://dbpedia.org/resource/Docker_(software)) container there are two parameters that play an important role in data persistence:

* **Named** vs **Unnamed** containers (using the `-n` or `--name` argument)

* **Mapped** or **Unmapped** volumes (using the `-v ` or `--volume` argument)

If you create a [docker](http://dbpedia.org/resource/Docker_(software)) image without specifying either a name for the resulting (unnamed) container and a volume mapping, this [docker](http://dbpedia.org/resource/Docker_(software)) image will be destroyed the moment the container is stopped and while the directory is not immediately removed from the host filesystem, it may not be easy to locate and recover any data inside.

As long as you at least use the `--name` argument, the docker container can be stopped and restarted without any loss of data. 

If you create a [docker](http://dbpedia.org/resource/Docker_(software)) image without mapping a volume to a local directory on your hard drive, the [docker](http://dbpedia.org/resource/Docker_(software)) system will create a directory within its own filesystem which maybe on your root filesystem (on Linux [docker](http://dbpedia.org/resource/Docker_(software)) images are located under `/var/lib/docker/containers`). This can cause problems if the filesystem is not large enough or when you want to change to a newer version of the image without loosing your existing data. Using an unnamed volume also causes problems when you want to upgrade to a later version of the [docker](http://dbpedia.org/resource/Docker_(software)) image while keeping your existing database.

While there are circumstances where you may prefer an unnamed container with mapped volume, we recommend you use both `--name` and `--volume` parameters on all virtuoso containers you create.


## Environment variables

### `DBA_PASSWORD_FILE`

This environment variable should be set in combination with one of the secure options to pass
sensitive information to the [docker](http://dbpedia.org/resource/Docker_(software)) image. The startup script will read the content from this file
on the internal [docker](http://dbpedia.org/resource/Docker_(software)) filesystem and assign it to the `DBA_PASSWORD` environment variable
internally. In this case the `DBA_PASSWORD` setting is not recorded in the meta data of this docker
instance.

Example:

```sh
$ echo -n 'verysecretpw' | docker secret create dba_secret -

$ docker service create .... \
    ...
    --secret dba_secret \
    --env DBA_PASSWORD_FILE=/run/secrets/dba_secret \
    ...
```

See also:

* [docker secrets (docker swarm only)](https://docs.docker.com/engine/swarm/secrets/)
* [kubernetes secrets](https://kubernetes.io/docs/concepts/configuration/secret/)


### `DAV_PASSWORD_FILE`

See `DBA_PASSWORD_FILE` for more details.


### `DBA_PASSWORD`

If this environment variable is set via either the command-line options `-e`, `--env`, `--env-file`
or via the **`environment`** section in a `.yml` file, the value will be assigned as the initial
password of the **dba** account when creating a new database.

If this variable is set to `ami-id` the docker image will attempt to get this value from the **EC2**
registry on the Amazon **AMI**. If this fails or if this [docker](http://dbpedia.org/resource/Docker_(software)) container is not started on an
**AMI** the variable will be regarded as unset.

If this variable is unset, a *random* password will be generated and assigned as the initial
password of the **dba** account when creating a new database.

The password will be stored inside the docker container in `/settings/dba_password` and we recommend
you remove this file after you have changed the **dba** password to some other value, either via the
`conductor` web interface, or via the `isql` command.

Example:

```sh
$ docker create .....
  ...
  --env DBA_PASSWORD=mysecret \
  ...
```

**NOTE:** As environment variables are stored in the meta information of the [docker](http://dbpedia.org/resource/Docker_(software)) image, the
initial password is easily visible to all users on the same machine that are able to run the `docker
inspect` command. In cases where this could be an issue we recommend using the 'docker secrets'
option in combination with the `DBA_PASSWORD_FILE` option.


### `DAV_PASSWORD_FILE`

See `DBA_PASSWORD_FILE` for more details.


### `DAV_PASSWORD`

If this environment variable is set via either the command-line options `-e`, `--env`, `--env-file`
or via the **`environment`** section in a `.yml` file, the value will be assigned as the initial
password of the **dav** account when creating a new database.

If this variable is not set, the value of the `DBA_PASSWORD` setting will be used for both **dba**
and **dav** accounts.

The password will be stored inside the [docker](http://dbpedia.org/resource/Docker_(software)) container in `/settings/dav_password` and we recommend
you remove this file after you have changed the **dav** password to some other value, either via the
`conductor` web interface, or via the `isql` command.


### `VIRTUOSO_LIC_FILE`

This environment variable is used in combination with one of the secure options to pass sensitive
information to the [Virtuoso](http://dbpedia.org/resource/Virtuoso_Universal_Server) closed source [docker](http://dbpedia.org/resource/Docker_(software)) images. The startup script will read the content
from this file on the internal docker filesystem and copy it to the `/database/virtuoso.lic` file.

See also:

* [docker secrets (docker swarm only)](https://docs.docker.com/engine/swarm/secrets/)
* [kubernetes secrets](https://kubernetes.io/docs/concepts/configuration/secret/)



### `VIRTUOSO_INI_FILE`

This environment variable is used in combination with one of the following options to pass
information to the [docker](http://dbpedia.org/resource/Docker_(software)) image. The startup script will read the content of this file on the
internal docker filesystem and copy it to the '/database/virtuoso.ini` file, instead of installing
the default `virtuoso.ini` file from the virtuoso installation.

Please note that **all** path settings in `virtuoso.ini` should be based on the *internal*
filesystem structure of the [docker](http://dbpedia.org/resource/Docker_(software)) image, and not refer to directory paths on the host system. It is
possible to bind additional directories from the host system into the [docker](http://dbpedia.org/resource/Docker_(software)) instance using `bind
mounts` using command-line options such as ``--mount`

After installing a `virtuoso.ini` file, the startup script will parse the environment variables to
allow additional updates to the `virtuoso.ini` file as detailed in the next paragraph.

See also:

* [docker config](https://docs.docker.com/engine/reference/commandline/config/)
* [docker secrets (docker swarm only)](https://docs.docker.com/engine/swarm/secrets/)
* [kubernetes secrets](https://kubernetes.io/docs/concepts/configuration/secret/)
* [docker bind mount](https://docs.docker.com/storage/bind-mounts/)


## Updating virtuoso.ini via environment settings

Using environment variables when creating the [Virtuoso](http://dbpedia.org/resource/Virtuoso_Universal_Server) [docker](http://dbpedia.org/resource/Docker_(software)) instance via the command-line options
`-e`, `--env`, `--env-file` or via the **`environment`** section in a `.yml` file, you can add or
overrule any parameter within the `virtuoso.ini` file.

These environment variables must be named like:

```
VIRT_SECTION_KEY=VALUE
```

where

* VIRT is common prefix to group such variables together  (always in upper case)
* SECTION is the name of the [section] in virtuoso.ini    (case insensitive)
* KEY is the name of a key within the section             (case insensitive)
* VALUE is the text to be written into the key            (case sensitive)

The `SECTION` and `KEY` parts of these variable names can be written in either uppercase (most
commonly used) or mixed case, without having to exactly match the case used inside the virtuoso.ini
file. There is no validation on the `SECTION` and `KEY` name parts, so any mistake may result in a
non-functional setting.

The following names all refer to the same setting:

* `VIRT_Parameters_NumberOfBuffers` (case matching the section and key name in virtuoso.ini)
* `VIRT_PARAMETERS_NUMBEROFBUFFERS` (recommended way to name environment variables)
* `VIRT_parameters_numberofbuffers` (optional)

The `VALUE` is case sensitive string and should be surrounded by either single (`) or double (")
quotes in case there are spaces or other special characters in the string.

Example:

```sh
$ docker create .... \
  ... \
  -e VIRT_PARAMETERS_NUMBEROFBUFFERS=1000000 \
  -e VIRT_HTTPSERVER_MaxClientConnections=100 \
  -e VIRT_HTTPSERVER_SSL_PROTOCOLS="TLS1.1, TLS1.2" \
  ...
```

Please note that **all** path settings in `virtuoso.ini` should be based on the *internal*
filesystem structure of the docker image, and cannot directly refer to directory paths on the host
system. It is possible to bind additional directories from the host system into the [docker](http://dbpedia.org/resource/Docker_(software)) instance
using `bind mounts` using command-line options such as ``--moun

See also:

* [docker bind mount](https://docs.docker.com/storage/bind-mounts/)
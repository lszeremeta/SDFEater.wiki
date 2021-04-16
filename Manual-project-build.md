## Build SDFEater JARs from sources

You need Java with Maven installed.

1. Clone this repository:

```shell
git clone https://github.com/lszeremeta/SDFEater.git
```

If you don't want or can't use git, you can [download the zip archive](https://github.com/lszeremeta/SDFEater/archive/master.zip) and extract it. 

2. Go to the project directory and build SDFEater using [Apache Maven](https://maven.apache.org/):

```shell
cd SDFEater
mvn clean package
```

Built JAR files can be found in the _target_ directory.

## Local Docker build

You need [Docker](https://docs.docker.com/engine/install/) installed.

1. Clone this repository:

```shell
git clone https://github.com/lszeremeta/SDFEater.git
```

If you don't want or can't use git, you can [download the zip archive](https://github.com/lszeremeta/SDFEater/archive/master.zip) and extract it. 

2. Go to the project directory and build a Docker image:

```shell
cd SDFEater
docker build -t sdfeater .
```

3. Run Docker container:

```shell
docker run -it --rm --name sdfeater-app --mount type=bind,source=/home/user/input,target=/app/input,readonly sdfeater
```

In this case, your local directory `/home/user/input` has been mounted under `/app/input`.
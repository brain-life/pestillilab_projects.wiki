This document describes steps to dockerize your applications. 

To build docker container, you will need docker engine. I recommend installing Docker on your machine and do following on that machine.

## Git Repo

Make sure that your application is hosted in Github. You can use your personal organization, or /brain-life. All following steps assumes that you are making changes inside a cloned git repo on your machine.

## config.json

Your application should read configuration from config.json in a local (working) directory.

In Matlab, you can do something like following to read json
```
addpath(genpath('/N/u/hayashis/BigRed2/git/jsonlab'))
config = loadjson('config.json');
disp(config.some.param);
```

jsonlab comes from `https://github.com/fangq/jsonlab.git`

Input parameter should include paths to various input files, or command line parameters passed to variou sub processes. By using config.json, it makes it easier to run it via Docker. (It also prepares your application to be more [ABCD Specification](https://github.com/soichih/abcd-spec) compatible.)

## Output files

Your application should generate any output to current working directory `pwd` (But you can organize your output files by creating a sub-directories inside your current working directory).

## Compile Matlab

All Matlab scripts needs to be compiled to a binary format using `mcc` command inside Matlab. The easiest way to do this is to first run your application in Matlab UI (just to make sure that it has all the path setup properly), then run something like following inside Matlab.

```
mkdir msa
mcc -m main -R -nodisplay  -a /N/u/hayashis/BigRed2/git/encode/mexfiles -d msa`
```

* `-m ...` tells the name of the main entry function (in this case it's `main`) of your application (it reads your config.json and runs the whole application)
* `-R -nodisplay` sets the command line options you'd normally pass when you run matlab on command line.
* `-a ...` is used to *add* non matlab files as part of the executable so that your executable can find it at runtime.
* -d ...` tells where to output the generated binary. You should avoid writing it out to the application root directory; mcc generates a lot of files

* You can use OpenMP to parallelize your application for Docker.
* mcc compiled application can't run certain Matlab statements; like addpath(). You might need to create a stripped down version of main function that does not include those statements (or wrap them inside a if statement that gets executed only when you run it)

If you don't have matlab installed on your machine, then you should first checkout your repo on a directory accessible via Karst desktop, then run mcc on Matlab on Karst desktop. Then commit and `git push` the ./msa directory, go back to your machine and do `git pull` locally.

## Create a bash script to run your app

Unless your application sorely consists of matlab, you may want to create another bash script which will do any pre(/post)processing of the data. For example..

[docker.sh]
```bash
#!/bin/bash
./preprocess.sh #run some things (need to parse config.json using command line tool like jq)
./mca/main #then execute matlab binary
```

## Create Dockerfile

Before you start working on Dockerfile, make sure you are already familiar with the basic concepts of Docker and [how to build docker container](https://docs.docker.com/engine/reference/builder/). 

All Docker container has base container that you derive your container from. If your application uses Matlab, then I recommend using brain-life's Matlab container. Or you can use vanilla OS like Ubuntu, CentOS, that you are most familiar with. There is also a [neurodebian[(https://store.docker.com/images/63dbd2e1-f29e-498b-8b16-1477770ae733?tab=description) container for most neuroscience applications.

On this example, I am going to use `brainlife/mcr:R2016a` which comes with Matlab on CentOS6.

```
FROM brainlife/mcr:R2016a
MAINTAINER Your Name <youremail@iu.edu>
```

Then, you will need to install any software packages necessary to run your app. For example, if you need to install freesurfer, add something like following to your Dockerfile.

```
ENV FREESURFER_HOME=/usr/local/freesurfer PATH=$PATH:$FREESURFER_HOME
# Configure bashrc to source FreeSurferEnv.sh
RUN /bin/bash -c ' echo -e "source $FREESURFER_HOME/FreeSurferEnv.sh &>/dev/null" >> /root/.bashrc '
```

Now, we want to put the entire content of you git repo (or just /msa if your app only runs Matlab) on to this container somewhere. I am going to put it under /app.
```
ADD . /app
```

Lastly, need to specify the output directory to use

```
RUN mkdir /output
WORKDIR /output
```

Then set the entry point of your application

```
ENTRYPOINT ["/app/docker.sh"]
```

Now, create a sample config.json on your current directory to be used..

[config.json]
```
{
   "some": "param",
   "another": 123,
   "input": "/input/somefile.nii.gz"
}
```

Build the container (make sure to name it something like like `-t brainlife/someapp`), 

```
docker build -t brainlife/check .
```

Then run it to test it

```
docker run --rm -it \
        -v /host/input:/input \
        -v `pwd`:/output \
        brainlife/yourapp
```

## README

Once you know that your container works, you should push your container to docker hub and update the README of your git repo to include instructions about how to run your container.

Please see [brainlife/life](https://hub.docker.com/r/brainlife/life/) as an example.


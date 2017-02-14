This document describes steps to dockerize your applications. 

1) Make sure that your application is hosted in Github. You can use your personal organization, or /brain-life. 

2) Your application should read configuration from config.json in a local (working) directory.

In Matlab, you can do something like following to read json
```
addpath(genpath('/N/u/hayashis/BigRed2/git/jsonlab'))
config = loadjson('config.json');
disp(config.some.param);
```

jsonlab comes from `https://github.com/fangq/jsonlab.git`

Input parameter should include paths to various input files, or command line parameters passed to variou sub processes. By using config.json, it makes your application easier to use via Docker, and it also prepares your application to be more [ABCD Specification](https://github.com/soichih/abcd-spec) compatible.

3) Your application should generate any output to current working directory `pwd` (But you can organize your output files by creating a sub-directories inside your current working directory).

4) All Matlab scripts needs to be compiled to a binary format using `mcc` command inside Matlab. The easiest way to do this is to first run your application on Matlab (just to make sure that it has all the path setup properly), then run something like..

```
mkdir msa
mcc -m main -R -nodisplay  -a /N/u/hayashis/BigRed2/git/encode/mexfiles -d msa`
```

* `-m ...` tells the name of the main entry function (in this case it's `main`) of your application (it reads your config.json and runs the whole application)
* `-R -nodisplay` sets the command line options you'd normally pass when you run matlab on command line.
* `-a ...` is used to *add* non matlab files as part of the executable so that your executable can find it at runtime.
* -d ...` tells where to output the generated binary. You should avoid writing it out to the application root directory; mcc generates a lot of files

* You can use OpenMP to parallelize your application for Docker.
* mcc compiled application can't run certain Matlab statements - such as addpath(). You might need to create a stripped down version of main function that does not include those statements.

5) Create Dockerfile

Now comes the fun part. All Docker container has base container that you derive your container from. If your application uses Matlab, then I recommend using brain-life's Matlab container. Or you can use vanilla OS like Ubuntu, CentOS, that you are most familiar with. There is also a neurodebian container for most neuroscience applications.
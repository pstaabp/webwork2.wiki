This document goes through setting up an apache web server with all the needed pieces to run on MacOS. This was last tested on macOS Sierra (10.12). 

### Creating the courses directory

```
$ mkdir /opt/webwork/courses
$ cd /opt/webwork/webwork2/courses.dist
$ cp *.lst /opt/webwork/courses/
$ rsync -a modelCourse /opt/webwork/courses/
```

### Webwork libraries 

```
$ mkdir /opt/webwork/libraries
$ cd /opt/webwork/libraries/
$ git clone https://github.com/openwebwork/webwork-open-problem-library.git
```

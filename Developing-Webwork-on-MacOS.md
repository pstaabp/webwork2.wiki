This document goes through setting up an apache web server with all the needed pieces to run on MacOS. This was last tested on macOS Sierra (10.12). 



## Preliminary Packages

### Homebrew

Even though macOS comes with apache, I have had more success with a separate installation from homebrew. Before installing apache, start with homebrew.   From a terminal:
```
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

### CPAN Minus

The command line tool `cpanm` is quite nice and I use it instead of cpan.  To install it to use with perl:

```
curl -L https://cpanmin.us | perl - --sudo App::cpanminus
```


## Installing `mod_perl`

```
cpanm --sudo --reinstall --verbose --configure-args="MP_CCOPTS=-std=gnu89" mod_perl2
```


```
perl Makefile.PL MP_CCOPTS=-std=gnu89
```


### Installing libapreq.

1. Download source from [apache website](http://httpd.apache.org/apreq/).
2. Build from source following steps in INSTALL file. 
3. Make sure the `mod_apreq.so` is loaded in the httpd.conf file. 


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
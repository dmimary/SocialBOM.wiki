# Installation

## 1. Install mongodb

https://docs.mongodb.com/manual/installation/

Make sure that ``mongod`` is running

```
sudo systemctl start mongodb.service
```
Or enable automatically when the system starts up
``` 
sudo systemctl enable mongodb.service
```
Without running mongod instance unit tests will fail and you will be unable to install SocialBOM module

## 2. Clone this repository

```git clone git@github.com:pavelsr/SocialBOM.git```


## 3. I'm using [Dist::Zilla](http://dzil.org/) for package managing

``` cpan install Dist::Zilla ``` 

## 4. Run ``dzil install``

## 5. Development mode

Run morbo development server

``socialbom daemon -l http://*:8080``

# Components used

* MongoDB (database)
* Mojolicious (Perl framework, as backend)
* AngularJS (Javascript, frontend)
* Angular UI Grid (Javascript, frontend)
* Restangular (Javascript, frontend)

# Installation in [Cloud9](https://c9.io) 
## 1. "Create a new workspace" in line "Clone from Git or Mercurial URL" insert [repository](https://github.com/dmimary/SocialBOM)
# Supporting the Project
Getting value from the project? Did you learn something new?

[![paypal](https://www.paypalobjects.com/en_US/i/btn/btn_donateCC_LG.gif)](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=YZPQXDLNYZZ3W)

In larger networks, the number of infections is usually much larger and the average cleanup costs much higher. As they grow, so does the rate of return.. exponentially. By using CIF to help mitigate threats on your network, you can re-allocate time and resources to more advanced threats, projects... fun.

Let us [help you mitigate threats on your network](https://csirtgadgets.com/commits/2018/9/7/5-reasons-you-should-pay-for-your-free-soc-tools).

You probably spend more on coffee and interns.

# GeoIP ISSUES
**Maxmind has changed the way they distribute their geoip databases which requires you to create an account with them**. 

See [this](https://github.com/csirtgadgets/verbose-robot/issues/87) for more information. Current work-around is to create your own GeoIP.conf file in the `docker/` directory and build the docker container locally yourself. Make sure you select **This key will be stored in an unhashed format**.

![](https://user-images.githubusercontent.com/474878/71725730-f39a2800-2e02-11ea-9ae3-d8377381d58c.png)

# Getting Started

This will help you get CIFv4 up and running using the latest stable [release](https://github.com/csirtgadgets/verbose-robots/releases) using a combination of bash and Ansible. 

* Check out the [Where do I start?](Where-do-I-start) Page
 * Glance over [The CIFv4 Book](The-CIFv4-Book)

[Ubuntu 16 LTS](Ubuntu16LTS) is the operating system in which CIFv4 is developed against and is the most commonly used. If you run into a problem, be sure to first checkout:

 1. [FAQ](FAQ) <--- **Need Help? Read this first!**
 1. [Known Issues](https://github.com/csirtgadgets/verbose-robot/issues?labels=bug&state=open)  ... then check this.
 1. [Contributions](https://github.com/csirtgadgets/verbose-robot/issues/new)  ... then send a pull-request :)
 1. [Advanced Help](https://csirtg.io/support)

# Docker

```
$ docker pull csirtgadgets/verbose-robot
$ export CIF_TOKEN=`head -n 25000 /dev/urandom | openssl dgst -sha256`
$ export MAXMIND_USER_ID=1234... # see MAXMIND note above.
$ export MAXMIND_LICENSE_KEY=1234..
$ docker run \
  -e CIF_TOKEN="${CIF_TOKEN}" \
  -e MAXMIND_USER_ID="${MAXMIND_USER_ID}" \
  -e MAXMIND_LICENSE_KEY="${MAXMIND_LICENSE_KEY}" \
  -it -p 5000:5000 -d --name verbose-robot csirtgadgets/verbose-robot:latest
$ docker exec -it verbose-robot /bin/bash
$ cif -d -p
```

# Old School
The old-school easy-button is somewhat un-supported. If you want to build your own box, checkout `helpers/easybutton.sh` as well as the `Vagrantfile` for ideas. You should be using this to **BUILD YOUR OWN DEPLOYMENTKIT**

**It's really really really hard to try and support all the various install methods. Since CIF is free- you should treat this as a learning experience and find ways to contribute back.**

# The CIFv4 Playbook
For a more complete guide in building your own CIFv4 instance, checkout the [CIFv4 Ansible Playbook](https://github.com/csirtgadgets/verbose-robot-ansible). Fork it and adapt it for your own operational environment!

PULL REQUESTS WELCOME!

# Elasticsearch
**TESTING ONLY**

https://github.com/csirtgadgets/verbose-robot-elasticsearch

# Architecture
```
                                                              cif-gatherer
                                                               ^        +
                                                               |        |
                                                               +        v
csirtg-fm +--> cifsdk  +--------->  cif-httpd +------------> cif-router +-----> cif-store +-----> sqlite
                                                               +
                                           ^                   |        ^
                                           |                   |        |
                                           |                   v        +
                                           |                   cif-hunter
                                           +

                                        cifsdk
```
# Getting Started

<form action="https://www.paypal.com/cgi-bin/webscr" method="post" target="_top">
<input type="hidden" name="cmd" value="_s-xclick">
<input type="hidden" name="hosted_button_id" value="DHC7MCB94KCGQ">
<input type="image" src="https://www.paypalobjects.com/en_US/i/btn/btn_subscribeCC_LG.gif" border="0" name="submit" alt="PayPal - The safer, easier way to pay online!">
<img alt="" border="0" src="https://www.paypalobjects.com/en_US/i/scr/pixel.gif" width="1" height="1">
</form>


This will help you get CIFv4 up and running using the latest stable [release](https://github.com/csirtgadgets/verbose-robots/releases) using a combination of bash and ansible. 

[Ubuntu 16 LTS](Ubuntu16LTS) is the operating system in which CIFv4 is developed against and is the most commonly used. If you run into a problem, be sure to first checkout:

 * [FAQ](FAQ) <--- **Need Help? Read this first!**
 * [Known Issues](https://github.com/csirtgadgets/verbose-robot/issues?labels=bug&state=open)  ... then check this.
 * [Mailing List](https://groups.google.com/forum/#!forum/ci-framework)  .. then email the list.
 * [Contributions](https://github.com/csirtgadgets/verbose-robot/issues/new)  ... then send a pull-request :)
 * [Advanced Help](https://csirtg.io/support)

# Before You Dive Straight In
 * [Getting value From CIF? Support the Project, Take out a small subscription!](https://csirtg.io/support)
 * Check out the [Where do I start?](Where-do-I-start) Page
 * Glance over [The CIFv4 Book](The-CIFv4-Book)

# Docker

```
$ docker pull csirtgadgets/verbose-robot
$ export CIF_TOKEN=`head -n 25000 /dev/urandom | openssl dgst -sha256`
$ docker run -e CIF_TOKEN="${CIF_TOKEN}" -it -d -p 5000:5000 --name verbose-robot csirtgadgets/verbose-robot
$ docker exec -it verbose-robot /bin/bash
$ cif -d -p
```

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
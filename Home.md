# Supporting the Project
Getting value from the project? Is it saving you time and money? Did you **LEARN** something useful at your job? For less than you're weekly coffee bill, it's an investment in you and your career!

Using CIF could help you detect/mitigate 100 infections a year. If the average cost of a cleanup is $1,000 (time, resources, sensitive data), that's a savings of $100,000 a annually.

* **$99/month** subscription results in an **8,999%** annual return on your investment
* **$9/month** subscription results in a **90,000%** annual return on your investment

In larger networks, the number of infections is usually much larger and the average cleanup costs much higher. As they grow, so does the rate of return.. exponentially. By using CIF to help mitigate threats on your network, you can re-allocate time and resources to more advanced threats, projects... fun.

Let us [help you mitigate threats on your network](https://csirtgadgets.com/commits/2018/9/7/5-reasons-you-should-pay-for-your-free-soc-tools)- You spend more on coffee and interns.

[![paypal](https://www.paypalobjects.com/en_US/i/btn/btn_subscribeCC_LG.gif)](https://csirtg.io/support)

# Getting Started

This will help you get CIFv4 up and running using the latest stable [release](https://github.com/csirtgadgets/verbose-robots/releases) using a combination of bash and ansible. 

[Ubuntu 16 LTS](Ubuntu16LTS) is the operating system in which CIFv4 is developed against and is the most commonly used. If you run into a problem, be sure to first checkout:

 * [FAQ](FAQ) <--- **Need Help? Read this first!**
 * [Known Issues](https://github.com/csirtgadgets/verbose-robot/issues?labels=bug&state=open)  ... then check this.
 * [Mailing List](https://groups.google.com/forum/#!forum/ci-framework)  .. then email the list.
 * [Contributions](https://github.com/csirtgadgets/verbose-robot/issues/new)  ... then send a pull-request :)
 * [Advanced Help](https://csirtg.io/support)

# Before You Dive Straight In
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
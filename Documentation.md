**Documentation For Web Server Project By Kao Xiong**


***

# N-Arctica-Web-Server

### Question that needs to be answer:

* How did we installed Apache?
* How are we running Apache?
* How did we deploy Apache?
* What is Apache running on (Ubuntu?, Debian?)?
* How did we download Apache?
* What version of Apache are we running?


Website: _https://sootsplash.csci2461.com/nartica.html_

The Platform we use:

* Apache

Markup language for the web site:
* [HTML](https://www.w3.org/TR/html52/)

OS we are running Apache on:
Linux (Unsure of which one it is.)

***

# Apache Documentation


### Installing Apache

The link below is possibly how they installed Apache:

_https://httpd.apache.org/docs/2.4/getting-started.html#page-header_

### Starting and Stopping Apache

Now you can start your Apache HTTP server by immediately running:
```shell
$ PREFIX/bin/apachectl -k start
```
You should then be able to request your first document via the URL http://localhost/. The web page you see is located under the DocumentRoot, which will usually be PREFIX/htdocs/. Then stop the server again by running:
```shell
$ PREFIX/bin/apachectl -k stop
```
### Securing Apache

By: rarar0

Original source for the documentation: https://github.com/rarar0/TFTPslackersOops/edit/master/DocumentationHTTPS.md

Matthew directed me toward this source on how to use certbot: 

_https://www.digitalocean.com/community/tutorials/how-to-secure-apache-with-let-s-encrypt-on-ubuntu-14-04_

Here are the steps I followed

1) Install certbot with apt-get

```
sudo apt-get update && apt-get install python-certbot-apache
```

2) Add firewall rules!

You need to allow tcp/udp traffic on ports 80 for HTTP and 443 for HTTPS, this can be done in 4 commands.
```
sudo iptables -I INPUT -i eth0 -p udp --dport 80 -j ACCEPT
sudo iptables -I INPUT -i eth0 -p tcp --dport 80 -j ACCEPT
sudo iptables -I INPUT -i eth0 -p tcp --dport 443 -j ACCEPT
sudo iptables -I INPUT -i eth0 -p udp --dport 443 -j ACCEPT
```
Note that the "-i eth0" command is not required

You can list all ip table rules with ```sudo iptables -L```


3)Run certbot and insert the domain you wish to get an SSL cert for

```
sudo certbot --apache -d example.com
```

* If you are having troubles around this step like I did, you may have to restart the apache service using systemctl

```
sudo systemctl restart apache2
```

```
sudo systemctl status apache2
```

And that should be it! The certbot will give you a link to ssllabs allowing you to check and see if you have a working
SSL certificate!


![](https://i.imgur.com/pocPsdK.png)

### Trouble Shooting Apache


***
### Deployment

### Copyright & License
 This work is licensed Apache License Version 2.0 
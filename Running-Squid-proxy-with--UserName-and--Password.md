
Squid is a full-featured web proxy cache server application that provides proxy and cache services for Hyper Text Transport Protocol (HTTP), File Transfer Protocol (FTP), and other popular network protocols

It's very easy to run  Squid proxy as a docker command or add it as a service in docker-compose.

**Running as Docker  run** 

````
 >docker run --name squid_proxy -d --restart=always  --publish 3128:3128 -p 2222:22 -e SQUID_USER=qwerty -e SQUID_PASS=iddqd  --volume /var/spool/squid thelebster/docker-squid-simple-proxy 
````

**Integrate in docker-compose**

````
  services:
    squid:
      image: thelebster/docker-squid-simple-proxy
      ports:
        - 3128:3128
      environment:
        - SQUID_USER
        - SQUID_PASS
      volumes:
        - ./squid/logs:/var/spool/squid
````


# Docker Monitoring

https://nicolargo.github.io/glances/

In the terminal
```console
docker run --rm -v /var/run/docker.sock:/var/run/docker.sock:ro --pid host --network host -it nicolargo/glances:latest-full
```
In the browser
```console
docker run -d --restart="always" -p 61208-61209:61208-61209 -e GLANCES_OPT="-w" -v /var/run/docker.sock:/var/run/docker.sock:ro --pid host nicolargo/glances:latest-full
```

https://www.portainer.io/

Need to install agent to the docker host

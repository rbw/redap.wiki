This guide assumes you're running a non-obsolete version of [Docker](https://docs.docker.com/release-notes/docker-ce). 

If you need to install or upgrade, use one of the [guides at docker.com](https://docs.docker.com/install).

### Install
The Lapdance home directory  ~/.lapdance—containing logs, helper scripts and settings—is automatically installed when creating the container.

Click [here](https://github.com/rbw0/lapdance/wiki/Application-home) for more info on this.

&nbsp;

**1. Download the compose file**

```bash
$ wget https://raw.githubusercontent.com/rbw0/lapdance/master/examples/docker-compose.yml
```

**2. Modify if needed, then run:**
```bash
$ docker-compose up -d
```
- *This will create the container and generate settings, scripts and logs in ~/.lapdance*

&nbsp;

**3. Update settings**

Application settings can be found in ~/.lapdance/settings

There are help pages describing each type in detail:
- [Core settings](https://github.com/rbw0/lapdance/wiki/Core)
- [LDAP client settings](https://github.com/rbw0/lapdance/wiki/LDAP-client)
- [User and Group containers](https://github.com/rbw0/lapdance/wiki/User-and-Group-containers)


**4. Restart the container**
```bash
$ ~/.lapdance/scripts/manage.sh restart
```

**5. Add an API key**
```bash
$ cd ~/.lapdance/scripts
$ ./keys add "my first key"
```

&nbsp;

*Woho! Now point a web browser to http://127.0.0.1:5000/api-docs and click **authorize** to use the API key you just generated.*


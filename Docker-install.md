This guide assumes you're running a non-obsolete version of [Docker](https://docs.docker.com/release-notes/docker-ce). 

If you need to install or upgrade, use one of the [guides at docker.com](https://docs.docker.com/install).

### Install
The Redap home directory  ~/.redap—containing logs, helper scripts and settings—is automatically installed when creating the container.

Click [here](https://github.com/rbw0/redap/wiki/Application-home) for more info on this.

&nbsp;

**1. Download the compose file**

```bash
$ wget https://raw.githubusercontent.com/rbw0/redap/master/examples/docker-compose.yml
```

**2. Modify as needed, then:**
```bash
$ docker-compose up -d
```
- *This will create the container and generate settings, scripts and logs in ~/.redap*

&nbsp;

**3. Update settings**

Application settings can be found in ~/.redap/settings

There are help pages describing each type in detail:
- [Core settings](https://github.com/rbw0/redap/wiki/Core)
- [LDAP client settings](https://github.com/rbw0/redap/wiki/LDAP-client)
- [Users and Groups](https://github.com/rbw0/redap/wiki/Users-and-Groups)


**4. Restart the container**
```bash
$ ~/.redap/scripts/manage.sh restart
```

**5. Add an API key**
```bash
$ cd ~/.redap/scripts
$ ./keys add "my first key"
```

&nbsp;

*Point a web browser to http://127.0.0.1:5000/api-docs and click **authorize** to use the API key you just generated.*


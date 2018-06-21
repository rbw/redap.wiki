This guide covers how to install Lapdance *without* WSGI and Nginx, instead we'll use the Flask built-in Werkzeug development server with debugging enabled—that is, this guide should *NOT* be used for production deployments.

&nbsp;

**1. Clone the Lapdance repository**
```bash
$ git clone https://github.com/rbw0/lapdance.git
```

**2. Install dependencies**
```bash
$ sudo pip3 install -r requirements.txt
```

**3. Configure the database and copy default settings**
```bash
$ ./setup.sh
```

**4. Generate an API key**
```bash
$ ./keys add "My first key"
```

**5. Start the server**
```bash
$ flask run
```

&nbsp;

*Woho! Now point a web browser to http://127.0.0.1:5000/api-docs and click **authorize** to use the API key you just generated.*
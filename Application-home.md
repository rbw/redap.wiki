Installing the Redap container provides you with an application home in *~/.redap* containing the application's database, settings, logs and helper scripts.

```
~/.redap
│
├── logs
│   ├── application.log (Redap application logs)
│   └── requests.log (Nginx request logs)
├── scripts
│   ├── keys.sh (Redap API key CLI)
│   └── manage.sh (Shortcut for performing docker operations on the container)
└── settings
    ├── core.yaml (Redap core settings)
    ├── group.yaml (Group schema overrides)
    ├── ldap.yaml (LDAP client settings)
    └── user.yaml (User schema overrides)
```


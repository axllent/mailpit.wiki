Basic authentication can be added to Mailpit by supplying it with a password file (eg: [Apache htpassword](https://httpd.apache.org/docs/current/programs/htpasswd.html)), or provided via space-separated environment variables (see below).

Mailpit currently supports multiple users & passwords in a single password file, and the passwords in the following formats:

- SSHA
- MD5Crypt
- APR1Crypt
- SHA
- Bcrypt
- Plain text
- Crypt with SHA-256 and SHA-512

A plain text password file would look like:
```
user1:password1
user2:password2
```
or encrypted like:
```
user1:$apr1$rja5hy8u$0DN2pENpLk1d4BqgPEho61
user2:$apr1$asfohhn3$WXNtWWEnCMRFkI75J3exy1
```

The same password file can be used for both the web UI and SMTP. 

Note that if you modify your password file while Mailpit is running, then you will need to restart Mailpit.


## Adding basic authentication to web UI

Start Mailpit using the `--ui-auth-file <path-to-file>`


### Setting basic authentication credentials via environment

You can optionally export the `MP_UI_AUTH` environment variable with a space-separated list of your credentials, eg: `MP_UI_AUTH="user1:password1 user2:password2"`.


## Adding SMTP authentication

Start Mailpit using the `--smtp-auth-file <path-to-file>`


### Setting SMTP authentication credientials via environment

You can export the `MP_SMTP_AUTH` environment variable with a space-separated list of your credentials, eg: `MP_UI_AUTH="user1:password1 user2:password2"`.
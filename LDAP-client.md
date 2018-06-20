### LDAP client settings

Lets you configure how to access the LDAP server


| Name                 | required | data type | default value                   | notes                                        |
| -------------------- | -------- | --------- | ------------------------------- | -------------------------------------------- |
| uri                  | yes      | string    |                                 | LDAP server URI                              |
| base_dn              | yes      | string    |                                 | Directory base DN                            |
| bind_dn              | yes      | string    |                                 | Bind DN user                                 |
| secret               | yes      | string    |                                 | Bind DN password                             |
| debug                | no       | enum      | disabled                        | ['disabled', 'basic', 'network', 'extended'] |
| return_error_details | no       | boolean   | False                           | Return LDAP error details in the response    |


&nbsp;

### Example

_settings/ldap.yaml_

```yaml
uri: ldaps://ad.company.com:636
base_dn: ou=stuff,dc=ad,dc=company,dc=com
conn_timeout: 5  # Give up after this many seconds

# Authentication
bind_dn: cn=LDAP Admin,ou=stuff,dc=ad,dc=company,dc=com
secret: bind_password

# Return details about LDAP errors to the client
return_error_details: true
``` 

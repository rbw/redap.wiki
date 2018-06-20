### LDAP container definitions

There are currently two types of LDAP containers: Users and Groups.


| Name                 | required | data type | default value                   | notes                                    |
| -------------------- | -------- | --------- | ------------------------------- | ---------------------------------------- |
| classes              | yes      | list      |                                 | Object classes for this container        |
| relative_dn          | no       | string    |                                 | Relative DN (to base DN)                 |
| required_fields      | no       | list      |                                 | List of required fields on update/insert |

&nbsp;

### Fields

You _must_ define an **ID** field pointing to a **unique LDAP property** (e.g. sAMAccountName) as this is required for Lapdance to function properly. If you fail to do so, configuration validation will fail and the server won't start.


| Name                 | required | data type | default value                   | notes                                    |
| -------------------- | -------- | --------- | ------------------------------- | ---------------------------------------- |
| ldap_name            | yes      | string    |                                 | LDAP attribute name                      |
| type                 | yes      | string    | string                          | Data type                                |

&nbsp;

### Example

_settings/user.yaml_

```yaml
# LDAP Object Classes
classes:
  - user

# Required fields on create/update
required_fields:
  - id
  - name
  - email
  - first_name
  - last_name

# Lapdance-LDAP field mappings
fields:
  id:
    type: string
    ldap_name: sAMAccountName
  name:
    type: string
    ldap_name: cn
  distinguished_name:
    type: string
    ldap_name: distinguishedName
  email:
    type: string
    ldap_name: mail
  last_name:
    type: string
    ldap_name: sn
  first_name:
    type: string
    ldap_name: givenName
  last_logon:
    type: string
    ldap_name: lastLogon
  logon_count:
    type: string
    ldap_name: logonCount
``` 


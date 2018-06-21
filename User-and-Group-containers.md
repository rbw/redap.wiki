### Properties

The User and Group containers are defined using a number of properties:

| Name                 | required | data type | default value   | notes                                    |
|--------------------- | -------- | --------- | --------------- | ---------------------------------------- |
| classes              | yes      | list      |                 | Object classes for this container        |
| relative_dn          | no       | string    |                 | Relative DN (to base DN)                 |
| default_filter       | no       | string    |                 | Default filter applied to all queries    |
| required_fields      | no       | list      | []              | List of required fields on update/insert |
| hidden_fields        | no       | list      | []              | Queryable fields hidden in output        |
| fields               | yes      | list      |                 | Field mappings                           |

&nbsp;

### Fields

You _must_ define an **ID** field pointing at a **unique LDAP property**, e.g. sAMAccountName or uid, as this field is required for Lapdance to function properly. If you fail to do so the server won't start.


| Name                 | required | data type | default value   | notes                    |
| -------------------- | -------- | --------- | --------------- | ------------------------ |
| ldap_name            | yes      | string    |                 | LDAP attribute name      |
| type                 | yes      | string    | string          | Data type                | 

&nbsp;

### Example

_settings/user.yaml_

```yaml
# LDAP Object Classes
classes:
  - top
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


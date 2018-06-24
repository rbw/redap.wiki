### Schemas explained

Schemas allows you to define **what you want** and **how you want it**.

When using a `directory_type`, most of the schema is populated for you—to get started with defaults, simply set a `relative_dn` for User *user.yml* and Group *group.yml*.

**Overrides**

You might want to override some parts of the schema, or roll your own? check out the default profiles to get started with this:

- [Active Directory](https://github.com/rbw0/lapdance/wiki/Active-Directory-Profile)
- [FreeIPA](https://github.com/rbw0/lapdance/wiki/FreeIPA-Profile)

&nbsp;

**Base properties**

| Name                 | required | data type | default value   | notes                                      |
|--------------------- | -------- | --------- | --------------- | ------------------------------------------ |
| classes              | yes      | list      |                 | Object classes for this container          |
| relative_dn          | no       | string    |                 | Relative DN (to base DN)                   |
| default_filter       | no       | string    |                 | Default filter applied to all queries      |
| required_fields      | no       | list      | [ ]             | List of required fields on update/insert   |
| hidden_fields        | no       | list      | [ ]             | Queryable fields hidden in output          |
| fields               | yes      | list      |                 | Mappings, types and constraints for fields |

&nbsp;

### Fields

If defining your own set of `fields`, an '**id**' field with reference `ref` to a unique attribute in the directory is *required*. Additionally, if the `directory-type` is '**ad**', you're required to define a field with reference to the '**cn**' attribute.


| Name           | required | data type | default value   | notes                    |
| -------------- | -------- | --------- | --------------- | ------------------------ |
| ref            | yes      | string    |                 | Directory attribute name |
| type           | yes      | string    | string          | Data type                | 



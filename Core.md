### Core settings


| Name           | required | data type | default value                      | notes                   |
| ---------------| -------- | --------- | ---------------------------------- | ------------------------|
| database_uri   | no       | string    | sqlite+pysqlite:///lapdance.db     | SQLAlchemy database URI |
| auth_type      | no       | enum      | disabled                           | ['api_key', 'disabled'] |


&nbsp;

### Example

_settings/core.yaml_

```yaml
auth_type: api_key
database_uri: 'sqlite+pysqlite:///.db/lapdance.db'
```

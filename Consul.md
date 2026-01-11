# ACL

## Roles

| Name                  | Description                                                | Policies                                                                       |
| --------------------- | ---------------------------------------------------------- | ------------------------------------------------------------------------------ |
| `consul-agent`        | Consul Agent "agent" token role                            | (none, as of yet)                                                              |
| `consul-default`      | Consul Agent "default" token role                          | `[`<br>`  all-node-read`,<br>`  all-service-read`<br>`]`                       |
| `consul-registration` | Consul Agent "config_file_service_registration" token role | (none, as of yet)                                                              |
| `consul-replication`  | Consul Agent "replication" token role                      | (none, as of yet)                                                              |
| `nomad-workload`      |                                                            | `[`<br>`  all-agent-read`,<br>`  global-session`,<br>`  nomad-workload`<br>`]` |


## Policies

| Name               | Description                          | Rules                                                                                                                                                                                                                        |
| ------------------ | ------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `acl-write`        |                                      | `acl = "write"`                                                                                                                                                                                                              |
| `all-agent-read`   | agent:all:read                       | `agent_prefix "" {`<br>`  policy = "read"`<br>`}`                                                                                                                                                                            |
| `all-key-read`     |                                      | `key_prefix "" {`<br>`  policy = "read"`<br>`}`                                                                                                                                                                              |
| `all-node-read`    | node:all:read                        | `node_prefix "" {`<br>`  policy = "read"`<br>`}`                                                                                                                                                                             |
| `all-service-read` | service:all:read                     | `service_prefix "" {`<br>`  policy = "read"`<br>`}`                                                                                                                                                                          |
| `consul-api`       |                                      | `node_prefix "consul-api-" {`<br>`  policy = "write"`<br>`}`                                                                                                                                                                 |
| `global-session`   | Allow creating a session on any node | `session_prefix "" {`<br>`  policy = "write"`<br>`}`                                                                                                                                                                         |
| `nomad-client`     | Nomad Client Policy                  | `agent_prefix "" {`<br>`  policy = "read"`<br>`}`<br><br>`node_prefix "" {`<br>`  policy = "read"`<br>`}`<br><br>`service_prefix "" {`<br>`  policy = "write"`<br>`}`<br><br>`key_prefix "" {`<br>`  policy = "read"`<br>`}` |
| `nomad-server`     | Nomad Server Policy                  | `agent_prefix "" {`<br>`  policy = "read"`<br>`}`<br><br>`node_prefix "" {`<br>`  policy = "read"`<br>`}`<br><br>`service_prefix "" {`<br>`  policy = "write"`<br>`}`<br><br>`acl = "write"`                                 |
| `nomad-workload`   | Common Nomad workload policy         | `key "autohostpattern" {`<br>`  policy = "read"`<br>`}`                                                                                                                                                                      |

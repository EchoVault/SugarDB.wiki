EchoVault aims to be highly configurable. It provides the following configuration options to you:

Flag: `--config`<br/>
Type: `string/path`<br/>
Description: The file path for the server configuration. A JSON or YAML file can be used for server configuration. You can combine CLI flags and config files, but remember that config files override CLI flags. The config file will be prioritised if you have the same config option in the CLI flags and the config file.

Flag: `--port`
Type: `integer`
Description: The port on which to listen to client connections. The default is `7480`.

Flag: `--bind-addr`
Type: `string`
Description: Specify the IP address to which the listener is bound.

Flag: `--require-pass`
Type: `boolean`
Description: Determines whether the server should require a password for the default user before allowing commands. The default is `false`. If this option is provided, it must be accompanied by the `--password` config.

Flag: `--password`
Type: `string`
Description: The password used to authorize the default user to run commands. This flag should be provided alongside the `--require-pass` flag.

Flag: `--tls`
Type: `boolean`
Description: Require a TLS connection with a client. The default is `false`.

Flag: `mtls`
Type: `boolean`
Description: Require mTLS connection with client. It is useful when the client needs to be verified as well as the server. If `--tls` and `mtls` are provided, `--mtls` will take higher priority. The default is `false`.

Flag: `--cert-key-pair`
Type: `string`
Description: The cert/key pair used by the server to authenticate itself to the client when using TLS or mTLS. This flag can be provided multiple times with multiple cert/key pairs. This is a comma-separated string in the following format: `<path-to-cert>,<path-to-key>`,

Flag: `--client-ca`
Type: `string`
Description: The path to the RootCA used to verify client certs when the `--mtls` flag is provided to enable verifying the client. This flag can be passed multiple times with paths to multiple client RootCAs.

Flag: `--server-id`
Type: `string`
Description: If this node is going to be part of a raft replication cluster, then this flag provides the server id to use within the cluster configuration. This ID must be unique to all the other nodes' IDs in the cluster.

Flag: `--join-addr`
Type: `string`
Description: When adding a node to a replication cluster, this is the address and port of any cluster member. The current node will use this to request permission to join the cluster. The format of this flag is `<ip-address>:<memberlist-port>`.

Flag: `--raft-port`
Type: `integer`
Description: If starting a node in a raft replication cluster, this port will be used for communication between nodes on the raft layer. The default is `7481`.

Flag: `--memebrlist-port`
Type: `integer`
Description. If starting a node in a replication cluster, this port is used for communication between nodes on the memberlist layer. The default is `7946`.

Flag: `--in-memory`
Type: `boolean`
Description: If starting a node in a raft replication cluster, this directs the raft layer to store logs and snapshots in memory. Only recommended in test mode. Default is `false`.

Flag: `--data-dir`
Type: `string`
Description: The directory for storing Append-Only Logs, Write Ahead Logs, and Snapshots. The default is `/var/lib/echovault`

Flag: `--bootstrap-cluster`
Type: `boolean`
Description: Whether to initialize a new replication cluster with this node as the leader. The default is `false`.

Flag: `--acl-config`
Type: `string`
Description: The file path for the ACL layer config file. The ACL configuration file can be a YAML or JSON file.

Flag: `--snapshot-threshold`
Type: `integer`
Description: The number of write commands required to trigger a snapshot. The default is `1,000`

Flag: `--snapshot-interval`
Type: `string`
Description: The interval between snapshots. You can provide a parseable time format such as `30m45s` or `1h45m`. The default is 5 minutes.

Flag: `--restore-snapshot`
Type: `boolean`
Description: Determines whether to restore from a snapshot on startup. The default is `false`.

Flag: `--restore-aof`
Type: `boolean`
Description: Determines whether to restore from an aof file on startup. If both this flag and `--restore-snapshot` are provided. This flag will take higher priority.





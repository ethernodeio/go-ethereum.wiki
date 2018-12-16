# mlog API

### Quick links

- [Line reference](#lines-reference)

### Overview

`mlog` stands for "machine logging." To read the spec for mlog implementation
and documenation, please visit the [mlog spec](./mlog-Spec) page.

WARNING: it's an experimental feature at this moment. log structure can be changed in near future

mlog has the following option flags:

- `--mlog` (default:`off`): enables mlog and specifies the format in which mlog lines should be structured; possible format values are `kv` (key-value), `json`, and `plain` (same as key-value, but with just values). Using any format value will enable mlog.
- `--mlog-dir` (default: `<datadir>/<chain-identity>/mlogs`): directory to hold mlogs
- `--mlog-components` (default: all available): comma-separated list of components which should be logged. For a list of available components, please see the [line reference section](#lines-reference). In order to use this flag to disable components, use a single `!` prefix before listing components to be excluded from the default list, eg. `--mlog-components=!discover,server` disables only the discover and server components, leaving the rest enabled.
Machine logging is _disabled_ by default. To enable it, use `--mlog=[kv|json|plain]`.


### Directory and files

Machine log files are automatically generated in the `/mlogs` subdirectory of the chain data directory of the running geth instance, for example:

```
$HOME/Library/EthereumClassic/mainnet/mlogs/
```

To customize this location, use `--mlog-dir=/path/to/mlogs`, where `/path/to/mlogs` may be an absolute or relative path to a directory. This directory will be created if it doesn't exist.

Machine log file names include context and time information. The latest
mlog file will be symlinked as `<programname>.log`. For example:

```
-rw-r--r-- 1 ia staff  22K Mar  6 13:39 geth.mlog.yANl.20180306-133841.90181.log
-rw-r--r-- 1 ia staff  17K Mar  6 13:52 geth.mlog.xjrm.20180306-135219.92948.log
-rw-r--r-- 1 ia staff  44M Mar  7 13:43 geth.mlog.UXKo.20180307-133949.19013.log
-rw-r--r-- 1 ia staff 4.0M Mar  8 00:35 geth.mlog.XVlB.20180308-003542.55744.log
-rw-r--r-- 1 ia staff 4.0M Mar  8 00:36 geth.mlog.XVlB.20180308-003628.56020.log
lrwxr-xr-x 1 ia staff   40 Mar  8 00:36 geth.log -> geth.mlog.XVlB.20180308-003644.56179.log
-rw-r--r-- 1 ia staff 4.0M Mar  8 00:36 geth.mlog.XVlB.20180308-003644.56179.log
```

Log files are automatically rotated when they reach approximately 3 megabytes in size,
and a new file is generated each time geth is started.

In the example above, `XVlB` and `UXKo` are "session" identifiers. A new session identifier is created each time geth starts, and the session identifier value is included in each log line.


### Line structure

A line is the result of a single event in the go-ethereum protocol.

There are __three__ available formats:

- Plain
- Key-value (aka _kv_): default
- JSON

#### Key-value & Plain

Lines are organized with a common structure:
2018/03/13 22:36:48 [fetcher] session=itoi FETCHER DISCARD ANNOUNCEMENT announcement.origin=$STRING announcement.number=$INT announcement.hash=$STRING announcement.distance=$INT

```
$DATE $TIME [$cmp] RECEIVER VERB SUBJECT <SESSION_ID> $RECEIVER:DETAIL $RECEIVER:DETAIL $SUBJECT:DETAIL $SUBJECT:DETAIL
```

where the number and types of details vary for different lines.

For example:
```
2018/03/13 22:40:35 [miner] REMOTE_AGENT SUBMIT WORK session=ksJR work.nonce=$INT work.mix_digest=$STRING work.hash=$STRING work.exists=$BOOL
```

_Note_: In this documentation, line variable names which represent dynamic values (eg. `$STRING`)
are prefixed with `$`, while _constant_ values (eg. `SEND`) are _not_ prefixed.

Line structure can be understood in three parts:

__Header__: `2017-08-24T17:17:39Z [discover]`

The first value is the __date__ in UTC ISO8601 format; `%Y-%m-%dT%H:%M:%SZ`.

The second value is the trace __component__ calling the log. The component name will always be in brackets. Header structure is the same for all `kv` and `plain` lines, but is excluded from `json`-formatted lines.

__Fingerprint__: `PING HANDLE FROM <SESSION_ID>`

lines are referred to and organized by their unique fingerprint pattern: `RECEIVER VERB SUBJECT`.
For `json`-formatted lines, this pattern will be present within the logged json objects as
`"event": "receiver.subject.verb"`.

The session id can be used to deduce the identity


__Details__: `123.45.67.89:30303 7909d51011d8a153 252`

All DETAIL values that may contain spaces are wrapped in quotes, eg. `disconnect.reason="Disconnect requested"`.

If formatting is set to __key-value__, DETAILS will include `owner.key=$SOMEVALUE`, eg:

```
from.udp_address=123.45.67.89:30303 from.id=7909d51011d8a153 ping.bytes_transferred=252
```

An example configuration for parsing key-value logs using Filebeat with an ELK (Elasticsearch, Logstash, Kibana) stack might look something like this:

```yml
# filebeath.geth.mlog.json
filebeat.prospectors:
- input_type: log
  paths:
  # can also use wildcards, eg. *.log
    - /Users/ia/Library/EthereumClassic/mlogs/geth.log
  symlinks: true
output.logstash:
  hosts: ["localhost:5043"]
```

```conf
# logstash-kv.conf
input {
    beats {
        port => "5043"
    }
}
filter {
    date {
        match => [ "logdate", "yyyy-MM-ddTHH:mm:ssZ"]
    }
    grok {
        match => { "message" => "\[%{WORD:component}\] %{WORD:receiver} %{WORD:verb} %{WORD:subject}" }
    }
    mutate {
        convert => {
            "SERVER.PEER_COUNT" => "integer"
        }
    }
}
output {
    stdout { }
    elasticsearch {
        hosts => "localhost:9200"
    }
}
```


#### JSON

Each line logged in JSON format contains a single JSON object, and _is not_ prefixed by a timestamp or component prefix. For example:

```json
{"component":"miner","event":"remote_agent.submit.work","session":"ksJR","ts":"2018-03-13T22:40:35.211296749+09:00","work.exists":true,"work.hash":"string","work.mix_digest":"string","work.nonce":0}
```

__Additional keys__

Each JSON-formatted line contains two additional keys:

- `"event"`: the 'fingerprint' of the line event. This, for example, may be used as the `json.event_key` value for Logstash.
- `"ts"`: the timestamp of the event. Note that this is the time at which the event was logged,
not the time at which the line may be ingested by a log parsing program. The value will be in the form `2017-08-10T15:20:11.294317237-05:00`.


__Flatness__

The JSON line details should be as "flat" as possible; instead of presenting:

```json
{"node": {"ip": "1234asdf", "port": 3333}}
```

the line will prefer a format like:

```json
{"node.ip": "1234asdf", "node.port": 3333}
```

An example configuration for parsing JSON logs using Filebeat with an ELK (Elasticsearch, Logstash, Kibana) stack might look something like this:

```yml
# filebeat.geth.mlog.json.yml
filebeat.prospectors:
- input_type: log
  paths:
    - /Users/ia/Library/EthereumClassic/mlogs/geth.log
  symlinks: true
  json.message_key: event
  json.keys_under_root: true
output.logstash:
  hosts: ["localhost:5043"]
```

```conf
# logstash-json.conf
input {
    beats {
        port => "5043"
    }
}
output {
    stdout { }
    elasticsearch {
        hosts => "localhost:9200"
    }
}
```

# Lines reference

| Component | Description |
| --- | --- |
| discover | The discover component handles low-level peer discovery requests. |
| blockchain | The blockchain component tracks block and chain insertions into the chaindb during import and sync. |
| headerchain | The headerchain component tracks header chain insertions into the chaindb during import and sync. Compared to `blockchain` component, it is useful when analyzing `--fast` sync progress. |
| server | The server component tracks peer-to-peer registrations. |
| miner | The miner component tracks mining actions, including uncle and transaction commits. |
| state | The state component tracks address creation and balance changes. |
| txpool | The txpool component tracks the addition and validation of transactions. |
| client | The client component is called once on startup and once on a catchable shutdown. On start, client and environment information is provided. |
| wire | The wire component describes the DEVp2p protocol processes for establishing peer connections and sending and requesting block data. |


[headerchain]

- [headerchain.write.header](#headerchain-write-header)
- [headerchain.insert.headers](#headerchain-insert-headers)

[txpool]

- [txpool.add.tx](#txpool-add-tx)
- [txpool.validate.tx](#txpool-validate-tx)

[wire]

- [wire.send.status](#wire-send-status)
- [wire.receive.status](#wire-receive-status)
- [wire.send.newblockhashes](#wire-send-newblockhashes)
- [wire.receive.newblockhashes](#wire-receive-newblockhashes)
- [wire.send.txs](#wire-send-txs)
- [wire.receive.txs](#wire-receive-txs)
- [wire.send.getblockheaders](#wire-send-getblockheaders)
- [wire.receive.getblockheaders](#wire-receive-getblockheaders)
- [wire.send.blockheaders](#wire-send-blockheaders)
- [wire.receive.blockheaders](#wire-receive-blockheaders)
- [wire.send.getblockbodies](#wire-send-getblockbodies)
- [wire.receive.getblockbodies](#wire-receive-getblockbodies)
- [wire.send.newblock](#wire-send-newblock)
- [wire.receive.newblock](#wire-receive-newblock)
- [wire.send.getnodedata](#wire-send-getnodedata)
- [wire.receive.getnodedata](#wire-receive-getnodedata)
- [wire.send.nodedata](#wire-send-nodedata)
- [wire.receive.nodedata](#wire-receive-nodedata)
- [wire.send.getreceipts](#wire-send-getreceipts)
- [wire.receive.getreceipts](#wire-receive-getreceipts)
- [wire.send.receipts](#wire-send-receipts)
- [wire.receive.receipts](#wire-receive-receipts)
- [wire.receive.invalid](#wire-receive-invalid)

[discover]

- [ping.handle.from](#ping-handle-from)
- [ping.send.to](#ping-send-to)
- [pong.handle.from](#pong-handle-from)
- [pong.send.to](#pong-send-to)
- [findnode.handle.from](#findnode-handle-from)
- [findnode.send.to](#findnode-send-to)
- [neighbors.handle.from](#neighbors-handle-from)
- [neighbors.send.to](#neighbors-send-to)

[state]

- [state.create.object](#state-create-object)
- [state.add_balance.object](#state-add_balance-object)
- [state.sub_balance.object](#state-sub_balance-object)

[blockchain]

- [blockchain.write.block](#blockchain-write-block)
- [blockchain.insert.blocks](#blockchain-insert-blocks)

[client]

- [client.start.session](#client-start-session)
- [client.stop.session](#client-stop-session)

[miner]

- [miner.start.coinbase](#miner-start-coinbase)
- [miner.stop.coinbase](#miner-stop-coinbase)
- [miner.commit_work.block](#miner-commit_work-block)
- [miner.commit.uncle](#miner-commit-uncle)
- [miner.commit.tx](#miner-commit-tx)
- [miner.mine.block](#miner-mine-block)
- [miner.confirm_mined.block](#miner-confirm_mined-block)
- [remote_agent.submit.work](#remote_agent-submit-work)

[server]

- [server.add.peer](#server-add-peer)
- [server.remove.peer](#server-remove-peer)

[downloader]

- [downloader.register.peer](#downloader-register-peer)
- [downloader.unregister.peer](#downloader-unregister-peer)
- [downloader.tune.qos](#downloader-tune-qos)
- [downloader.start.sync](#downloader-start-sync)
- [downloader.stop.sync](#downloader-stop-sync)

[fetcher]

- [fetcher.discard.announcement](#fetcher-discard-announcement)

----

#### SERVER ADD PEER
Called once when a peer is added.

__Key value__:
```
2018/03/13 22:49:16 [server] SERVER ADD PEER session=DmHw server.peer_count=$INT peer.id=$STRING peer.remote_addr=$STRING peer.remote_version=$STRING
```

__JSON__:
```json
{"component":"server","event":"server.add.peer","peer.id":"string","peer.remote_addr":"string","peer.remote_version":"string","server.peer_count":0,"session":"DmHw","ts":"2018-03-13T22:49:16.215917743+09:00"}
```

__Plain__:
```
2018/03/13 22:49:16 [server] SERVER ADD PEER DmHw $INT $STRING $STRING $STRING
```

_4 detail values_:

- `server.peer_count`: $INT
- `peer.id`: $STRING
- `peer.remote_addr`: $STRING
- `peer.remote_version`: $STRING


----

#### SERVER REMOVE PEER
Called once when a peer is removed.

__Key value__:
```
2018/03/13 22:49:16 [server] SERVER REMOVE PEER session=DmHw server.peer_count=$INT peer.id=$STRING remove.reason=$QUOTEDSTRING
```

__JSON__:
```json
{"component":"server","event":"server.remove.peer","peer.id":"string","remove.reason":"string with spaces","server.peer_count":0,"session":"DmHw","ts":"2018-03-13T22:49:16.216132884+09:00"}
```

__Plain__:
```
2018/03/13 22:49:16 [server] SERVER REMOVE PEER DmHw $INT $STRING $QUOTEDSTRING
```

_3 detail values_:

- `server.peer_count`: $INT
- `peer.id`: $STRING
- `remove.reason`: $QUOTEDSTRING


----

#### DOWNLOADER REGISTER PEER
Called when the downloader registers a peer.

__Key value__:
```
2018/03/13 22:49:16 [downloader] DOWNLOADER REGISTER PEER session=DmHw peer.id=$STRING peer.version=$INT register.error=$STRING_OR_NULL
```

__JSON__:
```json
{"component":"downloader","event":"downloader.register.peer","peer.id":"string","peer.version":0,"register.error":null,"session":"DmHw","ts":"2018-03-13T22:49:16.216190528+09:00"}
```

__Plain__:
```
2018/03/13 22:49:16 [downloader] DOWNLOADER REGISTER PEER DmHw $STRING $INT $STRING_OR_NULL
```

_3 detail values_:

- `peer.id`: $STRING
- `peer.version`: $INT
- `register.error`: $STRING_OR_NULL


----

#### DOWNLOADER UNREGISTER PEER
Called when the downloader unregisters a peer.

__Key value__:
```
2018/03/13 22:49:16 [downloader] DOWNLOADER UNREGISTER PEER session=DmHw peer.id=$STRING unregister.error=$STRING_OR_NULL
```

__JSON__:
```json
{"component":"downloader","event":"downloader.unregister.peer","peer.id":"string","session":"DmHw","ts":"2018-03-13T22:49:16.216232257+09:00","unregister.error":null}
```

__Plain__:
```
2018/03/13 22:49:16 [downloader] DOWNLOADER UNREGISTER PEER DmHw $STRING $STRING_OR_NULL
```

_2 detail values_:

- `peer.id`: $STRING
- `unregister.error`: $STRING_OR_NULL


----

#### DOWNLOADER TUNE QOS
Called at intervals to gather peer latency statistics. Estimates request round trip time.

RTT reports the estimated Request Round Trip time, confidence is measures from 0-1 (1 is ultimately confidenct),
and TTL reports the Timeout Allowance for a single downloader request to finish within.

__Key value__:
```
2018/03/13 22:49:16 [downloader] DOWNLOADER TUNE QOS session=DmHw qos.rtt=$DURATION qos.confidence=$NUMBER qos.ttl=$DURATION
```

__JSON__:
```json
{"component":"downloader","event":"downloader.tune.qos","qos.confidence":null,"qos.rtt":63042000000,"qos.ttl":63042000000,"session":"DmHw","ts":"2018-03-13T22:49:16.216268577+09:00"}
```

__Plain__:
```
2018/03/13 22:49:16 [downloader] DOWNLOADER TUNE QOS DmHw $DURATION $NUMBER $DURATION
```

_3 detail values_:

- `qos.rtt`: $DURATION
- `qos.confidence`: $NUMBER
- `qos.ttl`: $DURATION


----

#### DOWNLOADER START SYNC
Called when the downloader initiates synchronisation with a peer.

__Key value__:
```
2018/03/13 22:49:16 [downloader] DOWNLOADER START SYNC session=DmHw downloader.mode=$STRING sync.peer_id=$STRING sync.peer_name=$STRING sync.peer_version=$NUMBER sync.hash=$STRING sync.td=$BIGINT
```

__JSON__:
```json
{"component":"downloader","downloader.mode":"string","event":"downloader.start.sync","session":"DmHw","sync.hash":"string","sync.peer_id":"string","sync.peer_name":"string","sync.peer_version":null,"sync.td":0,"ts":"2018-03-13T22:49:16.216326651+09:00"}
```

__Plain__:
```
2018/03/13 22:49:16 [downloader] DOWNLOADER START SYNC DmHw $STRING $STRING $STRING $NUMBER $STRING $BIGINT
```

_6 detail values_:

- `downloader.mode`: $STRING
- `sync.peer_id`: $STRING
- `sync.peer_name`: $STRING
- `sync.peer_version`: $NUMBER
- `sync.hash`: $STRING
- `sync.td`: $BIGINT


----

#### DOWNLOADER STOP SYNC
Called when the downloader terminates synchronisation with a peer. If ERROR is null, synchronisation was sucessful.

__Key value__:
```
2018/03/13 22:49:16 [downloader] DOWNLOADER STOP SYNC session=DmHw downloader.mode=$STRING sync.peer_id=$STRING sync.peer_name=$STRING sync.peer_version=$NUMBER sync.peer_hash=$STRING sync.peer_td=$BIGINT sync.pivot=$NUMBER sync.origin=$NUMBER sync.height=$NUMBER sync.elapsed=$DURATION sync.err=$STRING_OR_NULL
```

__JSON__:
```json
{"component":"downloader","downloader.mode":"string","event":"downloader.stop.sync","session":"DmHw","sync.elapsed":63042000000,"sync.err":null,"sync.height":null,"sync.origin":null,"sync.peer_hash":"string","sync.peer_id":"string","sync.peer_name":"string","sync.peer_td":0,"sync.peer_version":null,"sync.pivot":null,"ts":"2018-03-13T22:49:16.21640055+09:00"}
```

__Plain__:
```
2018/03/13 22:49:16 [downloader] DOWNLOADER STOP SYNC DmHw $STRING $STRING $STRING $NUMBER $STRING $BIGINT $NUMBER $NUMBER $NUMBER $DURATION $STRING_OR_NULL
```

_11 detail values_:

- `downloader.mode`: $STRING
- `sync.peer_id`: $STRING
- `sync.peer_name`: $STRING
- `sync.peer_version`: $NUMBER
- `sync.peer_hash`: $STRING
- `sync.peer_td`: $BIGINT
- `sync.pivot`: $NUMBER
- `sync.origin`: $NUMBER
- `sync.height`: $NUMBER
- `sync.elapsed`: $DURATION
- `sync.err`: $STRING_OR_NULL


----

#### FETCHER DISCARD ANNOUNCEMENT
Called when a block announcement is discarded.

__Key value__:
```
2018/03/13 22:49:16 [fetcher] FETCHER DISCARD ANNOUNCEMENT session=DmHw announcement.origin=$STRING announcement.number=$INT announcement.hash=$STRING announcement.distance=$INT
```

__JSON__:
```json
{"announcement.distance":0,"announcement.hash":"string","announcement.number":0,"announcement.origin":"string","component":"fetcher","event":"fetcher.discard.announcement","session":"DmHw","ts":"2018-03-13T22:49:16.216495951+09:00"}
```

__Plain__:
```
2018/03/13 22:49:16 [fetcher] FETCHER DISCARD ANNOUNCEMENT DmHw $STRING $INT $STRING $INT
```

_4 detail values_:

- `announcement.origin`: $STRING
- `announcement.number`: $INT
- `announcement.hash`: $STRING
- `announcement.distance`: $INT


----

#### MINER START COINBASE
Called once when the miner starts.

__Key value__:
```
2018/03/13 22:49:16 [miner] MINER START COINBASE session=DmHw coinbase.address=$STRING miner.threads=$INT
```

__JSON__:
```json
{"coinbase.address":"string","component":"miner","event":"miner.start.coinbase","miner.threads":0,"session":"DmHw","ts":"2018-03-13T22:49:16.216546001+09:00"}
```

__Plain__:
```
2018/03/13 22:49:16 [miner] MINER START COINBASE DmHw $STRING $INT
```

_2 detail values_:

- `coinbase.address`: $STRING
- `miner.threads`: $INT


----

#### MINER STOP COINBASE
Called once when the miner stops.

__Key value__:
```
2018/03/13 22:49:16 [miner] MINER STOP COINBASE session=DmHw coinbase.address=$STRING miner.threads=$INT
```

__JSON__:
```json
{"coinbase.address":"string","component":"miner","event":"miner.stop.coinbase","miner.threads":0,"session":"DmHw","ts":"2018-03-13T22:49:16.216581074+09:00"}
```

__Plain__:
```
2018/03/13 22:49:16 [miner] MINER STOP COINBASE DmHw $STRING $INT
```

_2 detail values_:

- `coinbase.address`: $STRING
- `miner.threads`: $INT


----

#### MINER COMMIT_WORK BLOCK
Called when the miner commits new work on a block.

__Key value__:
```
2018/03/13 22:49:16 [miner] MINER COMMIT_WORK BLOCK session=DmHw block.number=$BIGINT commit_work.txs_count=$INT commit_work.uncles_count=$INT commit_work.time_elapsed=$DURATION
```

__JSON__:
```json
{"block.number":0,"commit_work.time_elapsed":63042000000,"commit_work.txs_count":0,"commit_work.uncles_count":0,"component":"miner","event":"miner.commit_work.block","session":"DmHw","ts":"2018-03-13T22:49:16.216622787+09:00"}
```

__Plain__:
```
2018/03/13 22:49:16 [miner] MINER COMMIT_WORK BLOCK DmHw $BIGINT $INT $INT $DURATION
```

_4 detail values_:

- `block.number`: $BIGINT
- `commit_work.txs_count`: $INT
- `commit_work.uncles_count`: $INT
- `commit_work.time_elapsed`: $DURATION


----

#### MINER COMMIT UNCLE
Called when the miner commits an uncle.
If $COMMIT_UNCLE is non-nil, uncle is not committed.

__Key value__:
```
2018/03/13 22:49:16 [miner] MINER COMMIT UNCLE session=DmHw uncle.block_number=$BIGINT uncle.hash=$STRING commit.error=$STRING_OR_NULL
```

__JSON__:
```json
{"commit.error":null,"component":"miner","event":"miner.commit.uncle","session":"DmHw","ts":"2018-03-13T22:49:16.216669913+09:00","uncle.block_number":0,"uncle.hash":"string"}
```

__Plain__:
```
2018/03/13 22:49:16 [miner] MINER COMMIT UNCLE DmHw $BIGINT $STRING $STRING_OR_NULL
```

_3 detail values_:

- `uncle.block_number`: $BIGINT
- `uncle.hash`: $STRING
- `commit.error`: $STRING_OR_NULL


----

#### MINER COMMIT TX
Called when the miner commits (or attempts to commit) a transaction.
If $COMMIT.ERROR is non-nil, the transaction is not committed.

__Key value__:
```
2018/03/13 22:49:16 [miner] MINER COMMIT TX session=DmHw commit.block_number=$BIGINT tx.hash=$STRING commit.error=$STRING
```

__JSON__:
```json
{"commit.block_number":0,"commit.error":"string","component":"miner","event":"miner.commit.tx","session":"DmHw","ts":"2018-03-13T22:49:16.216711317+09:00","tx.hash":"string"}
```

__Plain__:
```
2018/03/13 22:49:16 [miner] MINER COMMIT TX DmHw $BIGINT $STRING $STRING
```

_3 detail values_:

- `commit.block_number`: $BIGINT
- `tx.hash`: $STRING
- `commit.error`: $STRING


----

#### MINER MINE BLOCK
Called when the miner has mined a block.
$BLOCK.STATUS will be either 'stale' or 'wait_confirm'. $BLOCK.WAIT_CONFIRM is an integer
specifying _n_ blocks to wait for confirmation based on block depth, relevant only for when $BLOCK.STATUS is 'wait_confirm'.

__Key value__:
```
2018/03/13 22:49:16 [miner] MINER MINE BLOCK session=DmHw block.number=$BIGINT block.hash=$STRING block.status=$STRING block.wait_confirm=$INT
```

__JSON__:
```json
{"block.hash":"string","block.number":0,"block.status":"string","block.wait_confirm":0,"component":"miner","event":"miner.mine.block","session":"DmHw","ts":"2018-03-13T22:49:16.216793655+09:00"}
```

__Plain__:
```
2018/03/13 22:49:16 [miner] MINER MINE BLOCK DmHw $BIGINT $STRING $STRING $INT
```

_4 detail values_:

- `block.number`: $BIGINT
- `block.hash`: $STRING
- `block.status`: $STRING
- `block.wait_confirm`: $INT


----

#### MINER CONFIRM_MINED BLOCK
Called once to confirm the miner has mined a block _n_ blocks back,
where _n_ refers to the $BLOCK.WAIT_CONFIRM value from MINER MINE BLOCK.
This is only a logging confirmation message, and is not related to work done.

__Key value__:
```
2018/03/13 22:49:16 [miner] MINER CONFIRM_MINED BLOCK session=DmHw block.number=$INT
```

__JSON__:
```json
{"block.number":0,"component":"miner","event":"miner.confirm_mined.block","session":"DmHw","ts":"2018-03-13T22:49:16.216848548+09:00"}
```

__Plain__:
```
2018/03/13 22:49:16 [miner] MINER CONFIRM_MINED BLOCK DmHw $INT
```

_1 detail values_:

- `block.number`: $INT


----

#### REMOTE_AGENT SUBMIT WORK
Called when a remote agent submits work to the miner. Note that this method only
acknowledges that work was indeed submitted, but does not confirm nor deny that the PoW was correct.

__Key value__:
```
2018/03/13 22:49:16 [miner] REMOTE_AGENT SUBMIT WORK session=DmHw work.nonce=$INT work.mix_digest=$STRING work.hash=$STRING work.exists=$BOOL
```

__JSON__:
```json
{"component":"miner","event":"remote_agent.submit.work","session":"DmHw","ts":"2018-03-13T22:49:16.216885476+09:00","work.exists":true,"work.hash":"string","work.mix_digest":"string","work.nonce":0}
```

__Plain__:
```
2018/03/13 22:49:16 [miner] REMOTE_AGENT SUBMIT WORK DmHw $INT $STRING $STRING $BOOL
```

_4 detail values_:

- `work.nonce`: $INT
- `work.mix_digest`: $STRING
- `work.hash`: $STRING
- `work.exists`: $BOOL


----

#### STATE CREATE OBJECT
Called once when a state object is created.
$OBJECT.NEW is the address of the newly-created object.
If there was an existing account with the same address, it is overwritten and its address returned as the $OBJECT.PREV value.

__Key value__:
```
2018/03/13 22:49:16 [state] STATE CREATE OBJECT session=DmHw object.new=$STRING object.prev=$STRING
```

__JSON__:
```json
{"component":"state","event":"state.create.object","object.new":"string","object.prev":"string","session":"DmHw","ts":"2018-03-13T22:49:16.216935462+09:00"}
```

__Plain__:
```
2018/03/13 22:49:16 [state] STATE CREATE OBJECT DmHw $STRING $STRING
```

_2 detail values_:

- `object.new`: $STRING
- `object.prev`: $STRING


----

#### STATE ADD_BALANCE OBJECT
Called once when the balance of an account (state object) is added to.

__Key value__:
```
2018/03/13 22:49:16 [state] STATE ADD_BALANCE OBJECT session=DmHw object.address=$STRING object.nonce=$INT object.balance=$BIGINT add_balance.amount=$BIGINT
```

__JSON__:
```json
{"add_balance.amount":0,"component":"state","event":"state.add_balance.object","object.address":"string","object.balance":0,"object.nonce":0,"session":"DmHw","ts":"2018-03-13T22:49:16.21697696+09:00"}
```

__Plain__:
```
2018/03/13 22:49:16 [state] STATE ADD_BALANCE OBJECT DmHw $STRING $INT $BIGINT $BIGINT
```

_4 detail values_:

- `object.address`: $STRING
- `object.nonce`: $INT
- `object.balance`: $BIGINT
- `add_balance.amount`: $BIGINT


----

#### STATE SUB_BALANCE OBJECT
Called once when the balance of an account (state object) is subtracted from.

__Key value__:
```
2018/03/13 22:49:16 [state] STATE SUB_BALANCE OBJECT session=DmHw object.address=$STRING object.nonce=$INT object.balance=$BIGINT sub_balance.amount=$BIGINT
```

__JSON__:
```json
{"component":"state","event":"state.sub_balance.object","object.address":"string","object.balance":0,"object.nonce":0,"session":"DmHw","sub_balance.amount":0,"ts":"2018-03-13T22:49:16.217022258+09:00"}
```

__Plain__:
```
2018/03/13 22:49:16 [state] STATE SUB_BALANCE OBJECT DmHw $STRING $INT $BIGINT $BIGINT
```

_4 detail values_:

- `object.address`: $STRING
- `object.nonce`: $INT
- `object.balance`: $BIGINT
- `sub_balance.amount`: $BIGINT


----

#### BLOCKCHAIN WRITE BLOCK
Called when a single block is written to the chain database.
A STATUS of NONE means it was written _without_ any abnormal chain event, such as a split.

__Key value__:
```
2018/03/13 22:49:16 [blockchain] BLOCKCHAIN WRITE BLOCK session=DmHw write.status=$STRING write.error=$STRING_OR_NULL block.number=$BIGINT block.hash=$STRING block.size=$INT64 block.transactions_count=$INT block.gas_used=$BIGINT block.coinbase=$STRING block.time=$BIGINT block.difficulty=$BIGINT block.uncles=$INT block.received_at=$BIGINT block.diff_parent_time=$BIGINT
```

__JSON__:
```json
{"block.coinbase":"string","block.diff_parent_time":0,"block.difficulty":0,"block.gas_used":0,"block.hash":"string","block.number":0,"block.received_at":0,"block.size":null,"block.time":0,"block.transactions_count":0,"block.uncles":0,"component":"blockchain","event":"blockchain.write.block","session":"DmHw","ts":"2018-03-13T22:49:16.217079047+09:00","write.error":null,"write.status":"string"}
```

__Plain__:
```
2018/03/13 22:49:16 [blockchain] BLOCKCHAIN WRITE BLOCK DmHw $STRING $STRING_OR_NULL $BIGINT $STRING $INT64 $INT $BIGINT $STRING $BIGINT $BIGINT $INT $BIGINT $BIGINT
```

_13 detail values_:

- `write.status`: $STRING
- `write.error`: $STRING_OR_NULL
- `block.number`: $BIGINT
- `block.hash`: $STRING
- `block.size`: $INT64
- `block.transactions_count`: $INT
- `block.gas_used`: $BIGINT
- `block.coinbase`: $STRING
- `block.time`: $BIGINT
- `block.difficulty`: $BIGINT
- `block.uncles`: $INT
- `block.received_at`: $BIGINT
- `block.diff_parent_time`: $BIGINT


----

#### BLOCKCHAIN INSERT BLOCKS
Called when a chain of blocks is inserted into the chain database.

__Key value__:
```
2018/03/13 22:49:16 [blockchain] BLOCKCHAIN INSERT BLOCKS session=DmHw blocks.count=$INT blocks.queued=$INT blocks.ignored=$INT blocks.transactions_count=$INT blocks.last_number=$BIGINT blocks.first_hash=$STRING blocks.last_hash=$STRING insert.time=$DURATION
```

__JSON__:
```json
{"blocks.count":0,"blocks.first_hash":"string","blocks.ignored":0,"blocks.last_hash":"string","blocks.last_number":0,"blocks.queued":0,"blocks.transactions_count":0,"component":"blockchain","event":"blockchain.insert.blocks","insert.time":63042000000,"session":"DmHw","ts":"2018-03-13T22:49:16.217214043+09:00"}
```

__Plain__:
```
2018/03/13 22:49:16 [blockchain] BLOCKCHAIN INSERT BLOCKS DmHw $INT $INT $INT $INT $BIGINT $STRING $STRING $DURATION
```

_8 detail values_:

- `blocks.count`: $INT
- `blocks.queued`: $INT
- `blocks.ignored`: $INT
- `blocks.transactions_count`: $INT
- `blocks.last_number`: $BIGINT
- `blocks.first_hash`: $STRING
- `blocks.last_hash`: $STRING
- `insert.time`: $DURATION


----

#### CLIENT START SESSION
Called when the geth client starts up.

__Key value__:
```
2018/03/13 22:49:16 [client] CLIENT START SESSION session=DmHw client.server_id=$STRING client.server_name=$STRING client.server_enode=$STRING client.server_ip=$STRING client.server_maxpeers=$INT client.config_chainname=$QUOTEDSTRING client.config_chainid=$INT client.config_network=$INT client.mlog_components=$STRING client.identity=$OBJECT
```

__JSON__:
```json
{"client.config_chainid":0,"client.config_chainname":"string with spaces","client.config_network":0,"client.identity":{"version":"whilei.v5.1.0+68-f6d3f79[branch=master,commit=Merge-pull-request-#504-from-ethereumclassic/pr/mlog-extended-with-sync-points,built=Mar/13Tue-22:40:18]","host":"mh","user":"ia","machineid":"a2c2f59f","goos":"darwin","goarch":"amd64","goversion":"go1.9.2","pid":44929,"session":"DmHw","start":"2018-03-13T22:49:16.119044456+09:00"},"client.mlog_components":"string","client.server_enode":"string","client.server_id":"string","client.server_ip":"string","client.server_maxpeers":0,"client.server_name":"string","component":"client","event":"client.start.session","session":"DmHw","ts":"2018-03-13T22:49:16.217299242+09:00"}
```

__Plain__:
```
2018/03/13 22:49:16 [client] CLIENT START SESSION DmHw $STRING $STRING $STRING $STRING $INT $QUOTEDSTRING $INT $INT $STRING $OBJECT
```

_10 detail values_:

- `client.server_id`: $STRING
- `client.server_name`: $STRING
- `client.server_enode`: $STRING
- `client.server_ip`: $STRING
- `client.server_maxpeers`: $INT
- `client.config_chainname`: $QUOTEDSTRING
- `client.config_chainid`: $INT
- `client.config_network`: $INT
- `client.mlog_components`: $STRING
- `client.identity`: $OBJECT


----

#### CLIENT STOP SESSION
Called when the geth client shuts down because of an interceptable signal, eg. SIGINT.

__Key value__:
```
2018/03/13 22:49:16 [client] CLIENT STOP SESSION session=DmHw client.server_id=$STRING client.server_name=$STRING client.server_enode=$STRING client.server_ip=$STRING client.server_maxpeers=$INT client.config_chainname=$QUOTEDSTRING client.config_chainid=$INT client.config_network=$INT client.mlog_components=$STRING client.identity=$OBJECT stop.signal=$STRING stop.error=$STRING_OR_NULL client.duration=$INT
```

__JSON__:
```json
{"client.config_chainid":0,"client.config_chainname":"string with spaces","client.config_network":0,"client.duration":0,"client.identity":{"version":"whilei.v5.1.0+68-f6d3f79[branch=master,commit=Merge-pull-request-#504-from-ethereumclassic/pr/mlog-extended-with-sync-points,built=Mar/13Tue-22:40:18]","host":"mh","user":"ia","machineid":"a2c2f59f","goos":"darwin","goarch":"amd64","goversion":"go1.9.2","pid":44929,"session":"DmHw","start":"2018-03-13T22:49:16.119044456+09:00"},"client.mlog_components":"string","client.server_enode":"string","client.server_id":"string","client.server_ip":"string","client.server_maxpeers":0,"client.server_name":"string","component":"client","event":"client.stop.session","session":"DmHw","stop.error":null,"stop.signal":"string","ts":"2018-03-13T22:49:16.217445635+09:00"}
```

__Plain__:
```
2018/03/13 22:49:16 [client] CLIENT STOP SESSION DmHw $STRING $STRING $STRING $STRING $INT $QUOTEDSTRING $INT $INT $STRING $OBJECT $STRING $STRING_OR_NULL $INT
```

_13 detail values_:

- `client.server_id`: $STRING
- `client.server_name`: $STRING
- `client.server_enode`: $STRING
- `client.server_ip`: $STRING
- `client.server_maxpeers`: $INT
- `client.config_chainname`: $QUOTEDSTRING
- `client.config_chainid`: $INT
- `client.config_network`: $INT
- `client.mlog_components`: $STRING
- `client.identity`: $OBJECT
- `stop.signal`: $STRING
- `stop.error`: $STRING_OR_NULL
- `client.duration`: $INT


----

#### HEADERCHAIN WRITE HEADER
Called when a single header is written to the chain header database.
A STATUS of NONE means it was written _without_ any abnormal chain event, such as a split.

__Key value__:
```
2018/03/13 22:49:16 [headerchain] HEADERCHAIN WRITE HEADER session=DmHw write.status=$STRING write.error=$STRING_OR_NULL header.number=$BIGINT header.hash=$STRING header.gas_used=$BIGINT header.coinbase=$STRING header.time=$BIGINT header.difficulty=$BIGINT header.diff_parent_time=$BIGINT
```

__JSON__:
```json
{"component":"headerchain","event":"headerchain.write.header","header.coinbase":"string","header.diff_parent_time":0,"header.difficulty":0,"header.gas_used":0,"header.hash":"string","header.number":0,"header.time":0,"session":"DmHw","ts":"2018-03-13T22:49:16.217566336+09:00","write.error":null,"write.status":"string"}
```

__Plain__:
```
2018/03/13 22:49:16 [headerchain] HEADERCHAIN WRITE HEADER DmHw $STRING $STRING_OR_NULL $BIGINT $STRING $BIGINT $STRING $BIGINT $BIGINT $BIGINT
```

_9 detail values_:

- `write.status`: $STRING
- `write.error`: $STRING_OR_NULL
- `header.number`: $BIGINT
- `header.hash`: $STRING
- `header.gas_used`: $BIGINT
- `header.coinbase`: $STRING
- `header.time`: $BIGINT
- `header.difficulty`: $BIGINT
- `header.diff_parent_time`: $BIGINT


----

#### HEADERCHAIN INSERT HEADERS
Called when a chain of headers is inserted into the chain header database.

__Key value__:
```
2018/03/13 22:49:16 [headerchain] HEADERCHAIN INSERT HEADERS session=DmHw headers.count=$INT headers.ignored=$INT headers.last_number=$BIGINT headers.first_hash=$STRING headers.last_hash=$STRING insert.time=$DURATION
```

__JSON__:
```json
{"component":"headerchain","event":"headerchain.insert.headers","headers.count":0,"headers.first_hash":"string","headers.ignored":0,"headers.last_hash":"string","headers.last_number":0,"insert.time":63042000000,"session":"DmHw","ts":"2018-03-13T22:49:16.21765718+09:00"}
```

__Plain__:
```
2018/03/13 22:49:16 [headerchain] HEADERCHAIN INSERT HEADERS DmHw $INT $INT $BIGINT $STRING $STRING $DURATION
```

_6 detail values_:

- `headers.count`: $INT
- `headers.ignored`: $INT
- `headers.last_number`: $BIGINT
- `headers.first_hash`: $STRING
- `headers.last_hash`: $STRING
- `insert.time`: $DURATION


----

#### TXPOOL ADD TX
Called once when a valid transaction is added to tx pool.
$TO.NAME will be the account address hex or '[NEW_CONTRACT]' in case of a contract.

__Key value__:
```
2018/03/13 22:49:16 [txpool] TXPOOL ADD TX session=DmHw tx.from=$STRING tx.to=$STRING tx.value=$BIGINT tx.hash=$STRING
```

__JSON__:
```json
{"component":"txpool","event":"txpool.add.tx","session":"DmHw","ts":"2018-03-13T22:49:16.217731396+09:00","tx.from":"string","tx.hash":"string","tx.to":"string","tx.value":0}
```

__Plain__:
```
2018/03/13 22:49:16 [txpool] TXPOOL ADD TX DmHw $STRING $STRING $BIGINT $STRING
```

_4 detail values_:

- `tx.from`: $STRING
- `tx.to`: $STRING
- `tx.value`: $BIGINT
- `tx.hash`: $STRING


----

#### TXPOOL VALIDATE TX
Called once when validating a single transaction.
If transaction is invalid, TX.ERROR will be non-nil, otherwise it will be nil.

__Key value__:
```
2018/03/13 22:49:16 [txpool] TXPOOL VALIDATE TX session=DmHw tx.hash=$STRING tx.size=$QUOTEDSTRING tx.data_size=$QUOTEDSTRING tx.nonce=$INT tx.gas=$BIGINT tx.gas_price=$BIGINT tx.valid=$BOOL tx.error=$STRING_OR_NULL
```

__JSON__:
```json
{"component":"txpool","event":"txpool.validate.tx","session":"DmHw","ts":"2018-03-13T22:49:16.217787374+09:00","tx.data_size":"string with spaces","tx.error":null,"tx.gas":0,"tx.gas_price":0,"tx.hash":"string","tx.nonce":0,"tx.size":"string with spaces","tx.valid":true}
```

__Plain__:
```
2018/03/13 22:49:16 [txpool] TXPOOL VALIDATE TX DmHw $STRING $QUOTEDSTRING $QUOTEDSTRING $INT $BIGINT $BIGINT $BOOL $STRING_OR_NULL
```

_8 detail values_:

- `tx.hash`: $STRING
- `tx.size`: $QUOTEDSTRING
- `tx.data_size`: $QUOTEDSTRING
- `tx.nonce`: $INT
- `tx.gas`: $BIGINT
- `tx.gas_price`: $BIGINT
- `tx.valid`: $BOOL
- `tx.error`: $STRING_OR_NULL


----

#### WIRE SEND STATUS
Called once for each outgoing StatusMsg (handshake) message.

__Key value__:
```
2018/03/13 22:49:16 [wire] WIRE SEND STATUS session=DmHw wire.code=$INT wire.size=$INT wire.name=$STRING wire.remote_id=$STRING wire.remote_addr=$STRING wire.remote_version=$INT wire.error=$STRING_OR_NULL msg.protocol_version=$INT msg.network_id=$INT msg.td=$BIGINT msg.head_block_hash=$STRING msg.genesis_block_hash=$STRING
```

__JSON__:
```json
{"component":"wire","event":"wire.send.status","msg.genesis_block_hash":"string","msg.head_block_hash":"string","msg.network_id":0,"msg.protocol_version":0,"msg.td":0,"session":"DmHw","ts":"2018-03-13T22:49:16.21786782+09:00","wire.code":0,"wire.error":null,"wire.name":"string","wire.remote_addr":"string","wire.remote_id":"string","wire.remote_version":0,"wire.size":0}
```

__Plain__:
```
2018/03/13 22:49:16 [wire] WIRE SEND STATUS DmHw $INT $INT $STRING $STRING $STRING $INT $STRING_OR_NULL $INT $INT $BIGINT $STRING $STRING
```

_12 detail values_:

- `wire.code`: $INT
- `wire.size`: $INT
- `wire.name`: $STRING
- `wire.remote_id`: $STRING
- `wire.remote_addr`: $STRING
- `wire.remote_version`: $INT
- `wire.error`: $STRING_OR_NULL
- `msg.protocol_version`: $INT
- `msg.network_id`: $INT
- `msg.td`: $BIGINT
- `msg.head_block_hash`: $STRING
- `msg.genesis_block_hash`: $STRING


----

#### WIRE RECEIVE STATUS
Called once for each incoming StatusMsg (handshake) message.

__Key value__:
```
2018/03/13 22:49:16 [wire] WIRE RECEIVE STATUS session=DmHw wire.code=$INT wire.size=$INT wire.name=$STRING wire.remote_id=$STRING wire.remote_addr=$STRING wire.remote_version=$INT wire.error=$STRING_OR_NULL msg.protocol_version=$INT msg.network_id=$INT msg.td=$BIGINT msg.head_block_hash=$STRING msg.genesis_block_hash=$STRING
```

__JSON__:
```json
{"component":"wire","event":"wire.receive.status","msg.genesis_block_hash":"string","msg.head_block_hash":"string","msg.network_id":0,"msg.protocol_version":0,"msg.td":0,"session":"DmHw","ts":"2018-03-13T22:49:16.217977833+09:00","wire.code":0,"wire.error":null,"wire.name":"string","wire.remote_addr":"string","wire.remote_id":"string","wire.remote_version":0,"wire.size":0}
```

__Plain__:
```
2018/03/13 22:49:16 [wire] WIRE RECEIVE STATUS DmHw $INT $INT $STRING $STRING $STRING $INT $STRING_OR_NULL $INT $INT $BIGINT $STRING $STRING
```

_12 detail values_:

- `wire.code`: $INT
- `wire.size`: $INT
- `wire.name`: $STRING
- `wire.remote_id`: $STRING
- `wire.remote_addr`: $STRING
- `wire.remote_version`: $INT
- `wire.error`: $STRING_OR_NULL
- `msg.protocol_version`: $INT
- `msg.network_id`: $INT
- `msg.td`: $BIGINT
- `msg.head_block_hash`: $STRING
- `msg.genesis_block_hash`: $STRING


----

#### WIRE SEND NEWBLOCKHASHES
Called once for each outgoing SendNewBlockHashesMsg message.

__Key value__:
```
2018/03/13 22:49:16 [wire] WIRE SEND NEWBLOCKHASHES session=DmHw wire.code=$INT wire.size=$INT wire.name=$STRING wire.remote_id=$STRING wire.remote_addr=$STRING wire.remote_version=$INT wire.error=$STRING_OR_NULL msg.len_items=$INT msg.first_hash=$STRING msg.first_number=$INT
```

__JSON__:
```json
{"component":"wire","event":"wire.send.newblockhashes","msg.first_hash":"string","msg.first_number":0,"msg.len_items":0,"session":"DmHw","ts":"2018-03-13T22:49:16.218088757+09:00","wire.code":0,"wire.error":null,"wire.name":"string","wire.remote_addr":"string","wire.remote_id":"string","wire.remote_version":0,"wire.size":0}
```

__Plain__:
```
2018/03/13 22:49:16 [wire] WIRE SEND NEWBLOCKHASHES DmHw $INT $INT $STRING $STRING $STRING $INT $STRING_OR_NULL $INT $STRING $INT
```

_10 detail values_:

- `wire.code`: $INT
- `wire.size`: $INT
- `wire.name`: $STRING
- `wire.remote_id`: $STRING
- `wire.remote_addr`: $STRING
- `wire.remote_version`: $INT
- `wire.error`: $STRING_OR_NULL
- `msg.len_items`: $INT
- `msg.first_hash`: $STRING
- `msg.first_number`: $INT


----

#### WIRE RECEIVE NEWBLOCKHASHES
Called once for each incoming SendNewBlockHashesMsg message.

__Key value__:
```
2018/03/13 22:49:16 [wire] WIRE RECEIVE NEWBLOCKHASHES session=DmHw wire.code=$INT wire.size=$INT wire.name=$STRING wire.remote_id=$STRING wire.remote_addr=$STRING wire.remote_version=$INT wire.error=$STRING_OR_NULL msg.len_items=$INT msg.first_hash=$STRING msg.first_number=$INT
```

__JSON__:
```json
{"component":"wire","event":"wire.receive.newblockhashes","msg.first_hash":"string","msg.first_number":0,"msg.len_items":0,"session":"DmHw","ts":"2018-03-13T22:49:16.218188986+09:00","wire.code":0,"wire.error":null,"wire.name":"string","wire.remote_addr":"string","wire.remote_id":"string","wire.remote_version":0,"wire.size":0}
```

__Plain__:
```
2018/03/13 22:49:16 [wire] WIRE RECEIVE NEWBLOCKHASHES DmHw $INT $INT $STRING $STRING $STRING $INT $STRING_OR_NULL $INT $STRING $INT
```

_10 detail values_:

- `wire.code`: $INT
- `wire.size`: $INT
- `wire.name`: $STRING
- `wire.remote_id`: $STRING
- `wire.remote_addr`: $STRING
- `wire.remote_version`: $INT
- `wire.error`: $STRING_OR_NULL
- `msg.len_items`: $INT
- `msg.first_hash`: $STRING
- `msg.first_number`: $INT


----

#### WIRE SEND TXS
Called once for each outgoing TxsMessage message.

__Key value__:
```
2018/03/13 22:49:16 [wire] WIRE SEND TXS session=DmHw wire.code=$INT wire.size=$INT wire.name=$STRING wire.remote_id=$STRING wire.remote_addr=$STRING wire.remote_version=$INT wire.error=$STRING_OR_NULL msg.len_items=$INT
```

__JSON__:
```json
{"component":"wire","event":"wire.send.txs","msg.len_items":0,"session":"DmHw","ts":"2018-03-13T22:49:16.218287255+09:00","wire.code":0,"wire.error":null,"wire.name":"string","wire.remote_addr":"string","wire.remote_id":"string","wire.remote_version":0,"wire.size":0}
```

__Plain__:
```
2018/03/13 22:49:16 [wire] WIRE SEND TXS DmHw $INT $INT $STRING $STRING $STRING $INT $STRING_OR_NULL $INT
```

_8 detail values_:

- `wire.code`: $INT
- `wire.size`: $INT
- `wire.name`: $STRING
- `wire.remote_id`: $STRING
- `wire.remote_addr`: $STRING
- `wire.remote_version`: $INT
- `wire.error`: $STRING_OR_NULL
- `msg.len_items`: $INT


----

#### WIRE RECEIVE TXS
Called once for each incoming TxsMsg message.

__Key value__:
```
2018/03/13 22:49:16 [wire] WIRE RECEIVE TXS session=DmHw wire.code=$INT wire.size=$INT wire.name=$STRING wire.remote_id=$STRING wire.remote_addr=$STRING wire.remote_version=$INT wire.error=$STRING_OR_NULL msg.len_items=$INT
```

__JSON__:
```json
{"component":"wire","event":"wire.receive.txs","msg.len_items":0,"session":"DmHw","ts":"2018-03-13T22:49:16.21836504+09:00","wire.code":0,"wire.error":null,"wire.name":"string","wire.remote_addr":"string","wire.remote_id":"string","wire.remote_version":0,"wire.size":0}
```

__Plain__:
```
2018/03/13 22:49:16 [wire] WIRE RECEIVE TXS DmHw $INT $INT $STRING $STRING $STRING $INT $STRING_OR_NULL $INT
```

_8 detail values_:

- `wire.code`: $INT
- `wire.size`: $INT
- `wire.name`: $STRING
- `wire.remote_id`: $STRING
- `wire.remote_addr`: $STRING
- `wire.remote_version`: $INT
- `wire.error`: $STRING_OR_NULL
- `msg.len_items`: $INT


----

#### WIRE SEND GETBLOCKHEADERS
Called once for each outgoing GetBlockHeadersMsg message. Note that origin value will be EITHER hash OR origin.

__Key value__:
```
2018/03/13 22:49:16 [wire] WIRE SEND GETBLOCKHEADERS session=DmHw wire.code=$INT wire.size=$INT wire.name=$STRING wire.remote_id=$STRING wire.remote_addr=$STRING wire.remote_version=$INT wire.error=$STRING_OR_NULL msg.origin_hash=$STRING msg.origin_number=$INT msg.amount=$INT msg.skip=$INT msg.reverse=$BOOL
```

__JSON__:
```json
{"component":"wire","event":"wire.send.getblockheaders","msg.amount":0,"msg.origin_hash":"string","msg.origin_number":0,"msg.reverse":true,"msg.skip":0,"session":"DmHw","ts":"2018-03-13T22:49:16.218446401+09:00","wire.code":0,"wire.error":null,"wire.name":"string","wire.remote_addr":"string","wire.remote_id":"string","wire.remote_version":0,"wire.size":0}
```

__Plain__:
```
2018/03/13 22:49:16 [wire] WIRE SEND GETBLOCKHEADERS DmHw $INT $INT $STRING $STRING $STRING $INT $STRING_OR_NULL $STRING $INT $INT $INT $BOOL
```

_12 detail values_:

- `wire.code`: $INT
- `wire.size`: $INT
- `wire.name`: $STRING
- `wire.remote_id`: $STRING
- `wire.remote_addr`: $STRING
- `wire.remote_version`: $INT
- `wire.error`: $STRING_OR_NULL
- `msg.origin_hash`: $STRING
- `msg.origin_number`: $INT
- `msg.amount`: $INT
- `msg.skip`: $INT
- `msg.reverse`: $BOOL


----

#### WIRE RECEIVE GETBLOCKHEADERS
Called once for each incoming GetBlockHeadersMsg message. Note that origin value will be EITHER hash OR origin.

__Key value__:
```
2018/03/13 22:49:16 [wire] WIRE RECEIVE GETBLOCKHEADERS session=DmHw wire.code=$INT wire.size=$INT wire.name=$STRING wire.remote_id=$STRING wire.remote_addr=$STRING wire.remote_version=$INT wire.error=$STRING_OR_NULL msg.origin_hash=$STRING msg.origin_number=$INT msg.amount=$INT msg.skip=$INT msg.reverse=$BOOL
```

__JSON__:
```json
{"component":"wire","event":"wire.receive.getblockheaders","msg.amount":0,"msg.origin_hash":"string","msg.origin_number":0,"msg.reverse":true,"msg.skip":0,"session":"DmHw","ts":"2018-03-13T22:49:16.218540766+09:00","wire.code":0,"wire.error":null,"wire.name":"string","wire.remote_addr":"string","wire.remote_id":"string","wire.remote_version":0,"wire.size":0}
```

__Plain__:
```
2018/03/13 22:49:16 [wire] WIRE RECEIVE GETBLOCKHEADERS DmHw $INT $INT $STRING $STRING $STRING $INT $STRING_OR_NULL $STRING $INT $INT $INT $BOOL
```

_12 detail values_:

- `wire.code`: $INT
- `wire.size`: $INT
- `wire.name`: $STRING
- `wire.remote_id`: $STRING
- `wire.remote_addr`: $STRING
- `wire.remote_version`: $INT
- `wire.error`: $STRING_OR_NULL
- `msg.origin_hash`: $STRING
- `msg.origin_number`: $INT
- `msg.amount`: $INT
- `msg.skip`: $INT
- `msg.reverse`: $BOOL


----

#### WIRE SEND BLOCKHEADERS
Called once for each outgoing BlockHeadersMsg message. Note that origin value will be EITHER hash or origin.

__Key value__:
```
2018/03/13 22:49:16 [wire] WIRE SEND BLOCKHEADERS session=DmHw wire.code=$INT wire.size=$INT wire.name=$STRING wire.remote_id=$STRING wire.remote_addr=$STRING wire.remote_version=$INT wire.error=$STRING_OR_NULL msg.len_items=$INT msg.first_hash=$STRING msg.first_number=$INT
```

__JSON__:
```json
{"component":"wire","event":"wire.send.blockheaders","msg.first_hash":"string","msg.first_number":0,"msg.len_items":0,"session":"DmHw","ts":"2018-03-13T22:49:16.218745082+09:00","wire.code":0,"wire.error":null,"wire.name":"string","wire.remote_addr":"string","wire.remote_id":"string","wire.remote_version":0,"wire.size":0}
```

__Plain__:
```
2018/03/13 22:49:16 [wire] WIRE SEND BLOCKHEADERS DmHw $INT $INT $STRING $STRING $STRING $INT $STRING_OR_NULL $INT $STRING $INT
```

_10 detail values_:

- `wire.code`: $INT
- `wire.size`: $INT
- `wire.name`: $STRING
- `wire.remote_id`: $STRING
- `wire.remote_addr`: $STRING
- `wire.remote_version`: $INT
- `wire.error`: $STRING_OR_NULL
- `msg.len_items`: $INT
- `msg.first_hash`: $STRING
- `msg.first_number`: $INT


----

#### WIRE RECEIVE BLOCKHEADERS
Called once for each incoming BlockHeadersMsg message. Note that origin value will be EITHER hash or origin.

__Key value__:
```
2018/03/13 22:49:16 [wire] WIRE RECEIVE BLOCKHEADERS session=DmHw wire.code=$INT wire.size=$INT wire.name=$STRING wire.remote_id=$STRING wire.remote_addr=$STRING wire.remote_version=$INT wire.error=$STRING_OR_NULL msg.len_items=$INT msg.first_hash=$STRING msg.first_number=$INT
```

__JSON__:
```json
{"component":"wire","event":"wire.receive.blockheaders","msg.first_hash":"string","msg.first_number":0,"msg.len_items":0,"session":"DmHw","ts":"2018-03-13T22:49:16.218913071+09:00","wire.code":0,"wire.error":null,"wire.name":"string","wire.remote_addr":"string","wire.remote_id":"string","wire.remote_version":0,"wire.size":0}
```

__Plain__:
```
2018/03/13 22:49:16 [wire] WIRE RECEIVE BLOCKHEADERS DmHw $INT $INT $STRING $STRING $STRING $INT $STRING_OR_NULL $INT $STRING $INT
```

_10 detail values_:

- `wire.code`: $INT
- `wire.size`: $INT
- `wire.name`: $STRING
- `wire.remote_id`: $STRING
- `wire.remote_addr`: $STRING
- `wire.remote_version`: $INT
- `wire.error`: $STRING_OR_NULL
- `msg.len_items`: $INT
- `msg.first_hash`: $STRING
- `msg.first_number`: $INT


----

#### WIRE SEND GETBLOCKBODIES
Called once for each outgoing GetBlockBodiesMsg message.

__Key value__:
```
2018/03/13 22:49:16 [wire] WIRE SEND GETBLOCKBODIES session=DmHw wire.code=$INT wire.size=$INT wire.name=$STRING wire.remote_id=$STRING wire.remote_addr=$STRING wire.remote_version=$INT wire.error=$STRING_OR_NULL msg.len_items=$INT msg.first_hash=$STRING
```

__JSON__:
```json
{"component":"wire","event":"wire.send.getblockbodies","msg.first_hash":"string","msg.len_items":0,"session":"DmHw","ts":"2018-03-13T22:49:16.219047189+09:00","wire.code":0,"wire.error":null,"wire.name":"string","wire.remote_addr":"string","wire.remote_id":"string","wire.remote_version":0,"wire.size":0}
```

__Plain__:
```
2018/03/13 22:49:16 [wire] WIRE SEND GETBLOCKBODIES DmHw $INT $INT $STRING $STRING $STRING $INT $STRING_OR_NULL $INT $STRING
```

_9 detail values_:

- `wire.code`: $INT
- `wire.size`: $INT
- `wire.name`: $STRING
- `wire.remote_id`: $STRING
- `wire.remote_addr`: $STRING
- `wire.remote_version`: $INT
- `wire.error`: $STRING_OR_NULL
- `msg.len_items`: $INT
- `msg.first_hash`: $STRING


----

#### WIRE RECEIVE GETBLOCKBODIES
Called once for each incoming GetBlockBodiesMsg message.

__Key value__:
```
2018/03/13 22:49:16 [wire] WIRE RECEIVE GETBLOCKBODIES session=DmHw wire.code=$INT wire.size=$INT wire.name=$STRING wire.remote_id=$STRING wire.remote_addr=$STRING wire.remote_version=$INT wire.error=$STRING_OR_NULL msg.len_items=$INT
```

__JSON__:
```json
{"component":"wire","event":"wire.receive.getblockbodies","msg.len_items":0,"session":"DmHw","ts":"2018-03-13T22:49:16.21913469+09:00","wire.code":0,"wire.error":null,"wire.name":"string","wire.remote_addr":"string","wire.remote_id":"string","wire.remote_version":0,"wire.size":0}
```

__Plain__:
```
2018/03/13 22:49:16 [wire] WIRE RECEIVE GETBLOCKBODIES DmHw $INT $INT $STRING $STRING $STRING $INT $STRING_OR_NULL $INT
```

_8 detail values_:

- `wire.code`: $INT
- `wire.size`: $INT
- `wire.name`: $STRING
- `wire.remote_id`: $STRING
- `wire.remote_addr`: $STRING
- `wire.remote_version`: $INT
- `wire.error`: $STRING_OR_NULL
- `msg.len_items`: $INT


----

#### WIRE SEND NEWBLOCK
Called once for each outgoing NewBlockMsg message.

__Key value__:
```
2018/03/13 22:49:16 [wire] WIRE SEND NEWBLOCK session=DmHw wire.code=$INT wire.size=$INT wire.name=$STRING wire.remote_id=$STRING wire.remote_addr=$STRING wire.remote_version=$INT wire.error=$STRING_OR_NULL msg.block_hash=$STRING msg.block_number=$INT msg.td=$BIGINT
```

__JSON__:
```json
{"component":"wire","event":"wire.send.newblock","msg.block_hash":"string","msg.block_number":0,"msg.td":0,"session":"DmHw","ts":"2018-03-13T22:49:16.21921748+09:00","wire.code":0,"wire.error":null,"wire.name":"string","wire.remote_addr":"string","wire.remote_id":"string","wire.remote_version":0,"wire.size":0}
```

__Plain__:
```
2018/03/13 22:49:16 [wire] WIRE SEND NEWBLOCK DmHw $INT $INT $STRING $STRING $STRING $INT $STRING_OR_NULL $STRING $INT $BIGINT
```

_10 detail values_:

- `wire.code`: $INT
- `wire.size`: $INT
- `wire.name`: $STRING
- `wire.remote_id`: $STRING
- `wire.remote_addr`: $STRING
- `wire.remote_version`: $INT
- `wire.error`: $STRING_OR_NULL
- `msg.block_hash`: $STRING
- `msg.block_number`: $INT
- `msg.td`: $BIGINT


----

#### WIRE RECEIVE NEWBLOCK
Called once for each incoming NewBlockMsg message.

__Key value__:
```
2018/03/13 22:49:16 [wire] WIRE RECEIVE NEWBLOCK session=DmHw wire.code=$INT wire.size=$INT wire.name=$STRING wire.remote_id=$STRING wire.remote_addr=$STRING wire.remote_version=$INT wire.error=$STRING_OR_NULL msg.block_hash=$STRING msg.block_number=$INT msg.td=$BIGINT
```

__JSON__:
```json
{"component":"wire","event":"wire.receive.newblock","msg.block_hash":"string","msg.block_number":0,"msg.td":0,"session":"DmHw","ts":"2018-03-13T22:49:16.219332803+09:00","wire.code":0,"wire.error":null,"wire.name":"string","wire.remote_addr":"string","wire.remote_id":"string","wire.remote_version":0,"wire.size":0}
```

__Plain__:
```
2018/03/13 22:49:16 [wire] WIRE RECEIVE NEWBLOCK DmHw $INT $INT $STRING $STRING $STRING $INT $STRING_OR_NULL $STRING $INT $BIGINT
```

_10 detail values_:

- `wire.code`: $INT
- `wire.size`: $INT
- `wire.name`: $STRING
- `wire.remote_id`: $STRING
- `wire.remote_addr`: $STRING
- `wire.remote_version`: $INT
- `wire.error`: $STRING_OR_NULL
- `msg.block_hash`: $STRING
- `msg.block_number`: $INT
- `msg.td`: $BIGINT


----

#### WIRE SEND GETNODEDATA
Called once for each outgoing GetNodeDataMsg message.

__Key value__:
```
2018/03/13 22:49:16 [wire] WIRE SEND GETNODEDATA session=DmHw wire.code=$INT wire.size=$INT wire.name=$STRING wire.remote_id=$STRING wire.remote_addr=$STRING wire.remote_version=$INT wire.error=$STRING_OR_NULL msg.len_items=$INT msg.first_hash=$STRING
```

__JSON__:
```json
{"component":"wire","event":"wire.send.getnodedata","msg.first_hash":"string","msg.len_items":0,"session":"DmHw","ts":"2018-03-13T22:49:16.219435315+09:00","wire.code":0,"wire.error":null,"wire.name":"string","wire.remote_addr":"string","wire.remote_id":"string","wire.remote_version":0,"wire.size":0}
```

__Plain__:
```
2018/03/13 22:49:16 [wire] WIRE SEND GETNODEDATA DmHw $INT $INT $STRING $STRING $STRING $INT $STRING_OR_NULL $INT $STRING
```

_9 detail values_:

- `wire.code`: $INT
- `wire.size`: $INT
- `wire.name`: $STRING
- `wire.remote_id`: $STRING
- `wire.remote_addr`: $STRING
- `wire.remote_version`: $INT
- `wire.error`: $STRING_OR_NULL
- `msg.len_items`: $INT
- `msg.first_hash`: $STRING


----

#### WIRE RECEIVE GETNODEDATA
Called once for each incoming GetNodeDataMsg message.

__Key value__:
```
2018/03/13 22:49:16 [wire] WIRE RECEIVE GETNODEDATA session=DmHw wire.code=$INT wire.size=$INT wire.name=$STRING wire.remote_id=$STRING wire.remote_addr=$STRING wire.remote_version=$INT wire.error=$STRING_OR_NULL msg.len_items=$INT
```

__JSON__:
```json
{"component":"wire","event":"wire.receive.getnodedata","msg.len_items":0,"session":"DmHw","ts":"2018-03-13T22:49:16.219875633+09:00","wire.code":0,"wire.error":null,"wire.name":"string","wire.remote_addr":"string","wire.remote_id":"string","wire.remote_version":0,"wire.size":0}
```

__Plain__:
```
2018/03/13 22:49:16 [wire] WIRE RECEIVE GETNODEDATA DmHw $INT $INT $STRING $STRING $STRING $INT $STRING_OR_NULL $INT
```

_8 detail values_:

- `wire.code`: $INT
- `wire.size`: $INT
- `wire.name`: $STRING
- `wire.remote_id`: $STRING
- `wire.remote_addr`: $STRING
- `wire.remote_version`: $INT
- `wire.error`: $STRING_OR_NULL
- `msg.len_items`: $INT


----

#### WIRE SEND NODEDATA
Called once for each outgoing NodeDataMsg message.

__Key value__:
```
2018/03/13 22:49:16 [wire] WIRE SEND NODEDATA session=DmHw wire.code=$INT wire.size=$INT wire.name=$STRING wire.remote_id=$STRING wire.remote_addr=$STRING wire.remote_version=$INT wire.error=$STRING_OR_NULL msg.len_items=$INT
```

__JSON__:
```json
{"component":"wire","event":"wire.send.nodedata","msg.len_items":0,"session":"DmHw","ts":"2018-03-13T22:49:16.220087227+09:00","wire.code":0,"wire.error":null,"wire.name":"string","wire.remote_addr":"string","wire.remote_id":"string","wire.remote_version":0,"wire.size":0}
```

__Plain__:
```
2018/03/13 22:49:16 [wire] WIRE SEND NODEDATA DmHw $INT $INT $STRING $STRING $STRING $INT $STRING_OR_NULL $INT
```

_8 detail values_:

- `wire.code`: $INT
- `wire.size`: $INT
- `wire.name`: $STRING
- `wire.remote_id`: $STRING
- `wire.remote_addr`: $STRING
- `wire.remote_version`: $INT
- `wire.error`: $STRING_OR_NULL
- `msg.len_items`: $INT


----

#### WIRE RECEIVE NODEDATA
Called once for each incoming NodeDataMsg message.

__Key value__:
```
2018/03/13 22:49:16 [wire] WIRE RECEIVE NODEDATA session=DmHw wire.code=$INT wire.size=$INT wire.name=$STRING wire.remote_id=$STRING wire.remote_addr=$STRING wire.remote_version=$INT wire.error=$STRING_OR_NULL msg.len_items=$INT
```

__JSON__:
```json
{"component":"wire","event":"wire.receive.nodedata","msg.len_items":0,"session":"DmHw","ts":"2018-03-13T22:49:16.220291204+09:00","wire.code":0,"wire.error":null,"wire.name":"string","wire.remote_addr":"string","wire.remote_id":"string","wire.remote_version":0,"wire.size":0}
```

__Plain__:
```
2018/03/13 22:49:16 [wire] WIRE RECEIVE NODEDATA DmHw $INT $INT $STRING $STRING $STRING $INT $STRING_OR_NULL $INT
```

_8 detail values_:

- `wire.code`: $INT
- `wire.size`: $INT
- `wire.name`: $STRING
- `wire.remote_id`: $STRING
- `wire.remote_addr`: $STRING
- `wire.remote_version`: $INT
- `wire.error`: $STRING_OR_NULL
- `msg.len_items`: $INT


----

#### WIRE SEND GETRECEIPTS
Called once for each outgoing GetReceiptsMsg message.

__Key value__:
```
2018/03/13 22:49:16 [wire] WIRE SEND GETRECEIPTS session=DmHw wire.code=$INT wire.size=$INT wire.name=$STRING wire.remote_id=$STRING wire.remote_addr=$STRING wire.remote_version=$INT wire.error=$STRING_OR_NULL msg.len_items=$INT msg.first_hash=$STRING
```

__JSON__:
```json
{"component":"wire","event":"wire.send.getreceipts","msg.first_hash":"string","msg.len_items":0,"session":"DmHw","ts":"2018-03-13T22:49:16.220514312+09:00","wire.code":0,"wire.error":null,"wire.name":"string","wire.remote_addr":"string","wire.remote_id":"string","wire.remote_version":0,"wire.size":0}
```

__Plain__:
```
2018/03/13 22:49:16 [wire] WIRE SEND GETRECEIPTS DmHw $INT $INT $STRING $STRING $STRING $INT $STRING_OR_NULL $INT $STRING
```

_9 detail values_:

- `wire.code`: $INT
- `wire.size`: $INT
- `wire.name`: $STRING
- `wire.remote_id`: $STRING
- `wire.remote_addr`: $STRING
- `wire.remote_version`: $INT
- `wire.error`: $STRING_OR_NULL
- `msg.len_items`: $INT
- `msg.first_hash`: $STRING


----

#### WIRE RECEIVE GETRECEIPTS
Called once for each incoming GetReceiptsMsg message.

__Key value__:
```
2018/03/13 22:49:16 [wire] WIRE RECEIVE GETRECEIPTS session=DmHw wire.code=$INT wire.size=$INT wire.name=$STRING wire.remote_id=$STRING wire.remote_addr=$STRING wire.remote_version=$INT wire.error=$STRING_OR_NULL msg.len_items=$STRING
```

__JSON__:
```json
{"component":"wire","event":"wire.receive.getreceipts","msg.len_items":"string","session":"DmHw","ts":"2018-03-13T22:49:16.220716126+09:00","wire.code":0,"wire.error":null,"wire.name":"string","wire.remote_addr":"string","wire.remote_id":"string","wire.remote_version":0,"wire.size":0}
```

__Plain__:
```
2018/03/13 22:49:16 [wire] WIRE RECEIVE GETRECEIPTS DmHw $INT $INT $STRING $STRING $STRING $INT $STRING_OR_NULL $STRING
```

_8 detail values_:

- `wire.code`: $INT
- `wire.size`: $INT
- `wire.name`: $STRING
- `wire.remote_id`: $STRING
- `wire.remote_addr`: $STRING
- `wire.remote_version`: $INT
- `wire.error`: $STRING_OR_NULL
- `msg.len_items`: $STRING


----

#### WIRE SEND RECEIPTS
Called once for each outgoing ReceiptsMsg message.

__Key value__:
```
2018/03/13 22:49:16 [wire] WIRE SEND RECEIPTS session=DmHw wire.code=$INT wire.size=$INT wire.name=$STRING wire.remote_id=$STRING wire.remote_addr=$STRING wire.remote_version=$INT wire.error=$STRING_OR_NULL msg.len_items=$INT
```

__JSON__:
```json
{"component":"wire","event":"wire.send.receipts","msg.len_items":0,"session":"DmHw","ts":"2018-03-13T22:49:16.220910202+09:00","wire.code":0,"wire.error":null,"wire.name":"string","wire.remote_addr":"string","wire.remote_id":"string","wire.remote_version":0,"wire.size":0}
```

__Plain__:
```
2018/03/13 22:49:16 [wire] WIRE SEND RECEIPTS DmHw $INT $INT $STRING $STRING $STRING $INT $STRING_OR_NULL $INT
```

_8 detail values_:

- `wire.code`: $INT
- `wire.size`: $INT
- `wire.name`: $STRING
- `wire.remote_id`: $STRING
- `wire.remote_addr`: $STRING
- `wire.remote_version`: $INT
- `wire.error`: $STRING_OR_NULL
- `msg.len_items`: $INT


----

#### WIRE RECEIVE RECEIPTS
Called once for each incoming ReceiptsMsg message.

__Key value__:
```
2018/03/13 22:49:16 [wire] WIRE RECEIVE RECEIPTS session=DmHw wire.code=$INT wire.size=$INT wire.name=$STRING wire.remote_id=$STRING wire.remote_addr=$STRING wire.remote_version=$INT wire.error=$STRING_OR_NULL msg.len_items=$STRING
```

__JSON__:
```json
{"component":"wire","event":"wire.receive.receipts","msg.len_items":"string","session":"DmHw","ts":"2018-03-13T22:49:16.221170444+09:00","wire.code":0,"wire.error":null,"wire.name":"string","wire.remote_addr":"string","wire.remote_id":"string","wire.remote_version":0,"wire.size":0}
```

__Plain__:
```
2018/03/13 22:49:16 [wire] WIRE RECEIVE RECEIPTS DmHw $INT $INT $STRING $STRING $STRING $INT $STRING_OR_NULL $STRING
```

_8 detail values_:

- `wire.code`: $INT
- `wire.size`: $INT
- `wire.name`: $STRING
- `wire.remote_id`: $STRING
- `wire.remote_addr`: $STRING
- `wire.remote_version`: $INT
- `wire.error`: $STRING_OR_NULL
- `msg.len_items`: $STRING


----

#### WIRE RECEIVE INVALID
Called once for each incoming wire message that is invalid.

__Key value__:
```
2018/03/13 22:49:16 [wire] WIRE RECEIVE INVALID session=DmHw wire.code=$INT wire.size=$INT wire.name=$STRING wire.remote_id=$STRING wire.remote_addr=$STRING wire.remote_version=$INT wire.error=$STRING_OR_NULL
```

__JSON__:
```json
{"component":"wire","event":"wire.receive.invalid","session":"DmHw","ts":"2018-03-13T22:49:16.221379834+09:00","wire.code":0,"wire.error":null,"wire.name":"string","wire.remote_addr":"string","wire.remote_id":"string","wire.remote_version":0,"wire.size":0}
```

__Plain__:
```
2018/03/13 22:49:16 [wire] WIRE RECEIVE INVALID DmHw $INT $INT $STRING $STRING $STRING $INT $STRING_OR_NULL
```

_7 detail values_:

- `wire.code`: $INT
- `wire.size`: $INT
- `wire.name`: $STRING
- `wire.remote_id`: $STRING
- `wire.remote_addr`: $STRING
- `wire.remote_version`: $INT
- `wire.error`: $STRING_OR_NULL


----

#### PING HANDLE FROM
Called once for each received PING request from peer FROM.

__Key value__:
```
2018/03/13 22:49:16 [discover] PING HANDLE FROM session=DmHw from.udp_address=$STRING from.id=$STRING ping.bytes_transferred=$INT
```

__JSON__:
```json
{"component":"discover","event":"ping.handle.from","from.id":"string","from.udp_address":"string","ping.bytes_transferred":0,"session":"DmHw","ts":"2018-03-13T22:49:16.221554896+09:00"}
```

__Plain__:
```
2018/03/13 22:49:16 [discover] PING HANDLE FROM DmHw $STRING $STRING $INT
```

_3 detail values_:

- `from.udp_address`: $STRING
- `from.id`: $STRING
- `ping.bytes_transferred`: $INT


----

#### PING SEND TO
Called once for each outgoing PING request to peer TO.

__Key value__:
```
2018/03/13 22:49:16 [discover] PING SEND TO session=DmHw to.udp_address=$STRING ping.bytes_transferred=$INT
```

__JSON__:
```json
{"component":"discover","event":"ping.send.to","ping.bytes_transferred":0,"session":"DmHw","to.udp_address":"string","ts":"2018-03-13T22:49:16.221679622+09:00"}
```

__Plain__:
```
2018/03/13 22:49:16 [discover] PING SEND TO DmHw $STRING $INT
```

_2 detail values_:

- `to.udp_address`: $STRING
- `ping.bytes_transferred`: $INT


----

#### PONG HANDLE FROM
Called once for each received PONG request from peer FROM.

__Key value__:
```
2018/03/13 22:49:16 [discover] PONG HANDLE FROM session=DmHw from.udp_address=$STRING from.id=$STRING pong.bytes_transferred=$INT
```

__JSON__:
```json
{"component":"discover","event":"pong.handle.from","from.id":"string","from.udp_address":"string","pong.bytes_transferred":0,"session":"DmHw","ts":"2018-03-13T22:49:16.221801058+09:00"}
```

__Plain__:
```
2018/03/13 22:49:16 [discover] PONG HANDLE FROM DmHw $STRING $STRING $INT
```

_3 detail values_:

- `from.udp_address`: $STRING
- `from.id`: $STRING
- `pong.bytes_transferred`: $INT


----

#### PONG SEND TO
Called once for each outgoing PONG request to peer TO.

__Key value__:
```
2018/03/13 22:49:16 [discover] PONG SEND TO session=DmHw to.udp_address=$STRING pong.bytes_transferred=$INT
```

__JSON__:
```json
{"component":"discover","event":"pong.send.to","pong.bytes_transferred":0,"session":"DmHw","to.udp_address":"string","ts":"2018-03-13T22:49:16.22191796+09:00"}
```

__Plain__:
```
2018/03/13 22:49:16 [discover] PONG SEND TO DmHw $STRING $INT
```

_2 detail values_:

- `to.udp_address`: $STRING
- `pong.bytes_transferred`: $INT


----

#### FINDNODE HANDLE FROM
Called once for each received FIND_NODE request from peer FROM.

__Key value__:
```
2018/03/13 22:49:16 [discover] FINDNODE HANDLE FROM session=DmHw from.udp_address=$STRING from.id=$STRING findnode.bytes_transferred=$INT
```

__JSON__:
```json
{"component":"discover","event":"findnode.handle.from","findnode.bytes_transferred":0,"from.id":"string","from.udp_address":"string","session":"DmHw","ts":"2018-03-13T22:49:16.222028127+09:00"}
```

__Plain__:
```
2018/03/13 22:49:16 [discover] FINDNODE HANDLE FROM DmHw $STRING $STRING $INT
```

_3 detail values_:

- `from.udp_address`: $STRING
- `from.id`: $STRING
- `findnode.bytes_transferred`: $INT


----

#### FINDNODE SEND TO
Called once for each received FIND_NODE request from peer FROM.

__Key value__:
```
2018/03/13 22:49:16 [discover] FINDNODE SEND TO session=DmHw to.udp_address=$STRING findnode.bytes_transferred=$INT
```

__JSON__:
```json
{"component":"discover","event":"findnode.send.to","findnode.bytes_transferred":0,"session":"DmHw","to.udp_address":"string","ts":"2018-03-13T22:49:16.222155141+09:00"}
```

__Plain__:
```
2018/03/13 22:49:16 [discover] FINDNODE SEND TO DmHw $STRING $INT
```

_2 detail values_:

- `to.udp_address`: $STRING
- `findnode.bytes_transferred`: $INT


----

#### NEIGHBORS HANDLE FROM
Called once for each received NEIGHBORS request from peer FROM.

__Key value__:
```
2018/03/13 22:49:16 [discover] NEIGHBORS HANDLE FROM session=DmHw from.udp_address=$STRING from.id=$STRING neighbors.bytes_transferred=$INT
```

__JSON__:
```json
{"component":"discover","event":"neighbors.handle.from","from.id":"string","from.udp_address":"string","neighbors.bytes_transferred":0,"session":"DmHw","ts":"2018-03-13T22:49:16.222346933+09:00"}
```

__Plain__:
```
2018/03/13 22:49:16 [discover] NEIGHBORS HANDLE FROM DmHw $STRING $STRING $INT
```

_3 detail values_:

- `from.udp_address`: $STRING
- `from.id`: $STRING
- `neighbors.bytes_transferred`: $INT


----

#### NEIGHBORS SEND TO
Called once for each outgoing NEIGHBORS request to peer TO.

__Key value__:
```
2018/03/13 22:49:16 [discover] NEIGHBORS SEND TO session=DmHw to.udp_address=$STRING neighbors.bytes_transferred=$INT
```

__JSON__:
```json
{"component":"discover","event":"neighbors.send.to","neighbors.bytes_transferred":0,"session":"DmHw","to.udp_address":"string","ts":"2018-03-13T22:49:16.2224648+09:00"}
```

__Plain__:
```
2018/03/13 22:49:16 [discover] NEIGHBORS SEND TO DmHw $STRING $INT
```

_2 detail values_:

- `to.udp_address`: $STRING
- `neighbors.bytes_transferred`: $INT


----



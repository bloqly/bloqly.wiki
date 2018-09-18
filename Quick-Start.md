## Quick start

Bloqly comes with preconfigured demo settings for a simplest blockchain network consisting of 4 nodes running a simplified cryptocurrency.
It is for demo purposes only and not of a production quality yet. Please don't create an ICO using this software, at least not just yet.

Most of the described API is documented with Swagger and accessible via link http://localhost:9901/swagger-ui.html on local node.

## Prerequisites

Postgres 10.4+, Gradle 4.7+

See README https://github.com/bloqly/bloqly

## Quick Quick start (TLDR)

```bash
git clone https://github.com/bloqly/bloqly
cd ./bloqly
gradle
```

This will start a single node with just one validator which produces blocks.

Now you can skip most of the instructions of starting nodes and just jump to "Checking account balance" part.

## Quick start

### Start nodes

In order to test if things are working at all you can use provided demo configuration - four nodes with pre-configured settings.

Lets start nodes first. Open new bash windows and run from the Bloqly installation directory:

```bash
BLOQLY_HOME=./demo/home/main ./bq.sh

BLOQLY_HOME=./demo/home/rhea ./bq.sh

BLOQLY_HOME=./demo/home/loge ./bq.sh

BLOQLY_HOME=./demo/home/ymir ./bq.sh
```

`BLOQLY_HOME` is name of a folder which contains configuration of a node and where log files will be created. 

For these wondering, the names of the configurations are the names of the moons of Saturn (well, except "main").

### Environment variables

Lets set a couple of environment variables which will make the process of running bash commands less painful.

```bash
JSON="Content-Type: application/json"
PUBLIC_KEYS='{"publicKeys":["02146F9679B32142BFDC7326236D1317098E708102293CE4C3DEE9258334CF6564","023F16A9257B0C815B55DECFB298B5311DB2C32D903DF868746F62C54A598F5614","02AC91629114E7636CD2D777CE37EA6389581A5DE60917EB5F59A1CD872CF314B8","03862DAC0CAE714BDED992ED65996C607753BAD27C64606DC7EC9CA921FB41BE6B"]}'
```

### Create root user

As scary at it sounds for a decentralized blockchain project, root user here is just a source of signature, so that it is possible to export/import genesis block and check it's validity.

```bash
curl -X POST -H "$JSON" \
  -u main_admin:main_password \
  -d '{"privateKeyEncrypted":"93428F80F96F7903679473931D2D772B388F8D7FDCE7833F22728A0317A5ACC1305B93E5B791FD174DA832C564ADE6B0F500522AE5AA3E51D0F27BF3DE947382","publicKey":"0360F47BACA2C9AF1CCD2B12A08B9C169B703142B2D45AD9DB783070CBD8011BE5"}' \
  http://127.0.0.1:9911/api/v1/admin/accounts
```
### Create 4 validator accounts, single validator per node.

```bash
curl -X POST -H "$JSON" \
  -d '{"privateKeyEncrypted":"43A05C521ED05E8702273F4DC3EF04CC1D7A5E8B646D453CB117B94F8820DDDA17E49A141852DB8DF113BFC0D8FFEED10944193B21EC8B073D492556CBF91F7F","publicKey":"02146F9679B32142BFDC7326236D1317098E708102293CE4C3DEE9258334CF6564"}' \
  -u main_admin:main_password \
  http://127.0.0.1:9911/api/v1/admin/accounts

curl -X POST -H "$JSON" \
  -u rhea_admin:rhea_password \
  -d '{"privateKeyEncrypted":"7BC02095EE014655D3EC541D408B7A7690DDC3A224246144EF05CE6DAF697FDE264AA99BD7D682E7948ADFDC024B3F11F9D8F7DC23E07E890CFF386FE677161A","publicKey":"023F16A9257B0C815B55DECFB298B5311DB2C32D903DF868746F62C54A598F5614"}' \
  http://127.0.0.1:9912/api/v1/admin/accounts

curl -X POST -H "$JSON" \
  -u loge_admin:loge_password \
  -d '{"privateKeyEncrypted":"E72C1132E6CC1C821189CBF7CCA768828BF63F8CE0E5BCA40E61BD02309A7531FABCB4153B7644383F7461A7A76C778CB8B4D5FDCFBB1BA0155C38B9BE83DF6F","publicKey":"02AC91629114E7636CD2D777CE37EA6389581A5DE60917EB5F59A1CD872CF314B8"}' \
  http://127.0.0.1:9913/api/v1/admin/accounts

curl -X POST -H "$JSON" \
  -u ymir_admin:ymir_password \
  -d '{"privateKeyEncrypted":"BA2B68A887CAE2D85318B176A876D8B8C15D757D8D6D2AB9D74EF5161D60FDCA3AA5240C1AE018018E8779D767DE084E936CF774C71207F430954AC5F8A02A19","publicKey":"03862DAC0CAE714BDED992ED65996C607753BAD27C64606DC7EC9CA921FB41BE6B"}' \
  http://127.0.0.1:9914/api/v1/admin/accounts
```

### Import validators accounts

Only several nodes should know the validators private keys, but all of them should be aware of all the public keys of all genesis block validators, lets import these keys.

```bash
curl -X POST -H "$JSON" \
  -u main_admin:main_password \
  -d "${PUBLIC_KEYS}" \
  http://127.0.0.1:9911/api/v1/admin/accounts/publicKeys

#validators for node 2
curl -X POST -H "$JSON" \
  -u rhea_admin:rhea_password \
  -d "${PUBLIC_KEYS}" \
  http://127.0.0.1:9912/api/v1/admin/accounts/publicKeys

#validators for node 3
curl -X POST -H "$JSON" \
  -u loge_admin:loge_password \
  -d "${PUBLIC_KEYS}" \
  http://127.0.0.1:9913/api/v1/admin/accounts/publicKeys

#validators for node 4
curl -X POST -H "$JSON" \
  -u ymir_admin:ymir_password \
  -d "${PUBLIC_KEYS}" \
  http://127.0.0.1:9914/api/v1/admin/accounts/publicKeys
```

### Initialize blockchain

The default blockchain smart contract sources can be found in `contract/currency` folder. It contains a very simple toy implementation of a cryptocurrency and intended to just demonstrate the idea behind Bloqly as a scriptable blockchain engine with JavaScript smart contracts support. 

Lets initialize new blockchain using it:

```bash
curl -X POST -H "$JSON" \
  -u main_admin:main_password \
  -d "{\"space\":\"main\", \"path\": \"$(pwd)/demo/contract/currency\", \"passphrase\":\"root password\"}" \
  http://127.0.0.1:9911/api/v1/admin/blockchain
``` 

### Export genesis block

Now we have new blockchain initialized on node `main` and want to export it to other nodes so that they all can work together.

It can be done in 2 steps:

1. Export genesis block

```bash
GENESIS=$(curl -u 'main_admin:main_password' -X GET http://localhost:9911/api/v1/admin/genesis/main)
```

2. Import genesis block to other nodes.

```bash
curl -X POST -H "$JSON" \
  -u rhea_admin:rhea_password \
  -d $GENESIS http://127.0.0.1:9912/api/v1/admin/genesis

curl -X POST -H "$JSON" \
  -u loge_admin:loge_password \
  -d $GENESIS http://127.0.0.1:9913/api/v1/admin/genesis

curl -X POST -H "$JSON" \
  -u ymir_admin:ymir_password \
  -d $GENESIS http://127.0.0.1:9914/api/v1/admin/genesis
```

### Checking account balance

Now lets check the value of `root` account's property `balance` :

```bash
curl -X POST -H "$JSON" -d '
{
    "target": "58BF325AF01CCC78265EB715C1EB10EEA455905D4B50C2AC6541950D97DF8607",
    "key": "balance"
}' http://localhost:9901/api/v1/data/properties/search
```

Should output:

```json
{"value":"999996","type":"BIGINT"}
```

### Creating transaction

```bash
curl -X POST -H "$JSON" -d '
{
    "origin": "58BF325AF01CCC78265EB715C1EB10EEA455905D4B50C2AC6541950D97DF8607",
    "passphrase": "root password",
    "destination": "5CA1EEF9AA50625F3B7AC637D35655174CAA2C4FAB559B294D6E7C924C9AA6D4",
    "args": [
        {
            "type": "BIGINT",
            "value": "100"
        }
    ]
}' http://localhost:9901/api/v1/data/transactions    
```

In response you should receive JSON representation of created transaction similar to the following:

```json
{
  "space": "main",
  "destination": "5CA1EEF9AA50625F3B7AC637D35655174CAA2C4FAB559B294D6E7C924C9AA6D4",
  "self": "self",
  "key": "main",
  "value": "AwAAAAAAAABk",
  "transactionType": "CALL",
  "referencedBlockHash": "0611039429DB47FCE0E5B9E59B6D530300448A8463386565DC794F5FF0E759BA",
  "timestamp": 1533214649345,
  "signature": "QLS0XbcB6gwrZ2ec/8Zwl0Fm9WpxiGzjiZW/Hybt0YcKk/nCOMsDV7AfBKa+vCfPuu/NzKXWQaMaRZDTKbqzxQ==",
  "publicKey": "0360F47BACA2C9AF1CCD2B12A08B9C169B703142B2D45AD9DB783070CBD8011BE5",
  "hash": "0FBC70E170DA7ABD04268DF8B52A7D773D9F9FD0C0024B5DE44879CA5698B050"
}
```

Now, lets check balances of the first user again:

```bash
curl -X POST -H "$JSON" -d '
{
    "target": "58BF325AF01CCC78265EB715C1EB10EEA455905D4B50C2AC6541950D97DF8607",
    "key": "balance"
}' http://localhost:9901/api/v1/data/properties/search
```

Outputs:

```json
{"value":"999896","type":"BIGINT"}
```

And balance of a user we moved funds to:

```bash
curl -X POST -H "$JSON" -d '
{
    "target": "5CA1EEF9AA50625F3B7AC637D35655174CAA2C4FAB559B294D6E7C924C9AA6D4",
    "key": "balance"
}' http://localhost:9901/api/v1/data/properties/search
```

Outputs:

```json
{"value":"100","type":"BIGINT"}
```

That's it for now!

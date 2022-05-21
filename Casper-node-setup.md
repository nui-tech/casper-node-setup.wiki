# casper-node-setup

## Quck Settup lastest 1.4.6

### Clean up
If you were running previous node on this box, this will clean up state If packages are not installed, the apt remove may give errors, this is not a problem
```
sudo systemctl stop casper-node-launcher.service
sudo apt remove -y casper-client
sudo apt remove -y casper-node
sudo apt remove -y casper-node-launcher
sudo rm /etc/casper/casper-node-launcher-state.toml
sudo rm -rf /etc/casper/1_*
sudo rm -rf /var/lib/casper/*
```

### Setup Casper Labs repo for packages
```
echo "deb https://repo.casperlabs.io/releases" bionic main | sudo tee -a /etc/apt/sources.list.d/casper.list
curl -O https://repo.casperlabs.io/casper-repo-pubkey.asc
sudo apt-key add casper-repo-pubkey.asc
sudo apt update
```

### Install casper-node-launcher, casper-client, and jq
```
sudo apt install -y casper-client casper-node-launcher jq
```

### Install all protocols
```
sudo -u casper /etc/casper/node_util.py stage_protocols casper.conf
```


### Validator Keys
If you do not have keys, you can create them

```
sudo -u casper casper-client keygen /etc/casper/validator_keys
```

### Get a trusted hash
```
sudo sed -i "/trusted_hash =/c\trusted_hash = '$(casper-client get-block --node-address http://3.14.161.135:7777 -b 20 | jq -r .result.block.hash | tr -d '\n')'" /etc/casper/1_0_0/config.toml
```

### Start the node
```
sudo /etc/casper/node_util.py rotate_logs
sudo /etc/casper/node_util.py start
```

### Monitor the node syncing
```
/etc/casper/node_util.py watch
```
#### Check the node log
```
sudo tail -fn100 /var/log/casper/casper-node.log /var/log/casper/casper-node.stderr.log
```

### 1_4_1 stuck? (Era 2599) -- here the fix

If you are running 1_4_1 and stuck at the end of Era 2599, you may need to tell the node to go back into linear sync by adding a trusted hash to 1_4_1 config.

 - Add 2e76f636b7781bc4e134cf9b0611c5c45350a9a1b54c2f9b26930d15709a1d84 as trusted_hash in /etc/casper/1_4_1/config.toml
 - This will setup the node to linear sync to get past the stuck point
 - `sudo systemctl restart casper-node-launcher`

The node should start up and sync into Era 2600 and beyond.  Then it will pause and switch to run sync mode to the tip.

IMPORTANT: Edit /etc/casper/1_4_1/config.toml again and comment out the trusted_hash line.  Otherwise your node will try to sync from here again if you restart.
(You SHOULD NOT restart your node after the second edit.) 

[https://discord.com/channels/615596155992145953/826983991898013739/905814713475162122](https://discord.com/channels/615596155992145953/826983991898013739/905814713475162122)

When you run the watch command, expect to see something like this:

```
Last Block: 630151 (Era: 4153)
Peer Count: 297
Uptime: 4days 6h 40m 18s 553ms
Build: 1.4.5-a7f6a648d-casper-mainnet
Key: 0147b4cae09d64ab6acd02dd0868722be9a9bcc355c2fdff7c2c244cbfcd30f158
Next Upgrade: None

RPC: Ready

● casper-node-launcher.service - Casper Node Launcher
   Loaded: loaded (/lib/systemd/system/casper-node-launcher.service; enabled; vendor preset: enabled)
   Active: active (running) since Wed 2022-03-16 21:08:50 UTC; 4 days ago
     Docs: https://docs.casperlabs.io
 Main PID: 2934 (casper-node-lau)
    Tasks: 12 (limit: 4915)
   CGroup: /system.slice/casper-node-launcher.service
           ├─ 2934 /usr/bin/casper-node-launcher
           └─16842 /var/lib/casper/bin/1_4_5/casper-node validator /etc/casper/1_4_5/config.toml
```

If your `casper-node-launcher status` for not show active (running) with an increasing time, you are either not running or restarting. 


## Bonding

### Check balance
```
PUBLIC_KEY_HEX=$(sudo -u casper cat /etc/casper/validator_keys/public_key_hex)
STATE_ROOT_HASH=$(casper-client get-state-root-hash --node-address http://127.0.0.1:7777 | jq -r '.result | .state_root_hash')
PURSE_UREF=$(sudo -u casper casper-client query-state --node-address http://127.0.0.1:7777 --key "$PUBLIC_KEY_HEX" --state-root-hash "$STATE_ROOT_HASH" | jq -r '.result | .stored_value | .Account | .main_purse')
casper-client get-balance --node-address http://127.0.0.1:7777 --purse-uref "$PURSE_UREF" --state-root-hash "$STATE_ROOT_HASH" | jq -r '.result | .balance_value'
```

### Send Bonding transaction
```
PUBLIC_KEY_HEX=$(sudo -u casper cat /etc/casper/validator_keys/public_key_hex)
CHAIN_NAME=$(curl -s http://127.0.0.1:8888/status | jq -r '.chainspec_name')

sudo -u casper casper-client put-deploy \
    --chain-name "$CHAIN_NAME" \
    --node-address "http://127.0.0.1:7777/" \
    --secret-key "/etc/casper/validator_keys/secret_key.pem" \
    --session-path "$HOME/casper-node/target/wasm32-unknown-unknown/release/add_bid.wasm" \
    --payment-amount 3000000000 \
    --gas-price=1 \
    --session-arg=public_key:"public_key='$PUBLIC_KEY_HEX'" \
    --session-arg=amount:"u512='1000000000000'" \
    --session-arg=delegation_rate:"u8='01'"

```
`1000000000000` motes = 1,000 cspr

### Transfer CSPR using the command line
```
casper-client transfer --node-address http://localhost:7777 --amount 2500000000 --target-account <PUBLIC_HEX_KEY> --payment-amount 10000 --secret-key <SECRET_KEY.PEM> --chain-name casper --id 1 --transfer-id 0
```




## Monitor your node once it is up.

Get a monitoring tool in place.  The community has created a few tools such as:
- Status.py: https://github.com/RapidMark/casper-tools
- Grafana: https://github.com/matsuro-hadouken/casper-tools



---
### Server Migration

Can the user try to compress the file with:
```
tar -cSjf <archive>.tar.bz2 /path/to/sparse/file
```
Then transfer the archive with scp, and extract it as normal on the target path:
```
tar -xvf <archive>.tar.bz2 
```
I suggest to try with the single files rather than the whole directory




## lvm commands
[Ref: ](https://www.answertopia.com/ubuntu/adding-a-new-disk-to-an-ubuntu-volume-group-and-logical-volume/)
extend lv
```
sudo lvextend -l +50%FREE /dev/ubuntu-vg/ubuntu-lv
```
See disk type
```
df -T /
```
Resize lv
```
sudo resize2fs /dev/ubuntu-vg/ubuntu-lv
```


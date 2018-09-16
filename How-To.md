To create a wallet using the CLI:
```sh
ip_cli createwallet –p “password” > wallet.json
```
To export an Infiniti wallet:
```sh
ip_cli exportwallet –w [data_file] > wallet_[data_file]_export.json
```
To import an Infiniti wallet:
```sh
ip_cli importwallet –f wallet_[data_file]_export.json
```
To create a vault:
```sh
ip_cli createvault > vault_file.json
```
To create a vault for a specific cryptocurrency:
```sh
ip_cli createvault –b XTO > vault_file.json
```
To open a vault:
```sh
echo $p1 = [‘1-share’,…]
ip_cli open vault openvault –p “password” -1 $p1 –n 5
```
To start the node:
```sh
ip_node start
```
To stop the node:
```sh
ip_node stop
```
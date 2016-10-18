PCF Dev Command Reference: 

1. Start PCF Dev VM:
```
    cf dev start
```
2. Login to PCF Dev VM:
```
$ cf login -a https://api.local.pcfdev.io --skip-ssl-validation
Email: user
Password: pass
```
3. Create Configuration server in PCF Dev
```
cf create-service -c '{"git": { "uri": "https://github.com/rachitsaxena/book-store-cloud-configs"}}' p-config-server standard config-server
```

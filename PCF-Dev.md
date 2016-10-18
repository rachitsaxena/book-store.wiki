#PCF Dev Command Reference: 
##Start PCF Dev VM:
```
    cf dev start
```
##Login to PCF Dev VM:
```
$ cf login -a https://api.local.pcfdev.io --skip-ssl-validation
Email: user
Password: pass
```
##Create Configuration server in PCF Dev
```
cf create-service -c '{"git": { "uri": "https://github.com/rachitsaxena/book-store-cloud-configs"}}' p-config-server standard config-server
```
## Check config service creation status by firing command:
```
'cf services' or 'cf service config-server'
```
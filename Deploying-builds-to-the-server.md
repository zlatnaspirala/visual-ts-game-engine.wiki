# Welcome to the visual-ts-game-engine production help !


### List running nodes : 

`netstat -ltnp | grep -w ':12034'`

or 

`lsof -i :1234`


### Kill : 

`fuser -k 1234/tcp`

or

fuser -k 1234/tcp

kill $(lsof -t -i:8080)

or more violently:

kill -9 $(lsof -t -i:8080)


### <b>Under construction</b>

*  Google web services - free plan
*  [GCloud setup deploy](https://github.com/zlatnaspirala/visual-ts-game-engine/wiki/Google-Cloud-Help)


### Open port on gcloud ###

`gcloud compute firewall-rules create default-allow-websockets --allow tcp:1234 --target-tags websocket --description "Allow websocket traffic on port 1234"`

`gcloud compute firewall-rules create default-allow-websockets --allow tcp:12034 --target-tags websocket --description "Allow websocket traffic on port 12034"`

### Custom VPN :

 - deploying application is standard .
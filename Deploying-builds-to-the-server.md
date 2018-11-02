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

### Custom VPN :

 - deploying application is standard .
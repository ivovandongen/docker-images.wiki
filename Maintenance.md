# Cleanup

## Remove exited containers
```
docker rm $(docker container ls -f STATUS=exited -q --no-trunc)
```

## Remove dangling images
```
docker rmi $(docker images -f dangling=true -q --no-trunc)
```

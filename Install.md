### Build & Run
```
docker build -t namsic/harmony-spring .
docker run -d namsic/harmony-spring
```

### Push
```
docker image tag namsic/harmony-spring namsic/harmony-spring:0.0.1-123
docker login
docker push namsic/harmony-spring
docker push namsic/harmony-spring:0.0.1-123
```
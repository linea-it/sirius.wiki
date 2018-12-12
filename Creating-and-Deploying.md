# Build the image

```
docker-compose build
```

This will generate a build tag at the end

```
Successfully built b55c4dfd1260
Successfully tagged sirius_user_interface:latest
```
# Tag and Push image (example)

```
docker tag sirius_user_interface:latest linea/sirius:v1
docker push linea/sirius:v1
```

Deploy using kubernetes.
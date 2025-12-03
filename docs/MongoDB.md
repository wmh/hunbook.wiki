
## docker

```sh
docker run -d --name mongo \
      -e MONGO_INITDB_ROOT_USERNAME=admin \
      -e MONGO_INITDB_ROOT_PASSWORD=CHANGE_THIS_PASSWORD \
      -p 27017:27017 \
      mongo
```

**Security Note:** Always change default passwords and consider:
- Not exposing port 27017 externally (remove `-p` flag for internal-only access)
- Using strong, randomly generated passwords
- Enabling authentication and TLS in production


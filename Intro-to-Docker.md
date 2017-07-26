# Docker Usage Patterns

## Import/Export Container
You can transfer a image via a file `<myapp>-<version>.tar`. After you import the container as a image you can start a new container with specific settings/ports via `docker run` using the `<local/myapp>-<version>` as the image tag.
```
docker export --output="<myapp>-<version>.tar" <container>
docker import <myapp>-<version>.tar <local/myapp>-<version>
```

Resources
- https://docs.docker.com/engine/reference/commandline/import
- https://docs.docker.com/engine/reference/commandline/export

## How to cleanup

- https://gist.github.com/bastman/5b57ddb3c11942094f8d0a97d461b430

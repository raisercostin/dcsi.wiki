# Summary
## The Deployment Problem
![](https://container.training/images/shipping-software-problem.png)

## The solution for Shipping Containers
![](https://container.training/images/shipping-industry-solution.png)

## The solution for Software Deployment
Docker is a software that combines tools, standards and conventions to be able to
- contain software
- use container in different environments: cloud, bare metal server, vms

The software is abstracted as:
- executable
- ports
- storage
- environment variables

![](https://container.training/images/shipping-matrix-solved.png)

# Docker Usage Patterns

## Import/Export Container
You can transfer a image via a file `<myapp>-<version>.tar`. After you import the container as a image you can start a new container with specific settings/ports via `docker run` using the `<local/myapp>-<version>` as the image tag.
```
docker export --output="<myapp>-<version>.tar" <container>
docker import <myapp>-<version>.tar <local/myapp>:<version>
```
## Run from a temp image
See https://medium.com/the-code-review/docker-run-vs-exec-deep-dive-into-their-differences-19a1041735a3
```
docker run --name test2 --rm -it <image-id> sh
```

## Run from a temp container
See https://medium.com/the-code-review/docker-run-vs-exec-deep-dive-into-their-differences-19a1041735a3
```
docker run --name test2 -it <image-id> sh
docker start test2
docker exec -it test2 sh
```

### DoNot
- install your registry: a heavy process for just one image export/import

### Resources
- save containers
  - https://docs.docker.com/engine/reference/commandline/import
  - https://docs.docker.com/engine/reference/commandline/export
- save images - https://stackoverflow.com/questions/23935141/how-to-copy-docker-images-from-one-host-to-another-without-via-repository
- https://github.com/sameersbn/docker-gitlab/blob/master/docs/container_registry.md
- https://about.gitlab.com/2016/05/23/gitlab-container-registry/
- https://blog.docker.com/2013/07/how-to-use-your-own-registry/

## How to cleanup

- https://gist.github.com/bastman/5b57ddb3c11942094f8d0a97d461b430

## How to investigate a failed to start container

```
docker commit <myContainerId> myContainerSnapshot
docker run -it myContainerSnapshot /bin/bash
```

# run as root
```
docker exec -it -u root <myContainerId> bash
```

## Check content of an image
```docker run -rm -it <image Id|Tag> /bin/sh```

# Resouces
- http://blog.thoward37.me/articles/where-are-docker-images-stored/
- https://container.training/intro-fullday.yml.html#7
- https://docker-curriculum.com/ (hi paul)
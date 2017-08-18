# FAQ

## How to Push Docker Image to PaddleCloud Private Registry

1. Add `bootstrapper:5000` insecure-registries to Docker.
  1. Linux: Edit `/etc/docker/daemon.json`:
    ```bash
      {
        "insecure-registries" : ["bootstrapper:5000"]
      }
    ```
  1. MacOSX: You can add `bootstrapper:5000` on your GUI panel, Preferences->daemon->insecure-registryies
1. Append `<bootstrapper-ip> bootstrapper` into your host file: `/etc/hosts`.(Please contact PaddleCloud administrator to fetch '<bootstrapper-ip>')
1. Execute `docker tag <your image name> bootstrapper:5000/<your image name>`
1. Execute `docker push bootstrapper:5000/<your image name>` 
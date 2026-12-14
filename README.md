# web-helloworld-java

![license](https://img.shields.io/github/license/open-horizon-services/web-helloworld-java) ![architecture](https://img.shields.io/badge/architecture-x86-green) ![Contributors](https://img.shields.io/github/contributors/open-horizon-services/web-helloworld-java.svg)

## Description

Extremely simple HTTP server (written in Java) that responds on port 8000 with a hello message. The server is `WebHello.java`, which uses the JDK built-in `com.sun.net.httpserver.HttpServer` on port 8000 and replies to each request with an HTML page containing the caller's IP address.

The Docker image is built from the `Dockerfile` (`openjdk:7`): it copies `WebHello.java` into `/webhello`, compiles it with `javac`, and runs it with `java webhello/WebHello`. The Makefile builds the image as `$(DOCKER_HUB_ID)/web-hello-java:1.0.0` (`SERVICE_NAME` is `web-hello-java`, `SERVICE_VERSION` is `1.0.0`, `PATTERN_NAME` is `pattern-web-helloworld-java`).

## Prerequisites

NOTE: If you plan to build a new image, a DockerHub login is required and `export DOCKER_HUB_ID=[your DockerHub ID]` before running installation and Makefile targets. The Makefile uses `DOCKER_HUB_ID ?= ibmosquito`, so an exported `DOCKER_HUB_ID` environment variable overrides the default.

NOTE: Export the `ARCH` environment variable to set a non-default value for the build process (the Makefile default is `amd64`).

**Management Hub:** [Install the Open Horizon Management Hub](https://open-horizon.github.io/quick-start) or have access to an existing hub in order to publish this service and register your edge node. You may also choose to use a downstream commercial distribution based on Open Horizon, such as IBM's Edge Application Manager. If you'd like to use the Open Horizon community hub, you may [apply for a temporary account](https://wiki.lfedge.org/display/LE/Open+Horizon+Management+Hub+Developer+Instance) and have credentials sent to you.

**Edge Node:** You will need an x86 computer running Linux or macOS, or a Raspberry Pi computer (arm64) running Raspberry Pi OS or Ubuntu to install and use this service deployed by Open Horizon. You will need to install the Open Horizon agent software, anax, on the edge node and register it with a hub.

**Optional utilities to install:** With `brew` on macOS (you may need to install _that_ as well), `apt-get` on Ubuntu or Raspberry Pi OS, `yum` on Fedora, install `gcc`, `make`, `git`, `jq`, `curl`, `net-tools`, `watch`. Not all of those may exist on all platforms, and some may already be installed. But reflexively installing those has proven helpful in having the right tools available when you need them.

## Installation

Clone the `web-helloworld-java` GitHub repo from a terminal prompt on the edge node and enter the folder where the artifacts were copied.

  NOTE: This assumes that `git` has been installed on the edge node.

  ``` shell
  git clone https://github.com/open-horizon-services/web-helloworld-java.git
  cd web-helloworld-java
  ```

Run `make clean` to confirm that the "make" utility is installed and working.

Confirm that you have the Open Horizon agent installed by using the CLI to check the version:

  ``` shell
  hzn version
  ```

Check that the agent is in an unconfigured state, and that it can communicate with a hub. If you have the `jq` utility installed, run `hzn node list | jq '.configstate.state'` and check that the value returned is "unconfigured". If not, running `make agent-stop` or `hzn unregister -f` will put the agent in an unconfigured state.

### To play with this outside of Open Horizon

```sh
make build
make run
```

Test the service:

```sh
make test
```

Stop the running service:

```sh
make stop
```

### Try it inside Open Horizon

```sh
docker login
```

Create a cryptographic signing key pair. This enables you to sign services when publishing them to the exchange. **This step only needs to be done once.**

```sh
hzn key create **yourcompany** **youremail**
```

Build the service and push it to your Docker Hub account:

```sh
make build
make push
```

Publish your service definition and pattern to the Horizon Exchange:

```sh
make publish-service
make publish-pattern
```

Once it is published, you can get the agent to deploy it:

```sh
make agent-run
```

Then you can watch the agreement form, see the container run, and test it:

```sh
watch hzn agreement list
... (runs forever, so press Ctrl-C when you want to stop)
docker ps
make test
```

Then when you are done you can get the agent to stop running it:

```sh
make agent-stop
```

## Usage

To manually run the `web-helloworld-java` service locally as a test, enter `make`. It will build a container and then run it locally. This is the equivalent of running `make build` and then `make run`. Once it successfully builds and runs, you can test it by running `make test` (which curls `http://127.0.0.1:8000`) to see the HTML returned from the web server that the container runs, or by visiting [http://localhost:8000/](http://localhost:8000/) in a web browser. Entering `docker ps` will show you the `web-hello-java` container is running locally. When you are done and want to stop the container, enter `make stop`. Entering `docker ps` again will show you that the container is no longer running. Finally, entering `make clean` will remove the image that you built (`docker rmi -f $(DOCKER_HUB_ID)/web-hello-java:1.0.0`).

To create the service definition, publish it to the hub, and then form an agreement to download and run the service, enter `make publish-service` and `make publish-pattern`, then `make agent-run`. When installation is complete and an agreement has been formed, exit the watch command with Control-C. You may then open the web page by entering `make test` or visiting [http://localhost:8000/](http://localhost:8000/) in a web browser. The published service definition is `service.json` (port `8000:8000/tcp`) and the pattern is `pattern.json`.

## Advanced Details

### Debugging

The Makefile includes several targets to assist you in inspecting what is happening to see if they match your expectations. They include:

`make test` to see if the web server is responding on port 8000.

### All Makefile targets

* `default` - executes the build, and then run targets
* `build` - performs a docker build of the container to create a local image
* `dev` - stops the container if it is running, builds, and then manually runs the container image locally while connecting to a terminal in the container. Type "exit" to disconnect.
* `run` - stops the container if it is running, then manually runs the container locally
* `test` - request the web page from the web server to confirm that it is running and available
* `push` - Uploads your built container image to DockerHub (assumes you have performed a `docker login` and that your `DOCKER_HUB_ID` variable is set)
* `publish-service` - Publish the service definition file (`service.json`) to the hub in your organization
* `publish-pattern` - Publish the service pattern file (`pattern.json`) to the hub in your organization. Note: this is a legacy approach and cannot co-exist with any service deployments on the same host.
* `stop` - halt a locally-run container
* `clean` - remove the container image from the local cache
* `agent-run` - register your agent with the hub using the pattern (`pattern-web-helloworld-java`)
* `agent-stop` - unregister your agent with the hub, halting all agreements and stopping containers

### Authors

* [Troy Fine](https://github.com/t-fine)
* [John Walicki](https://github.com/johnwalicki)

___

Enjoy! Give us [feedback](https://github.com/open-horizon-services/web-helloworld-java/issues) if you have suggestions on how to improve this tutorial.

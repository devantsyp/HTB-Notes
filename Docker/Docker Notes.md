**Docker** - a containerization software enabling developers to build, deploy, run, and manage applications in containers.

**Container** - isolation of a process from the entire system using namespaces and cgroups, core Linux features.
>`namespaces` give each container its own view of the system: its own process tree, filesystem, network interfaces, and hostname. From inside the container it looks like you're the only thing running. From outside, you can see it's just a regular process.
>
>`cgroups` (control groups) limit how much CPU/RAM, and I/O that process can consume.

A containerized app is just a process on the host machine.

**Hypervisor** - software layer enabling one physical machine to host multiple VMs. Also known as a Virtual Machine Monitor (VMM).

**Container Image** - a standardized package that contains everything needed to run an application, including its files, configuration, and dependencies.

**Dockerfile** - text-based script that provides the instructions on how to build the image.

## Commands

`docker build -t DOCKER_USERNAME/DOCKER_APP_NAME .` 
+ `docker build` - tells Docker to build an image by reading a Dockerfile and executing its instructions.
+ `-t` - stands for "tag." This is just the flag that lets you name the image. Without it, the image gets built but assigned only a random ID, which is useless in practice.
+ `.` - the build context. Dot denotes "current directory". Docker sends everything in this directory to the daemon, which is why `.dockerignore` matters - without it you're potentially shipping your entire project folder including `node_modules` or `.git`.

`docker push DOCKER_USERNAME/DOCKER_APP_NAME` 
+ `docker push` - uploads the locally build image to a registry (usually DockerHub). Enables other users to pull it or deploy it from a server.
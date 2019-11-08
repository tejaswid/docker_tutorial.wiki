<a name="understand"></a>
This section is for you to play around a bit with Docker and understand what is going on.  
Skip to the [workflow](./Detailed-Workflows#wfdet) sections if you already know how Docker works.

## Let the journey begin!
The general docker command has the following syntax.
```bash
docker <options> <command> <arguments>
```

A list of all the commands can be checked by simply typing `docker`.
```bash
docker
```

Let us try out a few of them.  
Check the version of docker that is installed.
```bash
docker version
```

Get some information about your installation.
```bash
docker info
```

To know more about about a specific command type the following.
```bash
docker <command> --help
```

## Images <a name="images"></a>
### Hello World!
Let us run a simple docker image. (Note: the machine running docker needs to be connected to the internet for this.)
```bash
docker run hello-world
```
The output will look something like the following.
>```bash
>Unable to find image 'hello-world:latest' locally
>latest: Pulling from library/hello-world
>1b930d010525: Pull complete 
>Digest: sha256:c3b4ada4687bbaa170745b3e4dd8ac3f194ca95b2d0518b417fb47e5879d9b5f
>Status: Downloaded newer image for hello-world:latest
> 
>Hello from Docker!
>This message shows that your installation appears to be working correctly.
> 
>To generate this message, Docker took the following steps:
> 1. The Docker client contacted the Docker daemon.  
> 2. The Docker daemon pulled the "hello-world" image from the Docker Hub.  
>    (amd64)
> 3. The Docker daemon created a new container from that image which runs the  
>    executable that produces the output you are currently reading.
> 4. The Docker daemon streamed that output to the Docker client, which sent it  
>    to your terminal.
>...
>```
You will notice that Docker did not find the image locally and pulled (downloaded) it from somewhere.
By default Docker pulls images from [Docker Hub](https://hub.docker.com) which is a registry of docker images.
Docker Hub hosts a lot of images that are officially maintained by companies that develop the images.

### Search for images
You can search for images on Docker Hub using the `search` command.
```bash
docker search python
```
This will search for the *python* image and will return output similar to the following.
>``` bash
>NAME                             DESCRIPTION                                     STARS  OFFICIAL  AUTOMATED
>python                           Python is an interpreted, interactive, objec…   4637    [OK]     
>django                           Django is a free web application framework, …   892     [OK]     
>pypy                             PyPy is a fast, compliant alternative implem…   216     [OK]     
>kaggle/python                    Docker image for Python scripts run on Kaggle   130                [OK]
>arm32v7/python                   Python is an interpreted, interactive, objec…   42                 
>joyzoursky/python-chromedriver   Python with Chromedriver, for running automa…   38                 [OK]
>centos/python-35-centos7         Platform for building and running Python 3.5…   36                          
>...
>```

You can see the name of the package, its description, where it is officially maintained by the company that develops
the project and if the building of the image on Docker Hub is automated or not.

### Pull (download) images
Once you find the image you are looking for you can pull it.
```bash
docker pull python
```

### Pushing (upload) images to Docker Hub
Images can also be uploaded to an image repository like Docker Hub.
```bash
docker push <image_name>
```
We will not be going into the details of this command as our scenarios of use don't require this.
For further details about this command refer to [this](docker push docker-registry-username/docker-image-name) page.

### Checking list of images in your machine
To check the list of available images in your machine, you can use the `images` command.
```bash
docker images
```
or
```bash
docker image ls
```
If you have been following along, this should show both hello-world and python in the list of images.  
On Ubuntu, these images are stored in `/var/lib/docker` by default.

### Removing images
To remove existing images type the following.
```bash
docker rmi <image_name>
```
or 
```bash
docker image rm <image_name>
```

### Running images
To run an image, you simply use the `run` command. This is what you did with the *hello-world* image earlier.
**Notes**: 
- Under the hood, when an image is `run`, a new container is `created` and `started`.
- If the image is not available (as seen earlier in the hello-world example), Docker searches for the image on Docker Hub by default and pulls it.

Try the following.
```bash
docker run python
```
But nothing really happened.
The image ran and it exited.
This is the expected behaviour as no additional commands or scripts were specified when running the image.

The general format of the run command looks as follows, with `[]` indicating optional arguments and `<>` indicating a required argument.
```bash
docker run [options] <image> [command] [arguments]
```
Richer tasks can be accomplished by supplying these additional options and commands to the run command.

Let us look at the following example.
```bash
docker run -i -t ubuntu bash
```
This does the following. 
- Run the *ubuntu* image
- In the container that is started, run the command *bash*
- `-t` specifies that a pseudo terminal (TTY) is allocated to the container
- `-i` specifies interactive mode, i.e. STDIN (keyboard) is kept open

You can now use this bash from within the container with a contained version of Ubuntu available to you.
Play around and type in some bash commands and explore a bit.
Type `exit` to exit the container and *stop* it.

For more options take a look at the documentation of the run command.
```bash
docker run --help
```

## Containers <a name="containers"></a>
Run the *ubuntu* image again with the *bash* command.
```bash
docker run -it ubuntu bash
```
Notice how the command prompt changes to `root@<some alpha numeric ID>`.
Inside a Docker container, you operate as the **root** user. 
This root user is different from the root user of the machine and is limited to within the container.
The alpha numeric ID is the container ID.

Being a root user inside the container gives you complete control over the container.
You can install any new libraries/packages you want or update existing ones.

Try installing vi using the Ubuntu package manager.
```bash
apt-get install vi
```
Explore a bit creating files, checking contents of the folders, etc. 
Type `exit` to come out of the container and *stop* it when done.

### Listing containers
To get a list of active containers type
```bash
docker ps
```
To get a list of all containers, both active and inactive type
```bash
docker ps -a
```
`docker container ls` can also be used instead of `docker ps` and does exactly the same thing.

By default a random name is given to the container. 
This is shown in the list and is a convenient alias to the docker ID.
**Note**: You can run a container with a chosen name using the option `--name`
```bash
docker run --name monkey python
```
`docker ps -a` should show a recently stopped container with the name monkey

### Remove containers
You can remove containers using the `rm` command.
```bash
docker rm <container_name>
```
**Note**: Using the option `--rm` along with the `run` command automatically removes the container when it is stopped.
```bash
docker run --rm --name donkey python
```
If you now type `docker ps -a`, a container with the name *donkey* should not be in the list.  
Remove all inactive containers just to clean up before proceeding further.

### Stop active containers
You can stop currently running containers using the `stop` command.
```bash
docker stop <container name/ID>
```

### Start inactive containers
You can re-start inactive containers using the `start` command.
```bash
docker start <container name/ID>
```
**Note**: The start command re-`runs` the original command with which the container was run on its first creation.  
  ```bash
  docker run --name donkey ubuntu echo "Donkeys eat grass"
  ```
  Should output `Donkeys eat grass`
  ```bash
  docker start -a donkey
  ```
  Should also output `Donkeys eat grass`, showing that when the container is started, the original command `echo` is run again.

### Execute commands inside active containers
If you have a container that is already running, you can also execute commands inside that container from outside the container using the `exec` command.

Try the following. 
Open up two terminals.
In the first one run an *ubuntu* image with flags `i`, `t` and the command *bash*, and name it as *lion*.
> Terminal 1 - on the host machine
```bash
docker run -it --name lion ubuntu bash
```
In the bash of the container that opens up. Create a new file and add some text into it.
> Terminal 1 - inside the container named lion
```bash
echo "I am the king of the jungle" >> roar.txt
```
Check that the file is created using `ls` and check its contents using `cat roar.txt`.

In a separate terminal check that the container *lion* is running.
> Terminal 2 -  on the host machine
```bash
docker ps
```
Then execute the command *cat*, inside the container *lion* from outside it.
> Terminal 2 - on the host machine
```bash
docker exec lion cat roar.txt
```
>```bash
> I am the king of the jungle
> ```

You can also edit the file from outside the container.
> Terminal 2 - on the host machine
```bash
docker exec lion bash -c "echo 'Everything the light touches is my kingdom' >> roar.txt"
```
Check that the file actually changed in the container.
> Terminal 1 - inside the container named lion
```bash
cat roar.txt
```
> ```bash
> I am the king of the jungle
> Everything the light touches is my kingdom
> ```

Keep the two terminals open for the next section.

### Containers' Filesystem
The filesystem of a container is independent of the filesystem of the host machine. 
When a Docker image is run and a container is created, it creates an isolated filesystem.
Check this by typing `ls` in both the terminals. They will show you different contents.

You can create, modify and delete files in a containers file system.
You can exit, stop or start your container any number of times and the changes you make inside the container will persist until the container is removed using the `rm` command.

Try out the following. In terminal 1 exit the container and run it again.
> Terminal 1 - inside the container named lion
```bash
exit
```
> Terminal 1 - on the host machine
```bash
docker start -ia lion
```
> Terminal 1 - inside the container named lion
```bash
ls
```
You should see the file *roar.txt* and you can check that its contents are the same as before using *cat*.

I encourage you to experiment with the flags `i`, `a`, `t` along with `run`, `start` and `exec` and see how they effect the outputs.

### Committing changes 
If you would like to keep your changes to the container intact, then you have to commit the changes and create a new image out of the container.
This is done as follows.
```bash
docker commit [options] <container> [repository[:tag]]
```
Of the options `-a` for author name and '-m' for a commit message indicating the changes are the commonly used  ones.
*Repository* is usually <your_docker_hub_username>/<image_name> and *tag* is an optional identifier for the image.

For example you can save the changes you made to the *lion* container over the base container *ubuntu* as follows.
```bash
docker commit -a "baboon" -m "The lion roars" lion bab/ubuntu-lion
```
Type `docker images` and check that your new image is created. 
You can also skip the <user_name> in the *repository* if you are not going to upload your images to Docker Hub.

Exit all containers and delete them when done.

## Volumes and Bind Mounts <a name="volumes"></a>
Sometimes we need to grant a container access to files and folders on the host machine that could be source code or data that you intend to use from inside the container.
Or sometimes, you may want to store and access files generated by one container from the host machine or even from another container.

This can be done in two ways, using Volumes or Bind Mounts.

Volumes are good for the following applications.
- Sharing data between containers.
- Storing the container's data on a remote location.
- Migrating data from one host machine to another.
- The directory structure of the host machine is not known. (E.g. / in Ubuntu vs \ in Windows).

Bind mounts are good for the following applications
- Sharing config files between host machine and the container.
- Sharing source code on the host machine with the container.

More details can be found [here](https://docs.docker.com/storage/).

This is done by using the flag `--mount`. You will see the option `-v` or `--volume` but `--mount` is the new preferred command to use. Refer [here](https://docs.docker.com/storage/volumes/) for details.

### Bind Mount
Let us assume that on your host machine, there is a folder */home/username/code* which contains some code that you want to share with a container.
When you start the container you want this code to go into a folder called *src*.

The command to do this using an *ubuntu* image is as follows.
```bash
docker run -it --name ibex --mount type=bind,source=/home/username/code,target=/src ubuntu bash
```
Type `ls` in the bash of the container and check that the folder *src* exists and that it contains the same files as on the host machine. 
You can create files on the host machine and see that these changes are reflected inside the container and vice versa.  
**Notes**: 
- Since by default you are the *root* user inside the container, the files you create in the Bind mount from inside the container will have the permissions as a *root* user. 
Even though it is not the *root* of the host machine, there might be issues when trying to access these files from outside the container.
- Be careful when the target folder on your container is not empty.
In that case, the original contents of the folder on the container are hidden by the contents of the bind mount and may result in a non-functional container.
You can also check details about what folder are mounted on a container by using the `inspect` command.
Type the following command in a separate terminal and check that the `Mounts` section of the output is similar to the following.
```bash
docker inspect ibex
```
>```bash
>"Mounts": [
>    {
>        "Type": "bind",
>        "Source": "/home/username/code",
>        "Destination": "/src",
>        "Mode": "",
>        "RW": true,
>        "Propagation": "rprivate"
>    }
>],
>```

Exit and delete the container when done.

### Volumes
Volumes are independent of containers and need to be created separately on the host machine before being available for a container to use.
This is done as follows.
```bash
docker volume create buffalo
```
This volume is created and managed by Docker.
By default it is created in /var/lib/docker/volumes.

A volume can be mounted when a container is started as follows.
```bash
docker run -it --name ibex --mount type=volume,source=buffalo,target=/src ubuntu bash
```
Once again explore and see that the volume is mounted at the desired folder *src*.
Also type the `inspect` command and check the `Mounts` section.

Volumes have to be removed manually using the following.
```bash
docker volume rm buffalo
```

## Conclusion
I believe that this information is sufficient to start using Docker for code development.
Some of the commands have a few caveats which you will encounter when you use them.
Please refer to their documentation to understand them when necessary.

## Tabula Rasa
Always clean up the images, containers and volumes that you do not need.
Over time, they keep accumulating and will occupy quite a bit of space if you are not vigilant.
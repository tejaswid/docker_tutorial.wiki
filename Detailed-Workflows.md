<a name="wfdet"></a>
### Workflow 2 in detail - Developing inside a Docker Container <a name="wf2det"></a>

1. First ssh into the remote machine where Docker is installed.
    > Terminal of the local machine
    ```bash
    ssh <username>@<hostname>
    ```
2. Use a base image that suits your needs. For example let us pick the tensorflow:latest image.
    > Terminal on the remote machine
    ```bash
    docker pull tensorflow:latest
    ```
3. Run the base image and install additional libraries and packages as necessary.
    > Terminal on the remote machine
    ```bash
    docker run -it --name basec tensorflow:latest bash
    ```
    > Terminal inside the container named basec
    ```bash
    pip install matplotlib
    git clone https://my_graphics_library.com
    exit
    ```
4. Commit these changes you made to the container *basec* as a new image named *baseimg*. 
This is the image that you will use as your base image from now on and will contain everything you need to run your code.
   > Terminal on the remote machine
   ```base
   docker commit -a "best programmer ever" -m "Created base image" basec baseimg
   ```
5. Let us assume that the source code for your program is located on the remote machine at /home/username/code. This can be in sync with a git repository if necessary. The idea is to write and update this code separately and use the remote machine just to run the program.

6. Let us assume that the data that your program requires is located on the remote machine at /home/username/data.

7. Let us assume that there is a folder on the remote machine /home/username/results where the results will be written to by the program. This is defined by the source code of your program.

8. Let us run the image and start a container, say *jungle*, from our base image . We will use *Bind Mounts* to access the source code, data and results from inside the container.
    ```bash
    docker run -it --name jungle \
    --mount type=bind,source=/home/username/code,target=/src \
    --mount type=bind,source=/home/username/data,target=/data \
    --mount type=bind,source=/home/username/results,target=/results \
    baseimg bash
    ```
9. You can run your code inside this container. For example `python src/my_script.py`. The results will be stored in the results folder.
10. Exit the container using `exit`.
11. Update your code from outside the container if required. Commit it and push it to git if necessary.
12. Re-run step 8 and continue the cycle.
13. If you need to install some additional dependencies at any point, install them from inside the container and commit these changes to a new image. Similar to steps 3 and 4.

### Workflow 1 in detail - Developing locally and deploying on a remote <a name="wf1det"></a>
Under Construction
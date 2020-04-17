CemrgApp + Docker
-----------------
To run all of CemrgApp's specialised modules, such as the machine learning pipeline for scar quantification, Docker is required to be installed on the user's computer. We also use Docker to expand and collaborate with other centres' software.

Download Docker
---------------
Docker can be downloaded from:

- [Docker](https://docs.docker.com/install/linux/docker-ce/ubuntu) for Linux.
  - You need to provide access to Docker by following this [instructions](https://docs.docker.com/install/linux/linux-postinstall).
  - WARNING: this will give root access to Docker containers.
- [Docker](https://docs.docker.com/docker-for-mac/install) for macOS.
  - Simple installation and running.
- [Docker](https://docs.docker.com/docker-for-windows/install) for Microsoft Windows.

Configuring Docker
------------------
Before running CemrgApp for the first time, run the following two commands in the terminal:

`docker pull biomedia/mirtk:v1.1.0`<br>
`docker pull orodrazeghi/cemrgnet`

Both commands will ensure the machine has access to all the necessary external software to run the CemrgApp specialised modules. The first command gets the Docker container for all the MIRTK libraries we employ, while the second command gets the Docker container for our in-house automatic segmentation machine learning model.

The time downloading varies with the internet connection. In general, it should not take more than 10 minutes from start to finish. Such process looks as shown below:

[[/Images/CemrgAppDocker.gif]]

The terminal in macOS is in the Applications folder under Utilities, conversely, you can use Spotlight and type "Terminal" to find it quicker.

[[/Images/CemrgAppTerminal.gif]]
This section of the Wiki discusses why the Amazon Web Services (AWS) was chosen to host this project and the setup that was required. The project is live at [http://35.163.94.108/](http://35.163.94.108/).

#### Why AWS?
AWS was chosen for it's cost and flexibility. Amazon offers a one year free trial as long as a given usage limit is not exceeded. This is ideal for such a project.

This is also one of the more flexible services available. It allows its users to install a wide range of software and open any ports, which is important as there are a lot of technologies used in this project.

Also, I had already created an account for a previous module and was familiar with how to use it.

##### Specifications
| Features      | Details             |
| ------------- | ------------------- |
| OS            | Windows Server 2012 |
| Instance Type | t2.micro            |
| Storage       | 30GB                |

For more details, go to [https://aws.amazon.com/ec2/instance-types/](https://aws.amazon.com/ec2/instance-types/).

#### Setup
Hosting this project on AWS required the following setup.

##### Databases

###### Redis
Redis for Windows can be downloaded from [https://github.com/rgl/redis/downloads](https://github.com/rgl/redis/downloads) and run the installer. Redis should now be running as a service.

###### MongoDB
MongoDB can be downloaded from [https://www.mongodb.com/download-center#community
](https://www.mongodb.com/download-center#community). Once downloaded, run the installer and restart the server.

MongoDB should now be installed at `C:\Program Files\MongoDB`. Create a new folder `C:\data\db`. This is where MongoDB stores its data. To start MongoDB, open a command prompt and enter the following commands.

```
cd "C:\Program Files\MongoDB\Server\3.4\bin"
mongod.exe
```

This path might vary depending on the version of MongoDB you installed. Further instructions for installing MongoDB on Windows can be found [here](https://docs.mongodb.com/manual/tutorial/install-mongodb-on-windows/).

##### Python
Python 3 is required to run this application. It can be downloaded from [https://www.python.org/downloads/windows/](https://www.python.org/downloads/windows/). After you run the installer check that it installed correctly and that it is python 3 by running `python -V` in the command prompt to check the version.

Fortunately, pip comes with Python 3.4+ so there is no need to install it separately.

##### Build
As mentioned in the technologies page of this Wiki, browsers cannot interpret TypeScript or SASS. Therefore Webpack is used to build the application. To build the application in production mode the following command is used.

```
npm run build
```

This will build the application to a new folder called `dist`. Once built the files can then be served and displayed by browsers.

##### Serving the files
I chose to use Apache to serve the files as [WAMP](http://www.wampserver.com/en/) was already installed on the Amazon server. In order to make the dist folder the root I had to set the following lines in the `httpd-vhosts.conf` file.

```
DocumentRoot C:/Users/Administrator/Documents/3rd-Year-Project/frontend/dist/
<Directory  "C:/Users/Administrator/Documents/3rd-Year-Project/frontend/dist/">
```

##### Ports
Flask uses port 5000. Therefore, a new inbound rule had to be created allowing port 5000 to be accessed from anywhere in both the AWS console and the server's firewall. Similarly, port 80, the port used for HTTP, also had to be opened.

Once this setup is complete you can run the project by following the steps in the README.md file to clone the repository, setup the virtual environment and install the dependencies.
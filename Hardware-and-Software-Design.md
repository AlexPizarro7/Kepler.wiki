# Hardware
For our service to operate in production we will deploy our builds onto a cloud based server provider. We have decided to use particular software to make our builds easily compatible with any major server provider which allows us flexibility in deciding where we will host this project. For our presentation and our prototype this will be built on a development device; however, much to it's design we use software that allows us the ability to deploy across operating systems regardless of the local configurations.

# Software
For the software that our web application is built on we are using three core services all manged using Docker.


 ![Hardware_Software Diagram](https://github.com/AlexPizarro7/Kepler/assets/56557345/85fcaed8-809a-4d9f-a52e-553d7ec0c49d)

## Docker
We decide to build our application using Docker. Docker is a tool for creating virtual "containers" that can host an application in a replaceable and deterministic way that allows for flexibility in deployment as well as ease of user for development as they are able to test and develop the code exactly as it will be handled on the production environment no matter the developers local operating system. To build the core architecture we use a tool provided by Docker called Docker Compose. Docker Compose allows us to specify specific containers (our three applications) and any particular environment variables or configurations in a simple YAML file. When the build is executed and then brought online a virtual environment is created and the application is operational.

## React
React is our front-end an application hosted using Node that handles client side rendering of the website to the users web browser. React is a Javascript framework that provides state management as well as rendering capabilities in order to display graphically pleasing web pages across any browser that may try to access the website. Being built using Node, this also allows the application to easily integrate many other Jlibraries that can help to provide even more functionality to the core React framework and provide a better development experience to increase the productivity of development. This also allows us to easily integrate tools such as FirebaseUI Auth a free and easy to use solution for user authentication that is free, safe, and vital for security on the website.

## Django
We use Django as our back-end for passing data between the database, third party API providers, and the front end. Django is a server side framework built in python that we will use to connect and compute core application information into our React front-end. Much like React, being built using python allows us access to the large amount of python libraries. This allows us to incorporate specific functionality using tools that have been provided in libraries to allow us to achieve our goals in a easy to understand way.

## Postgresql
For our databse, we decided to go with Postgresql. Django has integrated support for Postgresql, Mysql, and Sqlite but we decided with Postgresql for a couple of core reasons. Postgresql takes the foundations of relational databases but brings them closer to the object oriented paradigm. In short, Postgresql has a lot of features that as our business scales we can take advantage of in order to provide high performance database operations. Even with this decision Django is powerful because if we decide to move databases, Django can seamlessly migrate between instances with only a small amount of lift. Our original implementation will host the Postgresql server using docker, saving the data to the server itself using a volume however as the website traffic begins to scale we would be sure to migrate this solution into a dedicated server that would allow multiple servers to be synchronized.

## Kubernetes
This tool is beyond the scope of our current integration however similar to how we use Docker to containerize our applications we can automate the actual scaling of our web servers by using this tool. How it works is Kubernetes allows us to create clusters of virtual environments, these can act as load balancers and allows our application to spin up and spin down servers as necessary to meet our web traffic demands. This integration would require DevOP support however it is the most cost effective in house solution to manage multiple load balancing servers.

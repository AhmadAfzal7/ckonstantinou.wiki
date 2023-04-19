Welcome to the ckonstantinou wiki!
## What is Flexmeasures and how to use it?
The FlexMeasures Platform is an open-source energy flexibility platform which is intelligent & developer-friendly EMS (energy management system) that enables the integration of distributed energy resources and demand-side flexibility in energy markets and support real-time energy flexibility apps, rapidly and scalable. It turns data into optimized schedules for flexible assets like batteries and PV. It reduces development costs with real-time data intelligence & integrations, and developer support such as API/UI and plugins. User may connect with the platform, register and manage assets, and input or get energy flexibility statistics thanks to its RESTful API.
How to use it-
1)Install postgreSQL and FlexMeasures either using docker or ubuntu. Docker and ubuntu are used to set up and run FlexMeasures on a server or a local machine.
2)We can access FlexMeasures by opening a web browser and navigating to http://localhost:5000/assets. We should see the FlexMeasures login page.
3)We can login using the details and configure the assets there as well.
4)After all this we have to set up our energy system like defining different assets such as solar PV, Battery etc.
 

## All the steps required to have Flexmeasures up and ready-
I tried 2 different methods based on docker( as I was not able to run it properly on my windows as well as subsystem) One is listed on the toy example website and involves just using docker and then typing the commands in cmd and the other is by cloning the FlexMeasures repository in my laptop and then using docker there. (I was very confused on how to actually use FlexMeasures as first I tried using Ubuntu and it was showing errors and then I resorted back to docker but there were many things to learn here). The first method was basically just copying the codes of the toy example in my command window as it requires docker running. It first installed FlexMeasures and run a postgres database and tell FlexMeasures to create all tables. Then it created a network that we can access through our cmd(command prompt). After that, I went inside the container of FlexMeasures and performed the rest of the work. So, Basically for FlexMeasures to get up and ready we need docker running, PostgreSQL, and FlexMeasures files. After that, we can access the assets using the toy battery account. The other method was one in which I installed docker on my laptop, then I cloned the FlexMeasures repository from GitHub to my laptop using the git clone command. Then I built the image of FlexMeasures using the docker-compose build command. I used command window(cmd) to write all the commands but I don't know why it was showing an error regarding the FlexMeasures instance config file. Well, It was a warning error so the commands were still running. Then I started the container of FlexMeasures using docker-compose up and then the server was started. I logged in using toy account details so it was the same assets as before but only the way by which we got access to FlexMeasures UI was different in both cases. So yeah, FlexMeasures was looking like ready in the 2 above cases.

## TOY-EXAMPLE
This example is optimizing our battery storage device, by giving it future day data. We first give the battery a price-tomorrow.csv data(EUR/MW), which tells us that what will be the forecasted electricity prices for the day ahead. We give this data to a sensor which records day-ahead prices with a resolution of 1 hour( meaning that it is the frequency at which data is collected from a sensor, the sensor will provide new data reading at 1 hour). We then made a schedule for the sensor 1 of the battery(which is its charging) by relating it with the price-tomorrow data(optimize it against this data) for a 12 hour window. After that we can actually see that our battery tried to optimize its charging cycle based on the data provided. In a span of those 12 hours it bought the electricity at the cheapest price and sold it back to the grid at the maximum price. After that, we gave solar data to the system to see how the battery would react in case of solar production as well.
![P-1](https://user-images.githubusercontent.com/73241051/232327503-c1e9b850-7dc8-4c39-a0b0-1df01d07289c.png)
![P-2](https://user-images.githubusercontent.com/73241051/232327506-07c0f544-73ea-49dd-abd0-1c3f4b9af61c.png)
![P-3](https://user-images.githubusercontent.com/73241051/232327510-77dd0ca1-8068-410c-bb1d-cd2c43303fcd.png)
![P-4](https://user-images.githubusercontent.com/73241051/232327511-5c6a2841-ef56-4414-9186-817c2a8e481e.png)
![P-5](https://user-images.githubusercontent.com/73241051/232327514-e3c3cd58-a120-4ae2-9bdf-3dc81f3fa400.png)
![P-6](https://user-images.githubusercontent.com/73241051/232327515-a5581b13-ddba-49ef-87ca-cafd33c873ad.png)
![P-7](https://user-images.githubusercontent.com/73241051/232327519-63763bb5-a8ef-4568-82da-9424a77b8bf9.png)
This example works by optimizing its assets (battery) depending on future projected data (e.g., pricing, temperature, etc.). It guarantees system optimization and lower running costs for the user of the system. The steps required to run it and the code used is attached with the above screenshots as well as on the site of toy site.(I have utilized this example with the help of docker instead of Linux)
We start by setting up a Postgres database within a Docker container and then instructing FlexMeasures to create all the necessary tables within that database. As Docker is a platform that allows us to package and run software applications in isolated environments called containers, We use it to run a Postgres database so that we can ensure that the database is running consistently and predictably across different systems.
Then we create a FlexMeasures Network which will be run by multiple containers (In this case FlexMeasures-tutorial-db and FlexMeasures-tutorial-fm) Then we hop on in a container and work our way around the toy example. We then create a new account of FlexMeasures software with the name 'toy-account' with solar and battery as its assets and then give ## sensor data of future so that asset(battery here) will get optimized.


## Python app streaming data with MQTT and show these data in FlexMeasures UI
Code is uploaded(ahmad.py is sending data and ahmad1.py is receiving and then uploading to a server(FlexMeasures here))
![screenshot (44)](https://user-images.githubusercontent.com/73241051/232583661-aeaae843-442e-4496-8150-ad2309da3986.png)
Here is the picture of MQTT explorer showing the uploaded data(which is changing regularly as we assigned random values to it)
### I think so having windows instead of Linux limited the amount of things I could have done in the project.


## Optimization of PV and Battery Energy Storage Size in Grid-Connected Microgrid(A generalised PSO algorithm code using MATLAB is attached-code.m)
PSO Based Algorithm - A metaheuristic (Metaheuristics are a type of algorithm that are used to find approximate solutions to optimization problems) optimization technique called PSO (Particle Swarm Optimization) is inspired by the social behaviour of fish schools and bird flocks. To locate the best answer to a given problem, a population of particles roams a multidimensional search space. Each particle is a potential solution, and its location in the search space reflects the value of the potential solution.
Here, PSO is used to find the minimum points, meaning minimum cost(the objective function is energy cost which needs to be minimized). Particles in space represent PV and BESS module counts, which are initialized randomly. In every iteration, PSO generates random PV and BESS sizes, and their costs are compared with the global best. The lowest value is saved as the new global best. At the end of all iterations’ location, which means PV and BESS sizes, of the global best cost is the optimal point.

We must first identify the objective function(here is the energy cost) that we wish to optimize before we can utilize PSO to solve an optimization problem. A scalar number that characterizes the quality of the solution should be returned by the objective function in response to a collection of input variables(cost of PV, BESS, grid prices etc).
Once the objective function has been established, the PSO algorithm must be set up by defining its parameters, such as the quantity of particles(here it is 50), the maximum number of iterations(100 here), and the boundaries of the search space(Min and Max energy level of BESS). The minimum and maximum values that the input variables can have are specified by the search space bounds.
Then, we initialize the particles(PV and BESS) by allocating their positions and speeds within the search space at random. The value of the objective function at each particle's location in the search space is then calculated in order to assess its fitness.
Based on each particle's best position and the current global best position, we update each particle's velocity and position during each algorithm iteration. The PSO equations are used to perform this update. A stopping requirement, such as a maximum number of iterations or a specified level of convergence, must be satisfied before the PSO algorithm can halt. The algorithm's final position, known as the global best position, represents the best answer to the optimization issue.

### To optimize the PV and BESS while taking energy cost as objective function via FlexMeasures-
- FlexMeasures can be used to analyze past energy use trends. This will enable us to determine the hours of the day as well as the days of the week when we consume the most energy and, theoretically, when we may move our energy use to cheaper grid rates(we can also give future grid price data).
The system should be designed to store extra energy for use during low-cost periods and maximize self-consumption during high-cost periods.(here the grid use is very less as we are aiming for self supported microgrid). We can also give the location input correctly and precisely as the solar irradiance can vary at different locations.

### LIMITATIONS-
Complexity,
Data availability,
Scalability(for large systems),
Variation in RES output, and
Inability to predict correct future conditions.
 






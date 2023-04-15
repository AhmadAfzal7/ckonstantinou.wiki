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




# About our application
## Brief description
&nbsp; &nbsp; _**AlphaCar**_ is a client-server application in which an autonomous vehicle sends a data set to the central hub before and after certain events (car indicating, sudden movements of the steering wheel, etc.) if there is any input from the driver. This data is represented both by videos taken by the car's camera and by specific car parameters.
When the car enters a road area considered unfavourable for autonomous mode, it can request the central server for relevant information related to that road sector.
These details consist exclusively of data recorded by cars that have previously passed through that road sector. Each vehicle has associated both video and XML files (stored in a database), representing the car parameters.

## Application components
- **_Server_ component** - manages and provides resources for customers.
It represents the core of the application.
- **_Client_ component with usage function**
  - **_Image processing_ subcomponent**: processes the videos received from the vehicle (simulation component). The processing results are pushed into a queue where they are managed by the administration component, storing them in a database;
  - **_Input data verification_ subcomponent**: checks if intrinsic car data are in optimal parameters and sends them into a queue;
  - **_Information request_ subcomponent**: the car can ask for additional information about the road (e.g. if the area is considered dangerous);
The subcomponents must run in parallel, so the number of instances is managed by the **_client administration_ component**.
- **_Client administration_ component** - it saves the results of queue calculations and provides new processes for subcomponents of the **_client_ component** with the usage function when the server access request is high (multiple automobiles send data). It creates crash logs and general logs (after each processing) in case of unique situations (EXIT_ERROR, process terminated by Ctrl-C, etcetera).
- **_Simulation_ component** - since there are no vehicles to send the data to the central application, this function is delegated to the **_simulation_ component**, which will send the data to the application. The **_web_ component** provides controlling the volume of data sent and viewing the results.
- **_Web_ component** - integrated with a PHP MVC
  - Emphasizes the functionality of the client-server application.
  - Controls the number of sent data of the simulation component (the number of automobiles that access the application simultaneously) - has the role of making visible the functionality of the entire application: the number of image processing instances, execution times, data saving, etcetera.
  - Highlights the functionality of the **_information request_ subcomponent**.
  - Helps view the results of previous calculations.

## Our Team

* Mihalic Adrian
* Negotin Letiția-Alina
* Palkuc Richard
* Pupe Andreea-Georgiana
* Tomoiu Dan-Cristian (project leader) 


##
&nbsp; &copy; &nbsp; West University of Timisoara, 2021

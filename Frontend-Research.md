# Other weather websites

There are a lot of different ways we can present our website. Ensuring and good user experience and the website is accessible for all people is going to be super important. Below are a few example websites/apps displaying weather information.

## Met Service
 https://www.metservice.com/towns-cities/locations/dunedin/7-days 
![image](https://github.com/user-attachments/assets/70999e8b-c7c8-4d4b-be75-018546293d94)
![image](https://github.com/user-attachments/assets/1bd1d9ab-1a35-4319-af67-2825b3778a3c)

Pros: 
* Simple and easy to look at layout
* Simple colour scheme
* In mobile view information is stacked nicely with important information at the top \
\
Cons: 
* 40% of the page is taken up by non-relevant information on web view 
* Temperature is not made obvious

## OU Department of Physics Weather Station
https://www.otago.ac.nz/physics/energy-studies/weather-station
![image](https://github.com/user-attachments/assets/c957e5b3-bb6c-405e-b85c-2045577e5a95)

Pros: 
* Has Webcam
* Clear Data presentation
* Shows update time
* Simple navigation \
\
Cons:
* Cluttered layout
* Poor responsiveness
* Outdated design
* Hard to read graph
* Lacks interactivity

## Apple Weather
![image](https://github.com/user-attachments/assets/390bb05e-28ce-408b-bd8c-e7736f89ca67)
![image](https://github.com/user-attachments/assets/b7eeff15-47d4-49e3-a8a6-44aabe376449)

Pros: 
* Sleek and modern
* Temperature, location high and lows very obvious
* Animations
* Consistent \
\
Cons: 
* Information density
* Overcrowding

## Weatherwatch
https://www.weatherwatch.co.nz/forecasts/Dunedin
![image](https://github.com/user-attachments/assets/92e93ae4-c65e-46bb-9e99-da2e96775c80)
![image](https://github.com/user-attachments/assets/68f58e1e-7e7f-487e-9ed5-2dfeb7d87eb1)
![image](https://github.com/user-attachments/assets/c228acbd-a545-4785-9204-a85456c71302)


Pros:
* Simple and easy to read
* Makes use of widgets
* Carousel prevents overloading of information on screen \
\
Cons:
* Poor responsiveness
* Ambiguous icons


# Accessibility
Accessibility is about making sure our weather station website is easy for everyone to use, no matter their abilities. We're dedicated to designing a site that’s clear, easy to navigate, and fully inclusive. By focusing on accessibility, we ensure that everyone, including those with disabilities, can easily access and understand the weather information they need. This approach not only makes our site better for all users but also reflects our commitment to serving the entire community effectively.
https://www.nngroup.com/articles/accessibility-inclusivity-study-guide/

# Sketch ideas for frontend
![image](https://github.com/user-attachments/assets/93eeb37a-6c6b-43df-92ef-eef1c7d30eed)
![image](https://github.com/user-attachments/assets/5490bdc1-641a-4bfb-9d5c-36eb0e15d2e2)

# User Experience
We should strive to ensure we provide an overall good user experience for people using our site. A good way to keep a check on this is to following Nielsen's 10 Heuristics consistently: \
* Visibility of system status
* Match between system and the real world
* User control and freedom
* Error prevention
* Recognition rather than recall
* Flexibility and efficiency of use
* Aesthetic and minimalist design
* Help users recognise, diagnose, and recover from errors
* Help and documentation 
\
https://www.nngroup.com/articles/ten-usability-heuristics/


# Graphs

Choosing the right graph is crucial for effectively communicating weather data. Clear and accurate visualizations help users quickly understand complex information. Properly displayed data ensures that everyone can easily grasp what we aim to share. To ensure this we should try to adhere to some of the principal's of Edward Tufte: 
\
* The representation of numbers, as physically measured on the surface of the graph itself, should be directly proportional to the numerical quantities represented
* Clear, detailed and thorough labeling should be used to defeat graphical distortion and ambiguity.Write out explanations of the data on the graph itself.  Label important events in the data.
* Show data variation, not design variation.
* In time-series displays of money, deflated and standardized units of monetary measurement are nearly always better than nominal units.
* The number of information carrying (variable) dimensions depicted should not exceed the number of dimensions in the data. Graphics must not quote data out of context. 
\
https://thedoublethink.com/tuftes-principles-for-visualizing-quantitative-information/

## Line Charts
Best For: Temperature, Humidity, Air Pressure, Windspeed \
Why: Ideal for showing trends over time \
![image](https://github.com/user-attachments/assets/fc057f6f-12c5-4f52-9716-930572abdf5b)

## Bar Chart
Best For: Windspeed, Temperature Ranges \
Why: Great for comparing values at specific times \
![image](https://github.com/user-attachments/assets/19d8549e-3c0c-45b5-b5ec-8fd3293f05bd)

## Area Chart
Best For: Temperature, Humidity \
Why: Highlights the volume of change over time \
![image](https://github.com/user-attachments/assets/bc6526ea-bf8f-4848-a0aa-6929b56e73af)

## Gauge Chart
Best For: Current Windspeed, Air Pressure \
Why: Provides an at-a-glance view of a current value \
![image](https://github.com/user-attachments/assets/08d88b5e-299a-4cdd-b0d0-5c1b2d30bd83)

## Wind Rose Chart
Best For: Wind Direction Distribution \
Why: Simple way to show direction frequency \
![image](https://github.com/user-attachments/assets/9d97801e-4592-4db3-8f6d-ee33a4dd3eab)

## Dual-Axis Chart
Best For: Comparing two related metrics \
Why: Useful for visualizing relationships, eg temperature vs humidity \
![image](https://github.com/user-attachments/assets/db16e1f8-3e05-4a7e-8099-687937bf2653)

## Scatter Plot
Best For: Correlations \
Why: Displays relationships between two variables \
![image](https://github.com/user-attachments/assets/826b2e71-62b4-4b34-9f7d-cd9cc4b87cd6)


## Technology Stack
We have decided to swap to NEXTJS to facilitate control of the back and front end on one server considerations and research made.
Nextjs is built off of react which will allow us to keep this highly usable for our developers while still being able to use react for frontend development.




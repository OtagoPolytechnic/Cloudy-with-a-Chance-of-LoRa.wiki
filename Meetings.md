## Initial meeting notes 25/07
Learn about LoRa and IOT.\
LoRa network - Talk to Martin and Keiran\
Sensors - What is needed? Build/buy? Co2?\
Talk to Martin about sensors.\
Investigate the roof. Rob?\
What kind of gateway do we want?

## Meeting notes 29/07
Keiran talked to Rob about IoT passwords and adding a keypass via the OPs team.\
CO2 sensors are a good place to start on getting sensors working.\
Possibility for adding additional features in the future e.g. Geonet Earthquake API.

## Meeting notes 1/08
Continue on with playing and tinkering, making sure that the team has an even amount of work to do.\
Catch Tom up on what he has missed. 

## Meeting notes 5/08
Samantha is setting up the Postgres Database, Kieran/Tom away.\
Jackson/Ben are investigating sensors/boards to order/use.\
No official catch up today.

Issues to close off this week: 
* [#1 Research Sensors](https://github.com/OtagoPolytechnic/Cloudy-with-a-Chance-of-LoRa/issues/1)
* [ Test existing CO2 Sensors #6 ](https://github.com/OtagoPolytechnic/Cloudy-with-a-Chance-of-LoRa/issues/6)
* [ Build a database for all the data to go in to. #14 ](https://github.com/OtagoPolytechnic/Cloudy-with-a-Chance-of-LoRa/issues/14)
* [ Test temperature sensors #9 ](https://github.com/OtagoPolytechnic/Cloudy-with-a-Chance-of-LoRa/issues/9)


## Meeting notes 8/08
We go up to the roof at 2pm today.\
Start the API for TTN\
get a internet facing server for the webhook up\
Start a frontend?\
Kieran talked to Unifone about getting cameras.

End of day achievements:\
Server for app set up.\
H&S Review for roof access done.

## Meeting notes 12/08
Ben & Tom away.\
Goals for this week: 
* Get the list of sensors that work up and start attempting to fix any feathers that don't work.\
* Start testing the CO2 sensors.
Hardware request was approved.

## Meeting notes 15/08
CO2 sensor breadboard is up and running thanks to Jackson. We can now start wiring up CO2 sensors and place an order for more Adafruit Feather 32u4s.\
Tom has a cloud prediction prototype he wants to run.

## Meeting notes 19/08
Just Jackson and Samantha here.\
Waiting on header pins to finish off CO2 sensors.
Get C02 sensor uploading data to lora for C02 team. \
Put together a mockup example for our webpage. \
Investigate different concepts for displaying data e.g Graphs. \

## Meeting notes 22/08
Ben has drawn up some wireframes, Jackson reimaged the Pi and Samantha set up SSH keys to remote into it.\
Tom has fine-tuned his cloud AI model. It is almost done.\
Keiran is away, Vaughn will (hopefully) bring in header pins so we can finish CO2 sensors. 

## Meeting notes 26/08
Taking a look at the C++ code for CO2 sensors to work out why they aren't transmitting data.\
Vaughn has had a look at Ben's wireframe sketches. Agreed discussion with Tom who wants to visualise data would be beneficial, will follow up on Thursday.\
Kieren is talking to Rob again about going up on the roof to sus out how we are securing the weather station sensors.\
Having a user-friendly interface with the option to open widgets/models/new pages with moee in-depth information. 

## Meeting notes 12/09
To do: 
* Finish reviewing staging and make required changes to push to main.
* Update TTN wiki page on instructions of how to access TTN Console.
* Move finished sensors onto the Weather-Station (Not test) on TTN.
* Get the CO2 sensors to a finished state.
* Get Dust & Temperature sensors working and sending data.

## Meeting notes 26/09
Website frontend updated by Ben.\
Docker and server deployment tweaked by Samantha.\
Gas sensor being worked on by Jackson.\
Samantha to add more routes for data.\
Tom wants an api key to take in data for his AI model.\
Kieren is wanting to make it so the ttgo stops sleeping at a certain point.

## Meeting notes 14/10
Kieren got the TTGO to stop sleeping so we have made a plan to put our sensors on the roof on the 24th.\
Backend/Docker needs fixed after additional routes for the API were added.\
Frontend can have live data added once Backend issues are fixed. 

## Meeting notes 03/03/25
Today we discussed team dynamics and possible roles.\
We also discussed ideas for the project and the direction we want to take, improvements to the website and the weather station housing.\
Our software team (Cam, Bradley and Tylor) will start looking over the codebase.\
Our hardware team (Sophie, Taylah and Kayla) will start playing around with the LoRa module and planning a new build for the weather station.

## Meeting notes 06/03/25
Bradley away.\
Taylah has been figuring out the LoRa module and starting to look into The Things Network, wants to try sending and receiving data.\
Tylor has been speaking with the ops team to get some insight into the project, starting to figure out key passes. Has figured out how to run locally.\
Cam has made a wireframe for a new website, is going to do a dive into the components of the website to gain more understanding.\
Sophie has been redesigning the weather station, has created a 3d model of her idea to figure out measurements. We went up to the roof to measure the space. the design will have to be scaled down to fit the space. A shopping list of materials has been made and sent to Vaughn.\
Kayla has been familiarizing herself with the repo and wiki, has made some edits to the wiki. She has also been helping Sophie with design, speaking with Vaughn about the project direction. Will start planning our first sprint on Monday. 

## Meeting notes 17/03/25
Sprint 1 week 2.\
Taylah has been working with the module and plans to make dummy sensor to send data, will be updating issues as he works. Plans to make his own repo to mess around with code.\
Sophie is learning LoRa while we wait for our parts to arrive.\
Bradley is trying to get the unit tests to work, some are working and some are not.\
Cam has 2 prototypes for the website, had made multiple issues and will update the wiki.\
Tylor is working alongside Cam and helping Bradley with the tests.\
Kayla is reading up on cypress testing.

## Meeting notes 31/03/25
Sprint 2 week 2.\
Some progress has been made, we are waiting for our supplies to build the new weather station and still figuring out the project and how everything works.\
Cam has made the cloud robot and is working on that and the website.\
Tylor is working through the backend stuff. 

## Meeting notes  03/04/25
Sprint 2 week 2.\
Co2 team has new code and Taylah is going to copy it.\
Create LoRa docs.\
Hardware order is delayed and over budget.\
Fake data has been set up.\
Docker is running locally.\
Front end is designed.\
Bradley's work load needs to be reduced.\
Working on production database and getting it connected.\
Cam is working with OPS team for the AI cloud images.\
Front end page structure issues, Cam will fix.

## Meeting notes 07/04/25
Tylor is going to set up docs, research the live production database, he's also thinking about making an FAQ page on the website.\
Sophie is still researching LoRa, and waiting for hardware.\
Kayla is waiting for hardware, updating wiki and docs. Is also looking into team management.\
Taylah has adapted the code from the co2 group, made a pull request and linked issues.\
Bradley is still trying to get the tests done, we are going to redistribute tasks so he has something he can actually do - potentially get him to update the prettier stuff.\
Cam has updated all his wiki stuff, added some more issues, updated the landing page and fixed some some react stuff. AI Cloud detection is coming along nicely. 

## Meeting notes 26/05/25
Sophie and Kayla had to rebuild roof of weather station and make a few design changes.\
Taylah has been de-soldering and re-soldering components.\
Tylor almost finished about page.\
Cam has been working hard on the Cloud AI.\
Bradley is waiting for more of the website to be done before making tests.

## Meeting notes 29/05/25
Sophie and Kayla doing some finishing touches on the build.\
Taylah has de-soldered most parts and is working on putting them back together.\
Tylor helped Bradley run tests.\
Cam connected graphs and cloud AI is almost done.\
Bradley has done some tests.\
Almost ready for deployment
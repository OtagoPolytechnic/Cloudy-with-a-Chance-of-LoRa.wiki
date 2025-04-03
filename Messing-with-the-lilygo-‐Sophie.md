# Setting up TTN
### creating a TTN account
* Create a The thing network(TTN) account at https://id.thethingsnetwork.org/oidc/interaction/pLjzKon1viHwdCHw_hTiu

# Adding stuff to TTN
### Step 1 - Creating an application
* Create an application

![image](https://github.com/user-attachments/assets/4b75f401-0daf-4298-84e2-6044104924cb)

* give it an Application ID it must be unique, and give it and application name. and hit Create application

![{6AEEA208-2CCC-416F-BDC4-C9DD6507A40A}](https://github.com/user-attachments/assets/1450af3d-f2e6-455d-9722-01b7be83b710)

### Step 2 - Adding end device (lilygo)
* After you have created the application you will automatically be in it, if not head to application and click on the one you have just made 
* It should look like this

![{2470B576-765C-4BFD-BCFD-9C2C21EC5FE8}](https://github.com/user-attachments/assets/d3f65fa9-04a2-47cb-b5fa-efc3e28f04e3)

* Click on " + Register end  device" 
* You will now see this 

![{E7D2A8D0-F6BA-4197-BE2C-6D7F72E7088C}](https://github.com/user-attachments/assets/5810d9ca-d75d-4d1c-a040-160bf69e4d5a)

* Under end device type select "enter  ed device specifics manually"

![image](https://github.com/user-attachments/assets/fe6b84b5-808f-4710-9ff5-b95601f44174)

* After that you will see
 
![{5EC7FA46-546C-4194-8F08-4556671A9C3A}](https://github.com/user-attachments/assets/63fd5a7c-7094-4833-90ac-ae5993c04083)

* Select the following 
>  Frequency plan : Australia 915-928 MHz, FSB 2 (used by TTN)

>  LoRaWAN : LoRaWAN Specification 1.1.0

>  Regional Parameters version : RP001 Regional Parameters 1.1 revision A

![{CF4FB720-6CA8-4690-97E4-9A08D038E34B}](https://github.com/user-attachments/assets/88136a97-f2f8-4dcf-94f3-f1ce13c1cb25)

* Once that is done this should pop up

![{58854B6B-0C4A-42D4-98F9-6D0B2CEC2A8D}](https://github.com/user-attachments/assets/7234277c-77ad-4801-89bb-8f77530ad4ff)

* Enter 00 00 00 00 00 00 00 00 and hit confirm 

![{9227567D-2A49-45F0-90EF-8B145CD795F2}](https://github.com/user-attachments/assets/94d0dc47-f8ca-499e-a98f-cb7b9d9bf96c)

* This will then pop up 

![{6AB2EF6F-0CE4-4BE9-9281-3B2E8650421D}](https://github.com/user-attachments/assets/b457c360-2199-4c6b-98c8-a185254ea602)

* Hit Generate on DevEUI, AppKey, NwkKey. A bunch of numbers all pop up. COPY THOSE AND PUT IN NOTES OR SOMTING YOU WILL NEED FOR THE CODE. 

* Give end device Id

![image](https://github.com/user-attachments/assets/9f3c7a7c-1f35-40d9-86c2-106f313134fa)

* Reregister end device 

![image](https://github.com/user-attachments/assets/a2302cb1-883f-4c48-8ecc-420630f85c23)

* End device is now Created and connected to application. 



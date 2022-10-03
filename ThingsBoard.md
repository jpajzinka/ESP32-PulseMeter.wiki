Here I'll document knowledge around ThingsBoard deployment and configuration.

After brief research I decided to collect data in ThingsBoard IOT platform. There were several aspects which I briefly evaluated, and I like ThingsBoard mostly because it has free-community edition, decent documentation and because of simplicity.

# AWS ThingsBoard deployment

To get most of any IOT, "home automation" or what ever server, you need at leas a public IP address through which you can connect your local ESPs with world and which enables you access to the platform from public internet. As a "cheapest" (free) way how to achive it I've deployed the ThingsBoard into free-tier AWS EC2 instance. This is a [guide](https://thingsboard.io/docs/user-guide/install/aws/) how to do it.

In summary you will need following key services:
* EC2 instance
* Elastic IP address (static IP)


# Rule for cumulative values calculation

The ESP client is created to send "loadprofile" data (even though it is without timestamp, so not exactly 15-minutes aligned). The ThingsBoard folder contain definition of rule which can be used to calculate "Cumulative" values. The picture below shows rule design.

![image](https://user-images.githubusercontent.com/64070629/192147149-9dc89e48-e174-48a2-b137-b0d7a8795aa6.png)

# Dashboards

I am putting here temporarily few screenshots - just to prove that I have a working solution ;)

![image](https://user-images.githubusercontent.com/64070629/192850784-114840fa-6bae-4de0-9565-3a8687e45daf.png)

![image](https://user-images.githubusercontent.com/64070629/192850873-f42c6942-36b3-4b68-9987-9efffc5eb3fd.png)

## Temperature sensors
On top of water and gas metering, I have several temperature sensors installed.

![image](https://user-images.githubusercontent.com/64070629/192851039-2071abc0-bf39-48df-acc4-d2c4be1f07f9.png)


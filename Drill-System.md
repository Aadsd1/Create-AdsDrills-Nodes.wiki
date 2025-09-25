Welcome to the Create-AdsDrills-Nodes wiki!

# Introduction to Advanced Drilling  
AdsDrill adds a modular, multi-block drilling system based on the Create mod.  
This guide will help you build, optimize, and unleash the full potential of your drills.  

<img width="402" height="318" alt="Basic" src="https://github.com/user-attachments/assets/ca47ef7a-a0a2-4ef4-912b-be2475aeca16" />

The core component is the 'Drill Core'.  
Attach a 'Drill Head' to begin mining, and connect various 'Modules' to its sides to enhance performance or add new functionality.  

<img width="650" height="350" alt="스크린샷 2025-09-25 122713" src="https://github.com/user-attachments/assets/bc47e8ab-f960-4f6f-adb3-0293a50f6626" />


**Engineer's Goggles** are an essential tool for viewing real-time information about your drill's status, ore node statistics, and more.  
Most detailed settings can be adjusted in the `adsdrill-server.toml` config file. The values in this guide are based on the default configuration.

#   Drill Assembly Basics
A valid drill structure consists of one 'Drill Core', one 'Drill Head', and multiple 'Modules'. Wearing Goggles while looking at the core allows you to instantly check the structure's validity and its current stats.

<img width="250" height="248" alt="스크린샷 2025-09-25 123645" src="https://github.com/user-attachments/assets/f54006fa-d5ff-4b76-a7bb-d7de1fabafbb" />

1. Power Input: Rotational force from Create must be supplied to the 'back' of the Drill Core (the face with normal shaft).


<img width="292" height="285" alt="스크린샷 2025-09-25 123634" src="https://github.com/user-attachments/assets/414c5ccf-6390-4c01-82ab-a16a978570c3" />

2. Head Attachment: The Drill Head must be placed on the 'front' of the Drill Core (with bigger shaft). The head's orientation must also face away from the core.


<img width="205" height="262" alt="스크린샷 2025-09-25 123655" src="https://github.com/user-attachments/assets/d36d717c-3864-441a-b393-6f523d29cfb6" />

3. Module Connection: Modules can be attached to the 'sides' of the Drill Core (the four faces that are not the front or back), either directly or by 
chaining them off of other modules.


Common reasons for an invalid structure include:

<img width="300" height="300" alt="스크린샷 2025-09-25 121251" src="https://github.com/user-attachments/assets/c94bb1bf-7f07-4d68-be8c-7cf0282271fb" />  

- Duplicate Processing Module: Only one of each type of processing module (e.g., Furnace, Crusher) can be installed.


<img width="300" height="300" alt="스크린샷 2025-09-25 121424" src="https://github.com/user-attachments/assets/88537b5a-e948-4211-a029-d29c773b07c8" />
<img width="300" height="300" alt="스크린샷 2025-09-25 121533" src="https://github.com/user-attachments/assets/14b532dc-8f1a-4a8b-8eec-b903191e6e4d" />  

- Module Limit Exceeded: The core's tier determines the maximum number of modules. (Config: brassDrillMaxModules, etc.)


<img width="400" height="300" alt="스크린샷 2025-09-25 121303" src="https://github.com/user-attachments/assets/8b5cf093-4efa-4568-b573-d29053b4ae5c" />  

- Loop Detected: Modules are connected in a way that forms a closed loop.


<img width="474" height="423" alt="image" src="https://github.com/user-attachments/assets/272d6b7e-4e3b-4f05-abfa-44ef40eb68d8" />  

- Multiple Cores: A single drill assembly can only have one Drill Core.


# Heat Management System  
Drills generate heat during operation, which directly impacts their efficiency.  
You can monitor the current heat, efficiency, and overheat status in real-time with Goggles.  
Heat increases based on the Drill Head type and rotational speed.  
When idle, the drill cools down.  
'Heatsink' or 'Coolant' modules can accelerate cooling.

Efficiency Ranges (Default Config): 
- Normal (0 - 39.9%): Operates at 100% efficiency.
- Optimal Boost (40% - 89.9%): Efficiency gradually increases up to a maximum of 2x.
- Overloading (90% - 99.9%%): Efficiency begins to drop off sharply.
- Overheated (100%): The drill shuts down immediately. It will not restart until the heat drops below 30%.  

![i-ea-c-ie-eii-clipchampe-i-i-gif](https://github.com/user-attachments/assets/74be5b34-e05d-43c6-8fff-0b92a2e0db5f)



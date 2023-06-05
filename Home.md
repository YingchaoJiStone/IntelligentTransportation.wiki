# Intelligent Transportation
## Overview
- In contemporary society, with the increasing number of cars on the road, the demand for transportation 
  intelligence is also on the rise. Intelligent transportation is designed to leverage technology and 
  algorithms to improve traffic operation efficiency, reduce congestion and improve traffic safety.
 
- Intelligent transportation systems include three parts: Adaptive Traffic Light System(ATLS), Advanced 
  Driving Assistance System(ADAS), and intelligent transportation application. 

- The ATLS is to implement adaptive traffic light adjustment that senses traffic congestion and gives 
  priority to vehicles in the direction of congestion. This can enhance the efficiency of road traffic and 
  reduce congestion. 

- With regards to ADAS, distance sensing technology, by detecting surrounding vehicles or objects, can be 
  implemented to help drivers better assess their surroundings. Ideally, early warning systems can be put in 
  place to alert drivers of potential collisions during the driving process, thereby reducing the incidence 
  of traffic accidents and improving driving safety. 

- The intelligent transportation app is an application developed based on the Android platform. Users can 
  view the remaining time of the current traffic light, distance sensing information, and real-time alarm 
  information of the car through the APP. Traffic administrator users can use the app to control the current 
  traffic lights.

## Scope
**Project Name:** Intelligent Transportation

**Project Objective:**

Implement adaptive traffic light adjustment that senses traffic congestion and gives priority to vehicles in the direction of congestion.  Enhance the efficiency of road traffic and reduce congestion. Implement distance sensing to help drivers better assess their surroundings.  Implement an early warning system to alert drivers of potential collisions during the driving process, thereby reducing the incidence of traffic accidents and improving driving safety.

**Deliverables:**

A normal traffic light system that implements fixed traffic light changes.
An adaptive traffic system that adjusts traffic lights in real-time by sensing traffic flow.
A distance sensing system that detects the distance of a vehicle from surrounding objects through sensors and sounds an alarm when the distance is closer.
An early warning system can realize vehicle over-speed warnings and collision warnings.
An Android app where the user can view the current traffic light countdown, and the information received by the sensor. And users can control some sensors through the app.

**Project Scope:**
- Design and implementation of a normal traffic system.
- Design and development of an adaptive traffic light system.
- Design and development of a distance sensing system.
- Design and development of an early warning system.
- Design and development of intelligent transportation Android applications.
- Integrated sensors, Wio terminal, embedded software, and Android applications.
- Run and test the entire system.

**Constraints:**
- The deadline for the project is May 21.
- The development group consists of 5 people.
- The projects must meet the standards and requirements in the curriculum.
- The project must be visually presentable.

**Assumptions:**
- The group has sufficient technology and expertise to implement the project.
- The group gets the necessary development tools and sensors.
- Communication and collaboration between project members can be effective.
- Risks during project development can be controlled.

**Risks and Issues:**
- None of the group members have relevant technical knowledge or experience. The ability of the group to apply new technologies is uncertain.
- Project progress may be slowed or interrupted by illnesses or other things.
- Some project features may not be implemented due to a lack of devices.
- Some features of the project may be beyond the scope of implementation and cannot be implemented with existing devices and technology.

**Reference:**
- DIT113 Mini project: system development lecture slides.
- Arduino - Home.
- Check out the Android course.
- Seeed studio.
- Stack overflow.
- Traffic laws.


## The intended usage

**Harry spends long hours driving every day, facing traffic jams and safety risks.**

- The Adaptive Light Control System (ATLS) adjusts traffic light frequency based on real-time traffic flow to reduce congestion. If traffic is flowing normally, the traffic lights will follow the preset frequency for each side of traffic. If the traffic flow on a road with multiple lanes is not equal, the ATLS will adjust traffic light frequency accordingly. For example, if the north roadway has congested traffic flow, the traffic lights will turn green for the north and south roadway more quickly or for a longer period of time than for the east-west so that traffic can pass through. The ATLS will revert back to normal frequency when traffic is flowing evenly again.

- The Advanced Driving Assistance System (ADAS) provides drivers with real-time data on the distance between their car and their surroundings. In a scenario where Harry is driving with the ADAS system and gets distracted while driving, a warning alarm will sound, gradually increasing in volume to get Harry's attention and alert him to the proximity of the vehicle in front.

- The ADAS system also includes a collision warning system that will use algorithms and sensors to detect potential collisions and alert drivers to take corrective action. It will warn Harry if he is accelerating too quickly toward an object in front and if there is a potential for a collision. In this case, the buzzer alarm will sound at a high frequency, warning Harry of the danger and helping to prevent a deadly accident.


## Intelligent transportation system design diagram

![](https://raw.githubusercontent.com/YingchaoJiStone/IntelligentTransportation/main/Android/img/SystemDiagram.png)

## Intelligent transportation requirement

**Functional requirement:**

1. The ATLS system shall monitor the number of cars passing through to determine if there is congestion.
2. The ATLS system shall give priority to the roadway with more vehicles.
3. The ATLS system should ensure that the color of traffic lights is consistent in the north-south direction.
4. The ATLS system should ensure that the color of traffic lights is consistent in the east-west direction.
5. The ATLS system should steer the traffic equally when there is no vehicle on all roadways.
6. The ATLS system should steer the traffic equally when there is an equal traffic jam on all roadways.
7. The ADAS system shall allow the vehicle to detect the distance of the vehicle from the surrounding objects.
8. The ADAS system shall allow an alarm to be sounded when the vehicle is too close to surrounding objects.
9. The ADAS system shall allow an alarm to be sounded when there is a possibility of a collision with the vehicle during the driving process.
10. The Android app shall provide two types of user login: normal user and administrator user.
11. The system should verify the username and password and allow login only when both the username and password are correct.
12. The Android app shall provide a bottom navigation function to implement switching between different modules.
13. The system should allow data interaction between sensors and Android apps.
14. Unregistered users shall only be allowed to view traffic light information.
15. Regular users shall be only allowed to view but cannot control traffic lights through the app.
16. Logged-in users shall be allowed to view the distance of the vehicle from surrounding objects on the app.
17. Logged-in users shall be allowed to view the velocity of the real-time vehicle on the app.
18. Traffic administrator users shall be allowed both view and control the traffic light.
19. The application shall allow the user to control the buzzer through the app to make a sound.
20. The intelligent transportation application shall provide a splash screen when the app starts to be used.

**Nonfunctional requirements:**

  1. The vehicle must be equipped with a device connected to the intelligent transportation system.
  2. The device and phone must be connected to the internet.
  3. The device and phone must have a sufficient power supply.
  4. The user should have a phone to use the application.


## Intelligent transportation user stories

#### **User stories:**
1. As a driver, I want to see traffic signal timing on my phone so that I can know how long I need to wait.
2. As a driver, I want to get more transit time if there is congestion on the road that I am on so that I can pass quickly.
3. As a user, I want to use the bottom navigation in the Android app so that I can switch between different modules easily.
4. As a user, I want to log in to my account so that I can use features unique to the logged-in user.
5. As a driver, I want to link my car to my account in the app so that I can get distance-sensing information and real-time alarm information.
6. As a traffic police, I want to be able to control the traffic lights at the current intersection so that I can adjust the traffic according to the actual situation.
7. As a traffic administrator, I want to be able to monitor traffic flow so that I can make informed decisions about traffic signal timing.
8. As a driver, I want to be warned if my vehicles get too close to another vehicle or object so that helps me to avoid accidents and stay safe on the road.
9. As a driver, I want to be warned if I drive too fast so that it helps me to avoid speeding.
10. As a driver, I want to be warned if there is a risk that the vehicle will hit an object in front of it due to excessive speed while driving.
11. As a driver, I want to be able to control the app to make my car sound when I can not find my car in the parking lot so that I can look for my car based on the sound.
12. As a driver, I want to set sounds so that I can choose to suit my preferences for different types of alerts.
13. As a user I want a splash screen in the start page that, so when I click on the app it appears in the beginning of the application.


## Group contract
| Group Members|What do you like in software engineering?|What would you like to learn in the course?|
| ------ | ------ | ------ |
|Yingchao Ji|Programming can be used to bring ideas to life, and the excitement of achieving breakthroughs often leads to many interesting accomplishments.|C++, git workflow, embedded programming, implementing program control over sensors, and collaborating better with team members.|
|Jessie Johnsson|It offers opportunities for those who are passionate about technology and problem-solving. I enjoy successfully solving problems.|Microcontroller architecture, C++ programming language, hardware interfacing, APIs, libraries, and git workflow.|
|Hassan Saleh|Making a working and functional system using code. The technology relies heavily on software and I want to be a part of that by making my own programs and code.|The basics of C++, git workflow, combining hardware and software, and using microcontrollers. Be better at collaborating and working in a team.|
|Tehreem Asif|The potential for making a positive impact on humanity through software engineering and innovation is both diverse and intellectually rewarding. And it feels smart to be able to do that.|C++, possibilities of creating final software by combining hardware, software, and microcontroller. Improve organizational and team programming experience.|
|Elif YAqoub|Make the world easier to live in. I mean by technology, we could solve many of human daily problems by creating innovative programs and systems.|C++,  how to combine hardware and software, a microcontroller using, and git workflow.|

### Communication and Organization:
-  #### How often are you going to meet?
We plan to meet at school 3 times a week (Monday, Wednesday, and Friday). Each meeting is expected to last around 2 hours, including:
1. Reviewing the progress made on the previous week’s project completion, discussing the plan for the current week’s project, and analyzing the potential risks associated with the project for the current week.
2. Assign tasks for the current week to each member.
3. Incorporate the TA’s feedback into our work projects.
4. Facilitating communication and knowledge-sharing among team members, including techniques, information, and resources, to ensure that everyone stays up-to-date on project progress.
To account for potential time conflicts among team members, we will conduct online meetings as needed.
-  #### Communication channel: Discord
-  #### How are you planning to manage the process?
Our leadership approach will involve sharing responsibilities among team members, with different individuals leading and being accountable for specific tasks. When appropriate, leadership roles can be rotated. The selection of leaders will be based on members’ self-determination, skills, and endorsement from other team members.
We will communicate our opinions thoroughly before making any decisions, and strive to reach a consensus through discussion. If we cannot reach a consensus, we will rely on a majority vote, and the minority will abide by the majority’s decision.
### Team Communication:
-  #### As a group, we all agree to aim for a grade 5.
-  #### How will you try to solve conflicts or disagreements?
In the event of conflicts, we will attempt to resolve them through communication and discussion. If a resolution cannot be achieved, we will vote to make decisions, based on the principle of majority rule and minority compliance. We will try to mediate meetings by understanding the conflict from both sides and coming up with a solution as a middle way to resolve the issue through discussions.
If the team members lack clarity on the project, we will request guidance from the teacher for advice. Alternatively, If conflicts arise between team members and cannot be resolved internally through communication, we will seek assistance from the teacher.

## Git commit message specification
#### Commit message format: 
(Serial number) Type: Title

      

Body

      

Co-Authored-By: Name    Email

- Serial number: Not necessary, when your commit needs to be associated with an issue, you need to use it.
- Type: 
        
       feat (New feature)

       fix (Fix bug)
        
       docs (Documentation)
        
       style (Changing the format that does not affect the operation of the code)
        
       test (Add test)
        
       refactor (Change the structure and design of the code without changing the function, and improve the quality of the code)
- Title: Be short, clear, and use verbs.
- Body: Explain what, why, and how.
- Name: Your name.
- Email: Your email.

#### For example
#1 feat: Implemented find the word

The method finds the first occurrence of a word in a text and returns the index. It returns -1 if the word isn't found

Co-Authored-By: Amin Mahmoudifard   aminmah@student.chalmers.se



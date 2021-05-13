# MEDICINE DISPENSING BOT
## NEED STATEMENT
A hospital needs to automate the process of dispensing medicines to the patients due to the lack of staff and to reduce the human effort. The machine must be dispensed based on the inputs fed by the doctor as per the prescription.

## INTRODUCTION ABOUT MEDICINE DISPENSING MACHINE
It is a kind of computerized medicine storage system which can be easily accessed by the people in emergency without approaching any pharmacy, this machine can be easy installed in the remote areas like long highways, desert areas, remote tribal areas and rural areas. It is a microcontroller and motor based system to dispense the medicines when accessed by the user through an input event, the data pertaining to the medicine storage can be ascertained from the remote area and based on that information refilling the machine can be easily done.

## EXISTING SOLUTION FOR MEDICINE DISPENSING MACHINE
### 1. Medicine automated dispensing system Athos™ Dosys
Athos™ Dosys satisfies the necessity of Medical Institutions that wanted the security and availability provided by medicament automated dispensing systems without the details and additions that increase the cost and complexity.

![https://img.medicalexpo.com/images_me/photo-g/106000-16437483.webp](https://img.medicalexpo.com/images_me/photo-g/106000-16437483.webp)

The Main Cabinet is the automated dispensing cabinet for storing and controlling medications and pharmacy supplies.
Its highly flexible configurations allow up to 14 subframes with a wide variety of degrees of security and bin sizes

### 2. Hero automatic medicine dispenser
![https://i0.wp.com/post.healthline.com/wp-content/uploads/2021/03/1008747-8-Pill-Dispensers-to-Keep-Your-Week-on-Track-Hero-Automatic-Pill-Dispenser.png?w=840&h=840](https://i0.wp.com/post.healthline.com/wp-content/uploads/2021/03/1008747-8-Pill-Dispensers-to-Keep-Your-Week-on-Track-Hero-Automatic-Pill-Dispenser.png?w=840&h=840)

This dispenser offers audible and visual reminders when it’s time to take medication. There’s also an app to remind you or a caregiver. It has an optional PIN password to keep medications safely locked away until it’s time to take them.

### 3. e-Pill MedSmart Plus
![https://i0.wp.com/post.healthline.com/wp-content/uploads/2021/03/1008747-8-Pill-Dispensers-to-Keep-Your-Week-on-Track-e-Pill-MedSmart-Plus.png?w=840&h=840](https://i0.wp.com/post.healthline.com/wp-content/uploads/2021/03/1008747-8-Pill-Dispensers-to-Keep-Your-Week-on-Track-e-Pill-MedSmart-Plus.png?w=840&h=840)

This dispenser is locked by a key, preventing someone from taking medications before the designated time. With up to six daily alarms, individuals are notified in a friendly voice that it’s time to take their medication (with light alarms as well) when the proper time comes. When the pills are ready to be removed, the machine is clearly marked where to press.

### 4. MedaCube
![https://i0.wp.com/post.healthline.com/wp-content/uploads/2021/03/1008747-8-Pill-Dispensers-to-Keep-Your-Week-on-Track-MedaCube.png?w=840&h=840](https://i0.wp.com/post.healthline.com/wp-content/uploads/2021/03/1008747-8-Pill-Dispensers-to-Keep-Your-Week-on-Track-MedaCube.png?w=840&h=840)

MedaCube arrives fully assembled with a touch screen for programming. It offers audio and visual cues (along with the option of phone call reminders) when it’s time to take medications, and caregivers can even record personal voice prompts. Caregivers can receive notifications of missed doses and low supplies. They can also access a complete online chart of dosages. If the device is dropped or tampered with, it will automatically lock down and send a notification to caregivers.

## Have you gone through any DIY project?

### 1. Automatic Pill Dispenser:-
As most pill dispensers are expensive this DIY Automatic pill dispenser was designed in such a way that it will be easy to use and also affordable. It doesn't have any buttons because it will be controlled via wifi using the BLYNK app. It has a dispenser that has 14 slots, which means the pills will last for a week, assuming two people will take one pill in the evening. The 18650 battery will be responsible for powering the electronics, and it can be charged via USB type C.

![DIY pill dispenser](https://hackster.imgix.net/uploads/attachments/1248505/_i1osYcXFgr.blob?auto=compress%2Cformat&w=900&h=675&fit=min)

### 2. Medicine Reminder and Vending Machine:-
When the machine is first booted, the user is asked to set the dose times for all the doses of each day. If two racks are used, up to 28 Doses can be stored in a single refill. Each day, 4 doses can be delivered according to the time set. The LCD displays upcoming doses. The rotary encoder is used to set the time for each dose. Servo motors are used to deliver the medicine to rack and clear the rack if the patient misses the dose. The IR sensor is used to detect the time at which the dose is dropped and taken by the patient and the data is stored in SD card in.csv format. Once the dose is delivered, the speaker plays a tone (a custom audio clip which is dubbing of person reminding to take the dose, followed by a ringtone) to alert the patient to take the dose. LED also blinks repeatedly to provide visual output.

![](https://hackster.imgix.net/uploads/attachments/1139524/_pBoJSiHv1y.blob?auto=compress%2Cformat&w=900&h=675&fit=min)


## COMPONENTS AND SUBCOMPONENTS NEEDED FOR THE PROJECT
|SLNO|COMPONENTS|MECHANICAL/ELECTRICAL|WORKING PRINCIPLE|LINKS|                 
|----|----------|---------------------|-----------------|-----|
|01.|Aurdino UNO|Electrical|It is a microcontroller that can be programmed for performing a desired task|https://www.arduino.cc/en/guide/introduction|
|02.|Motor-driver Module|Electrical|motor driver module uses the H-Bridge technique to control the direction of rotation of a DC motor|https://www.electroduino.com/introduction-to-l298n-motor-driver-how-its-work/#:~:text=L298n%20motor%20driver%20module%20uses,polarity%20of%20its%20input%20voltage.|
|03.|SG90 9G Servo|Mechanical|It is a Digital Servo Motor that receives and processes PWM signal faster and better.|https://robu.in/product/towerpro-sg90-9g-mini-servo-9-gram/|
|04.|Stepper Motor|Mechanical|The stepper motor working principle is Electro-Magnetism. It is an electromechanical device that converts electrical power into mechanical power.|https://www.elprocus.com/stepper-motor-types-advantages-applications/|
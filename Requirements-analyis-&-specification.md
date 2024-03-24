# Software requirement specification for SCVZ

# 1. INTRODUCTION
## 1.1.Purpose 
This document represents the software requirements specification for software intended for collecting and tracking student preferences and their feedback. The intended audience for this document includes software project managers and team leaders, so they can manage the development process, as well as software developers and engineers, so they can create and implement a software solution. Apart from the development of the software, this document serves as a detailed outline of what to expect from the final product for SCVZ. Students and SCVZ student restaurant staff can also benefit from this document as it clarifies the functionalities of the software they are using.
## 1.2. Extent  
Students are complaining about the quality and food offerings that the SCVZ student restaurant has. The software solution will be used as a way to collect student feedback to cater to their likings. After eating a meal, students will be given an option to rate it within a span of 24 hours after the purchase of a menu item. A review can be given only once as it could be misused. The rating system will be a scale from 1 to 5, where 1 is the lowest score and 5 is the highest score. There will also be an optional feature that lets students comment and give more insight. When a menu gets an average rating below the allowed threshold, the SCVZ student restaurant manager will get notified. As the problem is the lack of student feedback, and the software will be used as a way for students to give feedback, the suggested name for the software is SCVZFeeder. This will be an innovative way to accommodate students that use the SCVZ student restaurant so they get what they want. Aside from giving and retrieving information to the restaurant, SCVZFeeder will give students, after a review, gift points that can be exchanged for coupons as an incentive to use the rating feature. It will also allow students to create à la carte orders from the application in order to decrease waiting time in the restaurant. This will only allow students to use it, not general à la carte users. The application will have a status tracking feature so the students have additional information about their pending order. The app will not allow single items that the SCVZ restaurant offers, only menus, as this will make record handling easier. SCVZ student restaurant staff will be able to view a reporting part of the system which gives them the following: tracking the most popular dish of the day/week/month, preparation speed reporting which indicates that a certain à la carte dish is making a crowd and should be adjusted to reduce the time or be outright removed from the offer. At a time, orders can have one of the defined statuses. When a status is changed, the current time will be recorded for tracking purposes.
The defined statuses are shown below in Table 1.

**Table 1: Order Status**
| Status        |
|---------------|
| - Order created |
| - In process    |
| - Food prepared |
| - Served        |

The SCVZ student restauran staff will be able to create a catalogue of all available meals. Each day of the week will have 3 defined menus, where each must have one of the entries from each of the following categories listed below in table 2.

**Table 2: Meal categories**
| Menu entries        |
|---------------|
| - Soup |
| - Main course    |
| - Side dish |
| - Dessert        |

Students will be able to log in the application using their identification card or manually entering their JMBAG and a preset password. The validity of students rights for meal subsidy will be checked againts the ISSR.

## 1.3. Definitions, acronyms and abbreviations 
SCVZ - Student Centar Varaždin, student centar located in Varaždin. The centar offers a range of support services including, but not limited to, accommodation, dining, social and recreational activities, counseling, and academic support services. It aims to enhance the overall student experience, promote wellbeing, and support students' academic pursuits and personal development.

SCVZ student restaurant staff - employees working at the student restaurant. They range from the restaurant manager to the kitchen staff, cashiers, and cleaning personnel. Each member plays a vital role in the daily operations, ensuring that students receive high-quality food and service. The restaurant manager oversees the overall functioning of the establishment, kitchen staff are responsible for meal preparation,  cashiers handle transactions, and cleaning staff maintain the cleanliness and hygiene of the restaurant.

ISSR - Information System of Student Rights, platform that manages and tracks the entitlements and privileges that students have access to. This can include information on scholarships, financial aid, housing benefits, meal subsidies, or other student welfare services.



## 1.4. References
1. “830-1998 - IEEE Recommended Practice for Software Requirements Specifications.” IEEE, 1998. [Online]. Available: http://ieeexplore.ieee.org/servlet/opac?punumber=5841
## 1.5. Document structure
In Chapter 2, SCVZFeeder is put into context and we describe the interaction with users as well as other systems, software solutions, hardware, and communication technologies. Then, we concisely describe the basic functions that the software will perform, the characteristics of the users who will use the software, and the constraints that may affect the development of the software solution.

In Chapter 3, the functional requirements for the software solution are defined to the level that designers and developers can begin to devise and implement solutions, and testers can devise test cases.

In Chapter 4, the non-functional requirements for the software solution are defined, which serve as a template for designers and developers in which direction to develop the software.

Chapter 5 presents the wireframe of the SCVZFeeder graphical interface, which shows how users interact with SCVZFeeder.
# 2. GENERAL DESCRIPTION 
## 2.1. Product perspective 
Users of SCVZFeeder should expect the following features:

- Review feature
- Reward system
- À la carte orders
- Order tracking
- Catalogue creation
- Reporting system

## 2.3. User characteristics
The primary users of SCVZFeeder will be students that use the SCVZ student restaurant. Some students will use it because of the reward system, while others will use it to improve the quality of the food and the offers. Students who can't afford to lose time will utilize the à la carte ordering system.

Apart from students, employees of the SCVZ student restaurant will use it to gain some insight into the situation. The restaurant manager will be notified if a certain menu falls below a certain threshold. 
## 2.4. Constraints 
Developing a software solution for the customer satisfaction system at the SCVZ student restaurant can involve various limitations. Since the system processes the personal data of students, it must comply with GDPR and other local data protection laws. It is important to make feedback anonymous and to secure the storage of personal data. The system must verify students' rights to subsidized meals in accordance with the Information System of Student Rights (ISSR), which may require compliance with specific regulations governing student rights and subsidies. The software solution must be compatible with the hardware equipment already in use at the student restaurant, and with other devices that students might use. Given that the system allows for creating reviews and using coupons for payment, it must implement strong security measures to protect transactions and ensure that points and coupons are secure from unauthorized use. The system must be designed with user experience in mind, including an intuitive interface tailored to both students and staff, fast and efficient menu searching, and timely notifications about order status.
## 2.5. Assumptions and dependencies 
No extraordinary changes to the requirements are expected. Also,
no changes are expected during the development of SCVZFeeder.
## 2.6. Additional information
There is no need for further elaboration.
# 3. FUNCTIONAL REQUIREMENTS
Identifier | FR-1
-|-
Requirement/Name/Claim | The system will provide a performance analytics module for menu items, highlighting sales and feedback scores in a user-friendly dashboard.
Explaination | To enable the restaurant to make informed decisions regarding menu adjustments based on quantitative data analysis, leading to improved customer satisfaction and business performance.
Verification method | Check that the analytics module processes this data accurately and displays it on the dashboard.
Priority [1-5] | 1
Source | SCVZ

Identifier | FR-2
-|-
Requirement/Name/Claim | The system will enable students to login.
Explaination | To enable students to log into the application via their identification card or their JMBAG and preset password.
Verification method | Entering correct user data or use of a identification card should enable logging into the system and its use.
Priority [1-5] | 1
Source | SCVZ

Identifier | FR-3
-|-
Requirement/Name/Claim | The system will enable students to review a meal.
Explaination | The system is designed to allow students to provide feedback on their meals, which is critical for the improvement of the restaurant's service and food quality. The data collected from these reviews can be used to analyze trends in meal satisfaction, identify popular dishes, and isolate issues with specific meals, ultimately guiding the restaurant towards menu items that better align with student tastes and expectations.
Verification method | A confirmation message appears when a review is submited and the student is granted gift points.
Priority [1-5] | 1
Source | SCVZ

Identifier | FR-4
-|-
Requirement/Name/Claim | The system will enable receiving gift points.
Explaination | When a student submits a review they are given gift points which can be exchanged for coupons.
Verification method | After a student submits a review, his gift point balance should increase.
Priority [1-5] | 3
Source | SCVZ

Identifier | FR-5
-|-
Requirement/Name/Claim | The system will enable the creation of daily, weekly, and monthly popular dishes reports, with the ability to track preparation speed and suggest menu adjustments.
Explaination | Intended to optimize food offerings and reduce wait times.
Verification method | The verification will involve conducting end-to-end testing with a set of predefined data inputs to ensure the system accurately compiles and displays daily, weekly, and monthly reports of popular dishes. The tests will check the system's capability to track preparation speed.
Priority [1-5] | 2
Source | SCVZ

Identifier | FR-6
-|-
Requirement/Name/Claim | The system will enable gift point exchange for coupons.
Explaination | Gift points that are given after a review be exchanged for coupons. Coupons can then be used to pay an order. When an order is paid using coupons, the total of coupons should decrease.
Verification method | After receiving gift points, their use should lower the gift point amount, and the coupon total should increase. After using a coupon to pay for an order, the coupon total should decrease.
Priority [1-5] | 3
Source | SCVZ

Identifier | FR-7
-|-
Requirement/Name/Claim | The system will enable à la carte orders.
Explaination | This reduces wait time during critical hours when ordering with the application insted of ordering at the counter. When a order is placed, a order status gets placed and can change.
Verification method | Placing an order should update the order status.
Priority [1-5] | 1
Source | SCVZ

Identifier | FR-8
-|-
Requirement/Name/Claim | The system will enable graphical displays of student satisfaction trends based on historical meal review data.
Explaination | To visualize and understand the evolution of customer satisfaction over time, allowing management to correlate trends with specific operational changes or events.
Verification method | Testing with historical meal review data to validate that the system can process and reflect trends correctly on the graphical displays. Verifying that the graphs update in real-time as new data is entered and that different time periods (daily, weekly, monthly) can be selected and viewed without errors. Cross-referencing the visual data with manual calculations to ensure accuracy.
Priority [1-5] | 3
Source | SCVZ

Identifier | FR-9
-|-
Requirement/Name/Claim | The system will notify the SCVZ student restaurant manager if a menu goes below the allowed rating threshold.
Explaination | If a menu gets enough reviews that are on average under the allowed rating threshold, the restaurant manager will get notified.
Verification method | Create a test environment with a mock database of meal reviews with varying ratings. Automated tests will simulate scenarios where the average ratings for specific menu items fall below the predefined threshold. The system's response to these scenarios should trigger notifications to the restaurant manager.
Priority [1-5] | 1
Source | SCVZ

Identifier | FR-10
-|-
Requirement/Name/Claim | The system will enable optional comments from students.
Explaination | To provide further insight into the quality of the meal.
Verification method | Check using a review with a comment if it went through and is displayed on staff systems.
Priority [1-5] | 2
Source | SCVZ

Identifier | FR-11
-|-
Requirement/Name/Claim | The system will enable students to submit a meal review within 24 hours of their meal purchase.
Explaination | To  ensure that feedback is timely and relevant, reflecting the student's fresh experience with the meal while also preventing misuse of the review system by restricting the review period to a day.
Verification method | Test to confirm that a review option becomes available upon purchase and that it is disabled after 24 hours. Additionally, any attempt to submit a review after this period should be blocked by the system.
Priority [1-5] | 1
Source | SCVZ



## 3.1. Apportioning of requirements / Dynamics of request realization
In the initial version of the software, requierments with the highest priority will be implemented.
This includes:

FR-1 - The system will provide a performance analytics module for menu items, highlighting sales and feedback scores in a user-friendly dashboard.

FR-2 - The system will enable students to login.

FR-3 - The system will enable students to review a meal.

FR-5 - The system will enable the creation of daily, weekly, and monthly popular dishes reports, with the ability to track preparation speed and suggest menu adjustments.

FR-7 - The system will enable à la carte orders.

FR-9 - The system will notify the SCVZ student restaurant manager if a menu goes below the allowed rating threshold.

FR-10 - The system will enable optional comments from students.

FR-11 - The system will enable students to submit a meal review within 24 hours of their meal purchase.

In upcoming versions, these are planed to be implemented:

FR-4 - The system will enable receiving gift points.

FR-6 - The system will enable gift point exchange for coupons.

FR-8 - The system will enable graphical displays of student satisfaction trends based on historical meal review data.

# 4. NONFUNCTIONAL REQUIREMENTS
## 4.1. Software layout

NFR-1 - The system will adhere to a formal and corporate visual style that aligns with SCVZ's branding guidelines.
 
NFR-2 – The system will interact with the user via a graphical interface.

NFR-3 – The system will consist of two separate applications: one designed for student users and another tailored for the staff of the SCVZ student restaurant.


## 4.2. Usability of software

NFR-4 - The system will offer an intuitive user experience requiring minimal training for effective use.
NFR-5- The system will support multiple languages to cater to a diverse user base

## 4.3. Software performance

NFR-6 - The system will exhibit a maximum response time of 2 seconds for any action initiated by the user under typical operating conditions.
NFR-7 - The system will be available 24/7, with a planned uptime of 99.9% excluding scheduled maintenance windows.

## 4.4. Software execution and environment

NFR-8 - the system should work on computers with installed Windows 10, IOS, Linux or newer operating systems

## 4.5. Security and privacy

NFR-9 - All sensitive data within the system shall be encrypted in transit and at rest.

NFR-10 – The system will enable reviews to be anonymous.


## 4.6. Additional requirements

There are no additional requirements.

# 5. WIREFRAMES
## 5.1. Student login
![image](https://github.com/foivz/pi2024-zadace-rbistrici22/assets/162188829/b94d23b7-db9f-4838-bffd-766724a724c7)
## 5.2 Review after meal
![image](https://github.com/foivz/pi2024-zadace-rbistrici22/assets/162188829/d9fad6f5-3fa9-4c65-b77f-92cba4e2950f)
## 5.3 Catalogue creation
![image](https://github.com/foivz/pi2024-zadace-rbistrici22/assets/162188829/9262bc5d-e6b2-4381-beaf-9b25ff350941)
## 5.4 Popular dishes
![image](https://github.com/foivz/pi2024-zadace-rbistrici22/assets/162188829/71304d09-60c6-4a84-adbd-8e9625a61044)



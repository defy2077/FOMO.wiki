# Introduction - Sharing Services - Open Source
The future of mobility: secure, gorgeous UI/UX, fast, & accessible. 

Control and use: robotaxis, drones, delivery vehicles, micro mobility, scooters, and everything else that moves you, or brings you goods.

**Why is it important?**

With increasing amounts of autonomous vehicles in the future, we’re facing a fragmented ecosystem of: security, transaction, payments, user privacy, and hardware-software dependency/control. 
For e.g. it’s 2025, you have the option of 4 different drone networks for picking up your groceries, controlling different variety of drones, with unknown security, and opaque data streaming. This presents the dangers of bad software affecting hardware behavior, routing mistakes in a busy cityscape, insecurity of user data due to many leakage points, overall disparate user experience, inability for cities to regulate, and challenges of sovereign data (e.g. Amazon drones).

Open source and decentralized are fantastic ways of approaching a common good problem, where so many pieces are deeply woven together: hardware manufacturers, service providers, regulators, data networks, and common infrastructure (e.g. roads/airspace). 


**Defy aims to ensure:**

A. Higher security for cities and countries in light of autonomous vehicles

B. Private for consumers, and open for service providers 

C. End of fragmentation, coordination problems, and anti consumer dark patterns


The platonic ideal: A completely decentralized app ecosystem, driven by tokens, with zero intervention, or fear of organized actors taking it down (state/non-state). 
However, it is difficult to have a fully decentralized application due to constraints of quality of service, & human interaction. We're building a future with a lot more mobility providers today accessing customers through a common application from which they can join local servers (much like xmpp/webrtc). These servers belong to private companies/public infrastructure/ hybrid of the 2/ digital cooperatives/ robotaxi fleets/drone fleets/ delivery robots etc.

E.g. In a company that makes scooters called "Citrus", you can simply build your scooters with the framework herein and run your typical access options, e.g. Lock/unlock, book, monitor, charge state, charger identification, user management, maps, etc all from 1 single platform without having to build everything. So that you can focus on making your scooter the best one, and focus on client servicing and providing them with the best customer experience. And the customer gets a secure system.

E.g. A city wants to manage its own fleet of taxis, manage identity of owners, drivers, reduce burden on roads, reduce travel time, and ensure a secure platform for users, e.g. NYC Yellow Taxis
3 parts to the app: 
* 1. Control the vehicle/robot/drone, e.g. (gate unlock/lock, air conditioning, etc) 
* 2. Ride hailing/ supply demand matching map based app
* 3. Data science platform 

**Applications that this framework can be applied to:**
A. fleet management
B. control vehicles from apps (electric scooters, three-wheelers, etc)
* Charging infra
* Get data from fleets and manage the same
* ride-sharing
* supply-demand bridging (Uber of x)
* food delivery
* pharma delivery
* trucking, cargo, logistics
* Dispatch centers
* Employee fleet management
* mobility asset tracking
* battery swapping tracking
* Data acquisition from fleets

Front end: 
rider/user app + driver/robot app + fleet management + god view + dashboards + real-time analytics + debugging + analytics/reporting + data science applications Back end: real time pipeline + batch pipeline + databases + consumer pipelines + pub-sub data pipelines + Security

## **Guidelines:** 
a. Only static memory allocation for hardware 
b. Restrictions first, permissions only if truly needed
c. Privacy of consumers is paramount 
d. Encrypt everything 
e. Less is more, LoC is not a measure of quality, nor is the lack of it 
f. Be reasonable, fanaticism is good to move narratives, but what matters are the evolution of the gradients of choice for the application 
g. Usability everywhere, whether it is through a browser on a low-end device or a messaging service on a phone like telegram 
h. Absolutely no advertisements, anywhere, anytime, anyhow 
j. No data sharing with other tabs/apps 
k. User experience matters more than you'd like to believe, smooth, easy, non complicated. The least steps to get the job done 
l. Think UI/UX of 2077 on hardware from 1977 
m. Make open-source upstream better suited for the intended future use.

## **Roadmap**
### **a. i. Features**
* rider + driver app
* user sign-up/login
* push notifications
* ratings
* messaging w/translation
* price calculator
* ratings/reviews
* geolocation

### **ii. design language and assets**
* UI/UX
* mapping
* key elements

### **iii. fleet management**
* user management
* fleet management
* basic reports

### **b. i. Ride matching and minimal framework of deployment**
* dispatch services
* trip service
* payment service
* users
* products
* cities
* Documents
* background checks
* vehicles
* promos

### **c. data science platform and pipelines**

### **d. ML models**

#   Deploying a Node.js Application on AWS EC2



##  Introduction
 This project demonstrates how to deploy a **Node.js application** on an AWS EC2 instance. Node.js is a
 lightweight and efficient runtime for building scalable web applications, and AWS EC2 provides a flexible
 cloud environment to host them. The deployment process includes launching an EC2 instance, installing
 Node.js and npm, setting up the application files, running the app, and using PM2 for process management
 to keep the application running continuously. This setup ensures that the Node.js application is accessible
 from the browser and remains available even after server restarts.

##  Steps to Deploy
### Step 1: Launch EC2 instance and Establishing a secure connection to your EC2 instance

  1. Launch instance 
[![Screenshot-2025-09-29-211919.png](https://i.postimg.cc/qMCJSsNz/Screenshot-2025-09-29-211919.png)](https://postimg.cc/yksCSSXH)

 2. Copy the SSH command    
   [![Screenshot-2025-09-29-212129.png](https://i.postimg.cc/PrBWnQKS/Screenshot-2025-09-29-212129.png)](https://postimg.cc/CzsBjD38) 
 [![Screenshot-2025-09-29-212102.png](https://i.postimg.cc/ht6ppJTT/Screenshot-2025-09-29-212102.png)](https://postimg.cc/ZWP8q5f5)
 



### Step 2: Update Packages and Install Node.js
  1. Update Package and Install Node
*     sudo yum update 
*     sudo yum install nodejs -y 
   
     [![Screenshot-2025-09-29-212354.png](https://i.postimg.cc/4y2zyM1M/Screenshot-2025-09-29-212354.png)](https://postimg.cc/FkcfnT8g)

*      sudo yum install npm -y 
 *      sudo yum install git 

     [![Screenshot-2025-09-29-212556.png](https://i.postimg.cc/nrNC6t2x/Screenshot-2025-09-29-212556.png)](https://postimg.cc/9wtm7Ksg)

 ### Step 3: Upload/Clone Your Application

 1. Clone the Application
   
*     git clone <git url> 
   [![Screenshot-2025-09-29-212847.png](https://i.postimg.cc/PfCbFffg/Screenshot-2025-09-29-212847.png)](https://postimg.cc/BtG1j0Kp)

 1. Go inside the project folder (node-app) 
 2. Install Dependencies
*     sudo npm start app.js   
*     cd node-app 
*     sudo npm install 
  
   [![Screenshot-2025-09-29-213030.png](https://i.postimg.cc/pVjhFmLN/Screenshot-2025-09-29-213030.png)](https://postimg.cc/t7X40C6D)  

### Step 4: Keep the App Running (PM2)
*     sudo npm install -g pm2 
*     sudo npm start app.js 
   [![Screenshot-2025-09-29-213355.png](https://i.postimg.cc/Cxxxm5Sq/Screenshot-2025-09-29-213355.png)](https://postimg.cc/kBLC5nVJ)

###  Step 5: Deployed the nodejs application
 Copy the Public Key and paste it along with port 3000 in any browser. 
[![Screenshot-2025-09-29-213848.png](https://i.postimg.cc/66zsz03j/Screenshot-2025-09-29-213848.png)](https://postimg.cc/qgtZv22y)

## Summary
 This project shows how to set up a Node.js runtime environment on AWS EC2, deploy an application, and
 manage it using PM2. With this setup, your Node.js app is accessible over the internet and remains available
 even after server restarts


















# Installation
#### If you need to download this program to test or run this program on a local machine as a web server, please follow the below instruction step by step. You will never get wrong.

### Prerequisites
    - Node.js (7.10.0+)
    - Mongo db (3.4.4+)
    - Create an OAugth2 client for your mailbox so that the application can use your mailbox to send emails to the register 
      users. You will get clientId, ClientSecret and refreshToken after you create your OAugth2 client successfully. 

### Installation
1.  Visit my repository davidlin006811/myparrotchat, select git-pages branch, click on the button Clone or download or use SSH git@github.com:davidlin006811/myparrotchat.git.

2. Unzip the files and folders to your target folder (in this case, I copy the files and subfolders to D:\webChat folder);

![capture](https://user-images.githubusercontent.com/22565449/30444210-222ebf36-9950-11e7-9748-448ffc3e09f0.PNG)

3. Edit the file models\email.js. (in this case, the file path is D:\wetChat\models\email.js ), and change the following settings in section smtpTransporter with your OAuth2 user, cleintId, ClientScrect, and refreshToken; Put your email address on mailOptions. In this case, my email address is davidlin006811@gmail.com. 
#### Please pay attention to the line number on the screenshot. It can help you find the settings quickly.

  smtpTransporter settings

  ![mail](https://user-images.githubusercontent.com/22565449/30834535-7fbdf1f6-a221-11e7-870f-3c2f09332dbf.PNG)


  mailOptions

  ![capture4](https://user-images.githubusercontent.com/22565449/30444776-0ab1272a-9952-11e7-90ae-0a4ae52881e1.PNG)

4. Change the link url in routes\users.js. (In this case, my file path is D:\webChat\routes\users.js, and my link is http://localhost:3000)

  ![capture6](https://user-images.githubusercontent.com/22565449/30445665-c25e4fae-9954-11e7-99c3-5d39bd3f87c8.PNG)

  ![capture5](https://user-images.githubusercontent.com/22565449/30445554-525117dc-9954-11e7-9972-5e4a31bfa03a.PNG)

5. Create a subfolder named uploads, and change the file path to the path of the upload folder you created in routes\users.js. (In this case, my file path is: /webChat/uploads)


   ![capture8](https://user-images.githubusercontent.com/22565449/30445862-6fb94c9e-9955-11e7-952b-b0ccb96098d4.PNG)


   ![capture9](https://user-images.githubusercontent.com/22565449/30446022-f18723b8-9955-11e7-8aef-1b472e9b7eb8.PNG)

6. Change the server listening port to 3000

   ![capture10](https://user-images.githubusercontent.com/22565449/30446199-6a4355ce-9956-11e7-8122-72f86b25447b.PNG)

7. Switch to the command line, execute the following commands:
   * cd webChat 
   * npm install

8. Start MongoDB and the application
 
   in command line, execute the following commands:
   * mongod (if your system is Linux, please execute the command: sudo service monogd start)
   * node app
  * if you see "server is running on 3000" in command environment, that means the server runs successfully.

### [Back to README](https://github.com/davidlin006811/myparrotchat/tree/git-pages)





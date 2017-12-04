In this section, i will explain how to install Automatic School Bell v3. Before proceeding this section, please read all the requirements in the install requirement page for successful installation.

The most important thing you should be aware is it needs SQL Server 2008+. So, make sure you install it either Express version or Enterprise version.

#### Step 1: Run the setup

Once you click the setup, it will prompt you access control or admin privilege, you must hit "Yes" to proceed and it will be redirected to installaction overview. Hit "Next" button to continue.

![scr1](https://raw.githubusercontent.com/mirzaevolution/Automatic-School-Bell/master/ScreenShots/install1.PNG)


#### Step 2: License agreement

For this section, select "I accept....." and hit "Next" to continue.

![scr2](https://raw.githubusercontent.com/mirzaevolution/Automatic-School-Bell/master/ScreenShots/install2.PNG)

#### Step 3: Specify database server

This is the most important step. By default, it will automatically specify **"(local)\SQLExpress"** as database server. You must change it based on your database server by selecting list of available server(s). For the "Connect using:" selection, you must set **"Windows authentication credentials of current user"** because Windows service will need this login to fetch data from database. For the "Name of database catalog:" leave it blank because setup will create it for you. Setup will automatically set the **NT Authority\SYSTEM** to have **sysadmin** role by executing script in the background, so you don't need to do further configuration either in configuration files or the database itself :). After finish this section, hit "Next" button.

![scr3](https://raw.githubusercontent.com/mirzaevolution/Automatic-School-Bell/master/ScreenShots/install3.PNG)


#### Step 4: Core installation, executing scripts and running Windows Service

This is the last step, you just need to hit "Install" and it will finish installation process. You can launch it directly by ticking "Launch Automatic School Bell". 

![scr4](https://raw.githubusercontent.com/mirzaevolution/Automatic-School-Bell/master/ScreenShots/install4.PNG)

![scr5](https://raw.githubusercontent.com/mirzaevolution/Automatic-School-Bell/master/ScreenShots/install5.PNG)

![scr6](https://raw.githubusercontent.com/mirzaevolution/Automatic-School-Bell/master/ScreenShots/install6.PNG)

![scr7](https://raw.githubusercontent.com/mirzaevolution/Automatic-School-Bell/master/ScreenShots/install7.PNG)

If you encounter any problem during installation, or even during runtime, please contact me at my twitter **[@mirzaevolution](https://twitter.com/mirzaevolution)**. This program uses Windows Event Viewer to log any error that occurs either during installation or runtime.

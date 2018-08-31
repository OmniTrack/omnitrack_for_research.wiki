## Overview
Before start guiding the installation, we first illustrate an overview of the OmniTrack Research Kit.

### Semantic Architecture

<img src="https://github.com/OmniTrack/omnitrack_research_kit/blob/master/resources/firebase/omnitrack_research_structure.png"/><br>

The OmniTrack Research Kit is installed on your server machine (or a _virtual machine_).
Once you installed the research kit, **you can conduct multiple experiments** on a single platform.

For each experiment, the research kit yields (builds) an independent client app which is based on the OmniTrack mobile code, tailored to the experiment's configuration.

### Technical Architecture 

<img src="https://github.com/OmniTrack/omnitrack_research_kit/blob/master/resources/omnitrack_research_services.png"/>


---

## Step 1 - Prepare a server machine with a public IP 

  OmniTrack backend server is tested on Windows, Mac OS, and Ubuntu. But we recommend to use **Ubuntu** as a live server OS.

  * As a server machine, there are several choices you can choose:

    **Option 1: Use your own facility (desktop or server computer) connected to the internet**<br>You can run the server on your own computer or one provided by your institute. However, make sure that you can keep the machine turning on 24/7, and the machine has a publicly available IP address. 
   
    **Option 2: Use a commercial cloud computing platform**<br>You can use commercial cloud computing platforms which provide a server instance that can be accessed remotely. 
    
      1. Microsoft Azure (https://azure.microsoft.com/services/virtual-machines/linux-and-open/) <br>[[Azure settings guide page|Setting-up-an-Azure-server]]

      1. Amazon AWS (https://aws.amazon.com/ec2/)
      1. Google Cloud Platform (https://cloud.google.com/compute/)
      1. DigitalOcean (https://www.digitalocean.com) 

  * Recommended system specification
    
    <table>
      <tr>
        <th>RAM</th>
        <td> >= 2Gb </td>
      </tr>
      <tr>
        <th>HDD/SSD</th>
        <td> >= 20Gb </td>
      </tr>
      <tr>
        <th>OS</th>
        <td> >= Ubuntu Linux 14.08 LTS </td>
      </tr>
    </table>

  * Make sure the ports are permitted to be accessed from outside:
    
    | Usage | Port |
    | ----- | ---- |
    | API Backend (Node.js) | 3000 |
    | Frontend Web (Angular) | 80 is used by default, but you can use any arbitrary port if you cannot get approval to open the port 80. |
  
  * (Optional) We strongly recommend encrypting the communication using **_HTTPS_**, because your server will receive critical credential information of researchers and study participants. <br>There are popular services that provide free HTTPS certificate, such as LetsEncrypt ([https://letsencrypt.org/](https://letsencrypt.org/)).

---

## Step 2 - Install platform dependencies on the server

**2-1. MongoDB** - Install the latest version of MongoDB community edition.

  * If you are using the GUI version of OS, visit [here](https://www.mongodb.com/download-center#community).
  * Ubuntu : [Using Apt-get](https://docs.mongodb.com/manual/tutorial/install-mongodb-on-ubuntu/#install-mongodb-community-edition)

      Installing MongoDB 3.6 on Ubuntu >=16.04 (Works on 18.x)
       
      ```sh
      > sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 2930ADAE8CAF5059EE73BB4B58712A2291FA4AD5
      > echo "deb [ arch=amd64,arm64 ] https://repo.mongodb.org/apt/ubuntu xenial/mongodb-org/3.6 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-3.6.list
      > sudo apt-get update
      > sudo apt-get install -y mongodb-org
      ```
     
      Then, run MongoDB service:
      ```sh
      > sudo service mongod start
      ```

      Also, register MongoDB to restart on reboot:
      ```sh
      > sudo systemctl start mongod
      ```


  * MacOS : [Using Homebrew](https://docs.mongodb.com/manual/tutorial/install-mongodb-on-os-x/) 


**2-2. Node.js** - Install Node.js.
  * If you are using the GUI version of OS, visit [here](https://nodejs.org/en/download/).
    * Recommended way: use a package manager.
      * [Ubuntu](https://nodejs.org/en/download/package-manager/#debian-and-ubuntu-based-linux-distributions)
        
        ```sh
        > curl -sL https://deb.nodesource.com/setup_8.11.4 | sudo -E bash -
        > sudo apt-get install -y nodejs
        ```
        Make sure you are using the latest version of NPM (Node Package Manager)
        ```sh
        > sudo npm i -g npm
        ```

      * [MacOS](https://nodejs.org/en/download/package-manager/#macos) 

        ```sh
        > brew install node
        ```

**2-3. (Windows / MacOS only) ImageMagick** 

  * [Windows](http://imagemagick.sourceforge.net/http/www/archives.html)
    
  * **Mac OS** - Using Homebrew:
    ```sh
    brew install imagemagick
    ```

**2-4. (Windows / MacOS only) Java Development Kit (JDK)**

  [Download Page](http://www.oracle.com/technetwork/java/javase/downloads/index.html)

---

## Step 3 - Setup a backend server and web frontend

#### 3-1. Clone _The OmniTrack backend server_ source code.

  ```sh
  > cd ~/
  > git clone https://github.com/muclipse/omnitrack_backend_server
  > cd omnitrack_backend_server
  ```

#### 3-2. (Ubuntu only) Run setup in the repository directory

```sh
> sh ./_setup-ubuntu.sh
```

To use a server-side build feature of the research platform, setup an **Android SDK** on the server.

  ```sh
  > sh ./_setup-android-sdk-ubuntu.sh
  ```
  During the process, the console may ask you to choose one of the Java development kit version from the installed list. Insert the index of **Java 8**.

  <img src="https://github.com/OmniTrack/omnitrack_research_kit/blob/master/resources/choose-jdk-version.png">

  Finally, run **source** command as the prompt says:
  ```sh
  > source ~/.bashrc
  ```

#### 3-3. Install Node dependencies
```console
> npm install
```

---

## Step 4 - Run the API server

Along with the frontend Angular, you should keep the API backend server running. (e.g., automatically restart when the machine is rebooted.)

The backend API server is a Node.js app built with [Express.js](http://expressjs.com/), which officially provides several ways (Forever.js, PM2, and SystemD) to keep the server alive.

Here we provide a guide to setup **PM2**.

1. Install **PM2** using _NPM_.
  ```sh
  > sudo npm i -g pm2
  ```

2. Run this command to start (or restart) a deamon.
  ```sh
  > npm run backend-pm2
  ```

3. If a deamon successfully started, you should see something like this:
<img src="https://github.com/OmniTrack/omnitrack_research_kit/blob/master/resources/screenshot-pm2-ran.png">

---


### Step 5 - Publish the Angular front-end


- Using the latest release version (Recommended, a quick way):
  
    Run the shell script in the repository directory: 
    ```sh
    > sh _refresh-frontend-release.sh
    ```

- Building a source code:
  1. Install Angular CLI
  
    ```sh
    > sudo npm install -g @angular/cli
    ```

  2. Build the Angular frontend

    ```sh
    > ng build --aot --prod
    ```
    This process may take tens of minutes by hanging on 92% (UglyfyJsPlugin). While waiting for the completion, you can go through **Step 6** in advance to save your time.

**Your directory path to publish the frontend is _/home/YOUR_USERNAME/omnitrack_backend_server/dist/public_** 

This is a set of pure HTML, CSS, and Javascript file which can be published via diverse web server.

Setup an HTTP server on the system to publish the code in /dist via 80 port.

One recommended server solution is **Apache** - 
[A tutorial for installing and configuring Apache on Ubuntu](https://tutorials.ubuntu.com/tutorial/install-and-configure-apache#0)

**(Ubuntu)**
Install Apache2:
```sh
  > sudo apt-get update
  > sudo apt-get install apache2
```

In the ordinary cases, you will configure your server in /etc/apache2/sites-available/000-default.conf

To edit the file:
```sh
> vi /etc/apache2/sites-available/000-default.conf
```

Overwrite the virtualhost. Replace all the **[DIRECTORY_PATH]** with your frontend directory path: <br>for example, 
assuming that _YOUR_USERNAME_ is _yhkim_,

  > DocumentRoot [DIRECTORY_PATH]_ => DocumentRoot /home/yhkim/omnitrack_backend_server/dist/public

  > <Directory [DIRECTORY_PATH]> => <Directory /home/yhkim/omnitrack_backend_server/dist/public>

  If you cannot open the port 80, use another one.

```apache
<VirtualHost *:80>
  ServerAdmin webmaster@localhost
  DocumentRoot [DIRECTORY_PATH]

  <Directory [DIRECTORY_PATH]>
    AllowOverride all
    Allow from all
    Require all granted
    RewriteEngine On
    RewriteCond %{DOCUMENT_ROOT}%{REQUEST_URI} -f [OR]
    RewriteCond %{DOCUMENT_ROOT}%{REQUEST_URI} -d
    RewriteRule ^ - [L]
    
    RewriteCond %{REQUEST_URI} !^/auth/(.*)$
    RewriteCond %{REQUEST_URI} !^/api/(.*)$
    RewriteRule ^ /index.html
  </Directory>
  ProxyPass /api http://localhost:3000/api
</VirtualHost>
```

Reload apache2 to apply changes:
```sh
> sudo a2enmod rewrite && sudo a2enmod proxy && sudo a2enmod proxy_http
> service apache2 reload
```


---

## Step 6 - Configure a Firebase Project
  
In **Step 7**, you will be asked to upload the **Firebase Admin SDK certificate file**.

[[Follow this detailed guide | Configuring-Firebase-Project-for-OmniTrack-Backend]]


---

## Step 7 - Complete an installation wizard

On your web browser, connect to
```web
[SERVER_ADDRESS]
```

If everything was successful, you will see this screen:

<img src="https://github.com/OmniTrack/omnitrack_research_kit/blob/master/resources/installation_wizard.jpg"/>

Follow and complete the steps on the server initialization panel.

---

## Step 8 (Optional) - Building a master version of the OmniTrack App

Using the Research Kit web, you can build and use your own OmniTrack app, connected to your server.

This is the master version of OmniTrack, where the full functionalities are unlocked, and exclusive to researchers.

with the master version of the OmniTrack app, you can do the following things:

  1. You can use every features in OmniTrack.
  2. You can participate in an arbitrary experiment with an invitation code for debugging purpose.
  3. You can export the tracking entities designed in the app as a template, and use it for the experiment design to deploy the same tracking entities to the study participants. 

### **8-1. Go to server settings**

After signing in the Research website, go to **Settings** on the top navigation bar.
  
<img src="https://github.com/OmniTrack/omnitrack_research_kit/blob/master/resources/building-master/building-master-001.png"/><br><br>

### **8-2. Initialize the Android Build Config** 

  On the _Unlocked OmnitTrack Apps_ panel, click **Initialize** to initialize a new build config for Android.

  <img src="https://github.com/OmniTrack/omnitrack_research_kit/blob/master/resources/building-master/building-master-002.png"/><br><br>

  Then, a new panel will be initialized:

  <img src="https://github.com/OmniTrack/omnitrack_research_kit/blob/master/resources/building-master/building-master-003.png"/><br><br>


### **8-3. Check Package Name**

  Package name is a _unique_ key that the Android OS distinguishes the apps.
  The convention is to reverse the parts of the domain of an website of you or your affiliation, and append the app-specific suffixes. For example, if your affiliation is **hcil.snu.ac.kr**, **kr.ac.snu.hcil.omnitrack** would be a reasonable, unique package name.

  The default value is **io.github.omnitrack.[YOUR_EMAIL_ID]**. You can change this.

#### Note that the master application is on a higher level than the experiments in your server. You should maintain only one package name for the master app on your server, and Do not put the experiment-specific suffix on the package name.


### **8-4. Configure a Signing Keystore**

  To deploy the APK file to participants' Android devices, you should _sign_ the APK file  with your own keystore. The keystore file has (.jks) extension, and can be generated by several ways, including:
    
  1. Using **Android Studio** (See 'Generate Signed APK' in https://developer.android.com/studio/publish/app-signing?hl=en) 
  2. Using Java built-in **Keytool** in command-line
  3. Using a GUI version of the Keytool (See http://keystore-explorer.org/downloads.html)

  Register your jks file to the **Keystore file** field.

### **8-5. Validate the Keystore information**

  After configuring the keystore information, click **Save Changes & Validate the Keystore**:

  <img src="https://github.com/OmniTrack/omnitrack_research_kit/blob/master/resources/building-master/building-master-004.png"/><br><br>


  If the information is all set and valid, you will see this window:

  <img src="https://github.com/OmniTrack/omnitrack_research_kit/blob/master/resources/building-master/building-master-005.png"/><br><br>

  Click **Open Firebase Console** button and go to your Firebase project.

### **8-6. Register the Master App to Firebase Project**

  You will register the information of the master OmniTrack app to your Firebase project.


  1. In _Project Overview_ page, click **Add new Android App**:

      <img src="https://github.com/OmniTrack/omnitrack_research_kit/blob/master/resources/firebase/firebase_004.png"/><br><br>

      In the creation panel, copy and paste the **package name** and **signing certificate** from the dialog in **8-6**.

      For app nickname, use a name which clearly explains that the app is the master app.

      <img src="https://github.com/OmniTrack/omnitrack_research_kit/blob/master/resources/building-master/building-master-006.png"/><br><br> 

  1. Click **Register app** to proceed to the next step.

  1. On the _Download config file_ step, click **Download google-services.json**.

      <img src="https://github.com/OmniTrack/omnitrack_research_kit/blob/master/resources/firebase/firebase_006.png"/><br><br>
   
  1. Ignore the description about putting the file in the Android source code directory.

  1. Skip the step **Add Firebase SDK** and **Run your app to verify installation**. The OmniTrack backend will handle this under the hood.

      <img src="https://github.com/OmniTrack/omnitrack_research_kit/blob/master/resources/firebase/firebase_007.png"/><br><br>


### **8-7. Register google-services.json to the Build Config**

  Return to the OmniTrack web, and register **google-services.json** you downloaded in the previous step to the **google-services.json** field.


### **8-8. Register Third-party API Keys**

Because the OmniTrack app makes use of other self-tracking services, you should insert your API key of these services if you want to integrate. If you do not set the API keys, such services will not be displayed in the app.

One important API key you should add in most case is **Google Maps API key**, as the Location fields use a Google map view. You can get the Google Maps API key in their website (https://cloud.google.com/maps-platform).

Register the API keys in the _Third-party service credentials_ pane:

<img src="https://github.com/OmniTrack/omnitrack_research_kit/blob/master/resources/building-master/building-master-007.png"/><br><br> 


### **8-9. Build the Master App**

After you finished configuration, click **Start Build** button on the bottom of the panel.

The build process will take about 10 ~ 15 minutes depending on the performance of the server machine. The build process is done asynchronously in the server, so turning off the browser won't hurt the process.

On the panel, you can check whether the build process is ongoing or not:

<img src="https://github.com/OmniTrack/omnitrack_research_kit/blob/master/resources/building-master/building-master-009.png"/><br><br>
<img src="https://github.com/OmniTrack/omnitrack_research_kit/blob/master/resources/building-master/building-master-010.png"/><br><br> 

### **8-10. Download the Master App and Test on Your Device**

After the build process finishes, you can see the client information on the _Client Binaries_ list:

<img src="https://github.com/OmniTrack/omnitrack_research_kit/blob/master/resources/building-master/building-master-008.png"/><br><br> 

You can directly download the installation file, or copy a shortened URL to share it to you or colleagues.

#### Do NOT share the master version of the OmniTrack app to study participants. When you conduct an experiment, you will build the experiment-specific version of the OmniTrack app and deploy it to your study participants.
---

> Now you are done with the installation. Refer to [[Starting New Experiment|Starting-New-Experiment]] to start your first experiment with OmniTrack!
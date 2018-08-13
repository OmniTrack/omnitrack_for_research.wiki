## Prerequisite

* **A Live server with a public IP** (OmniTrack backend server is tested on Windows, Mac OS, and Ubuntu. But we recommend to use **Ubuntu** as a live server OS.)

* Make sure your server receives port **_80_** and **_3000_**. They are used by a frontend Angular and a backend API server, respectively.
  
* (Optional) We strongly recommend encrypting the communication using **_HTTPS_**, because your server will receive critical credential information of researchers and study participants. <br>There are popular services that provide free HTTPS certificate, such as LetsEncrypt ([https://letsencrypt.org/](https://letsencrypt.org/)).


## Step 1 - Install platform dependencies on the server

* **MongoDB** - Install the latest version of MongoDB community edition.

  * If you are using the GUI version of OS, visit [here](https://www.mongodb.com/download-center#community).
  * Recommended way: use a package manager.
    * Ubuntu : [Using Apt-get](https://docs.mongodb.com/manual/tutorial/install-mongodb-on-ubuntu/#install-mongodb-community-edition)
    * MacOS : [Using Homebrew](https://docs.mongodb.com/manual/tutorial/install-mongodb-on-os-x/) 


* **Node.js** - Install Node.js.
  * If you are using the GUI version of OS, visit [here](https://nodejs.org/en/download/).
    * Recommended way: use a package manager.
      * [Ubuntu](https://nodejs.org/en/download/package-manager/#debian-and-ubuntu-based-linux-distributions)
      * [MacOS](https://nodejs.org/en/download/package-manager/#macos) 

* **(Windows / MacOS only) ImageMagick** 

    * [Windows](http://imagemagick.sourceforge.net/http/www/archives.html)
    * **Mac OS** - Using Homebrew:
      ```
      brew install imagemagick
      ```
* **(Windows / MacOS only) Java Development Kit (JDK)** 

    [Download Page](http://www.oracle.com/technetwork/java/javase/downloads/index.html)

## Step 2 - Setup a backend server and web frontend

#### 1. Clone or download and extract a zip file of the source code of _The OmniTrack backend server_.

  The clone case (Ubuntu/MacOS):
  ```
  git clone https://github.com/muclipse/omnitrack_backend_server
  cd omnitrack_backend_server
  ```

#### 2. (Ubuntu only) Run setup in the repository directory

```
sh ./setup-ubuntu.sh
```

To use a server-side build feature of the research platform, setup an **Android SDK** on the server.

```
sh ./setup_android_sdk_ubuntu.sh
```


#### 3. Install Node dependencies
```
npm install
```
This process may take some time.

#### 4. Publish the Angular frontend

- Using a distributed version:
  1. Download the latest release


- Building a source code:
  1. Install Angular CLI
  
    ```
    sudo npm install -g @angular/cli
    ```

  2. Build the Angular frontend

    ```
    ng build --aot --prod
    ```

After building the source, the research kit web application is built in _/dist_ folder.
This is a set of pure HTML, CSS, and Javascript file which can be published via diverse web server.

Setup an HTTP server on the system to publish the code in /dist via 80 port.

One recommended server solution is **Apache** - 
[A tutorial for installing and configuring Apache on Ubuntu](https://tutorials.ubuntu.com/tutorial/install-and-configure-apache#0)

**(Ubuntu)**
Install Apache2:
```
  sudo apt-get update
  sudo apt-get install apache2
```

In the ordinary cases, you will configure your server in /etc/apache2/sites-available/000-default.conf

To edit the file:
```
vi /etc/apache2/sites-available/000-default.conf
```

Overwrite the virtualhost. Replace all the **[YOUR_USERNAME]** with user Linux username in the directory path.

```
<VirtualHost *:80>
  ServerAdmin webmaster@localhost
  DocumentRoot /home/[YOUR_USERNAME]/omnitrack_backend_server/dist/public

  <Directory /home/[YOUR_USERNAME]/omnitrack_backend_server/dist/public>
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

Restart apache2 to apply changes:
```
sudo service restart apache2
```

## Step 3 - Run the API server

Along with the frontend Angular, you should keep the API backend server running. (e.g., automatically restart when the machine is rebooted.)

The backend API server is a Node.js app built with [Express.js](http://expressjs.com/), which officially provides several ways (Forever.js, PM2, and SystemD) to keep the server alive.

Here we provide a guide to setup **PM2**.

1. Install **PM2** using _NPM_.
  ```
    sudo npm i -g pm2
  ```

2. Run this command to start (or restart) a deamon.
  ```
    npm run backend-pm2
  ```

3. If a deamon successfully started, you should see something like this:
<img src="https://github.com/OmniTrack/omnitrack_research_kit/blob/master/resources/screenshot-pm2-ran.png">


## Step 4 - Complete an installation wizard

## Step 5 - Register as a super user
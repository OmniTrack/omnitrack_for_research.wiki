To update your research kit to the latest version, first connect to the server with SSH.

#### 1. Go to the directory of the research backend
  
  ```sh
  > cd omnitrack_backend_server
  ```

#### 2. Pull the latest code

  ```sh
  > git pull
  ```
If the console says **_Already up to date._** and nothing is downloaded, it means that you are already running the latest version of the OmniTrack. Skip the rest of the steps.

#### 3. Update dependencies

  ```sh
  > npm install
  ```

  The console may say that you should fix the audits from the dependencies. If then, use the command:
  
  ```sh
  > npm audit fix
  ```

#### 4. Rebuild the front-end web app
  Run the predefined script to rebuild the web app and restart the web server.

  - **Apache2** (default in our guide):
    ```sh
    > sh _refresh-client-apache2.sh
    ```
  
  When the build process finishes, the console may ask you to enter your password to restart Apache2.


#### 5. Refresh the back-end server

  Run the NPM command to rebuild the server code and restart the service.

  - **PM2** (default in our guide):
    ```sh
    > sh npm run backend-pm2
    ```
  
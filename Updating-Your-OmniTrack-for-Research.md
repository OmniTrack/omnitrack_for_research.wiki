When you sign in the research dashboard, you will sometimes see a notification like this:

![](https://github.com/OmniTrack/omnitrack_for_research/blob/master/resources/new_version_notification.png)

This indicates that we released the newer version of research dashboard. 

To update your research kit to the latest version, first, connect to the server machine with SSH.

#### 1. Go to the directory root.
  
  ```sh
  > cd ~/
  > cd omnitrack_backend_server
  ```

#### 2. Pull the latest code

  ```sh
  > git pull
  ```

If the pull process fails with messages like 
```
error: Your local changes to the following files would be overwritten by merge:
  package-lock.json
```
Then, checkout current repository and pull it again.
```sh
> git checkout .
> git pull 
```

#### 3. Update dependencies

  ```sh
  > npm install
  ```

#### 4. Reload the frontend code
  Run the predefined script to download the latest release of the frontend code.
  
  ```sh
  > sh _refresh-frontend-release.sh
  ```

#### 5. Refresh the backend server

  Run the NPM command to rebuild the backend server code and restart the service.

  - **PM2** (default in our guide):
    ```sh
    > npm run backend-pm2
    ```
  
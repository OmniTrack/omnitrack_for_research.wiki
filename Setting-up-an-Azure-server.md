This page describes a step-by-step guide to setup a cloud server on **Microsoft Azure**.

1. Create a developer account in https://azure.microsoft.com (You can use the existing hotmail or outlook.com account)
---
2. On a **dashboard** page, click a **Create resources** button.
    <img src="https://github.com/OmniTrack/omnitrack_research_kit/blob/master/resources/azure-001.png"/>
---
3. Select **Compute**, and Choose **Ubuntu Server**.

    <img src="https://github.com/OmniTrack/omnitrack_research_kit/blob/master/resources/azure-002.png"/>

---
4. Complete the Basics form.
    
    - For **Username**, the username will be used as the Ubuntu account name. You will use the username when you connect the server via SSH.

    - For **Authentication type**, choose **Password** to conveniently access to the server console via username and password. If you already have a SSH public key or prefer to use it, setup the SSH public key.    

    - Be careful when choosing **Location**. This is the location where your server will physically exist, and it affects the network speed if users are far away. Choose the nearest one to your study participants pool.


    <img src="https://github.com/OmniTrack/omnitrack_research_kit/blob/master/resources/azure-003.png"/>

---
5. Choose VM size.

    Remember to minimum requirement of the OmniTrack backend server: RAM >= 2Gb.
    Because Azure is a cloud computing platform, you can change the performance of server afterwards.
    
    We recommend to start with a high performance machine with >=4Gb RAM, and downsize it after you finish the installation and build process, if your budget is not affordable to maintain it.

    <img src="https://github.com/OmniTrack/omnitrack_research_kit/blob/master/resources/azure-004.png"/>

---
6. Configure IP address to be static.

    On the next panel (Settings), click **Public IP address**.

    <img src="https://github.com/OmniTrack/omnitrack_research_kit/blob/master/resources/azure-012.png"/>

    <br>Set **Assignment** to be **Static**. This will prevent your server IP address from changing over time.
    
    <img src="https://github.com/OmniTrack/omnitrack_research_kit/blob/master/resources/azure_013.png"/>

    <br>Press **OK** to apply the change.
---
7. Open Port 80 and 3000

    We will configure the **Network security group** to open port 80 and 3000 for OmniTrack.

    Set the group setting **Advanced**, and click **Network security group**.
        
    <img src="https://github.com/OmniTrack/omnitrack_research_kit/blob/master/resources/azure-005.png"/>


    <br>(1) **Create new** => (2) **Add an inbound rule**

    <img src="https://github.com/OmniTrack/omnitrack_research_kit/blob/master/resources/azure-006.png"/>



    <br>Switch to **Basic** mode on _Add inbound security rule_ panel.

    <img src="https://github.com/OmniTrack/omnitrack_research_kit/blob/master/resources/azure-007.png"/>

    <br>Configure ports and name. Set **Port ranges** to **80, 3000**. Name can be arbitrary. 

    <img src="https://github.com/OmniTrack/omnitrack_research_kit/blob/master/resources/azure-008.png"/>

    <br>Press **OK** to apply the change.
---

8. Complete the VM creation. 

    Write down the **Public IP address** somewhere. It is the **address of your server**.

    <img src="https://github.com/OmniTrack/omnitrack_research_kit/blob/master/resources/azure-011.png"/>

    When you run the OmniTrack server, this address will be used on the web browser.
    
9. Connect to the server via SSH

    Using an arbitrary SSH application to connect the server you created.
    
    <table>
      <tr><th>IP Address</th><td>The __public IP address__ in Section 8</td></tr>
      <tr><th>Username</th><td>The username you configured in Section 4</td></tr>
      <tr><th>Password or Public key</th><td>The password or SSH public key you configured in Serction 4</td></tr>
    </table> 
   
    - **Windows**: use **Putty** ([Putty Download page](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html))
    - **Mac OS**: use a built-in **Terminal** app.

        On terminal, use **ssh [username]@[address]** command to connect to the server:
        ```ssh
        > ssh yhkim@123.45.678.90
        ```
---

### Now you are done with Azure!
Go Back to [The installation guide](../Installation-Guide) to proceed installation.
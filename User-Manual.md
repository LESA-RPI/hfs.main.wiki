# Using the Device
Follow these simple steps to operate the device!

0. Make sure the ESP32 is plugged into the device
1. Plugin the device and turn it on
2. Point the device at a plant, roughly a half meter away
3. Dark adapt the plant (optional)
4. Navigate to the server page and run one of the sensor programs (see below)!

# Accessing the Server
Assuming the Raspberry PI hosting the server is plugged in and in range to connect to the SLERC3 network, the frontend can be accessed by navigating to the server's webpage and the backend can be accessed via SSH. The IP is usually in the range of `192.168.1.X`, but the exact IP can change each time you unplug the server for an extended period of time. To check which IP the server is using, download an IP scanner tool such as [this one](https://www.advanced-ip-scanner.com/) and look for the device named `biosense1`. Then, to navigate the the frontend, go to `http://192.168.1.X:3000` on your browser. To access the backend, SSH to the server by running `ssh biosense1@192.168.1.X` and entering `biosense1` as the password.

> NOTE: The current working server PI is the one with the label "2"

On the frontend, there are a few tabs on the left hand side. By default you are on the Dashboard page, which allows you to control any sensors connected to the server via Bluetooth. As of now, the `Check for Updates` button is untested (read: does not work). 

The `Data` tab displays the last 20 readings logged in the database. For whatever reason, the timestamps don't work properly. This should be fixed at some point. If you ever want to download data en mass from the database, there is a very simple query API availible as well. navigate to `http://192.168.1.X:3000/api/db?id=*&limit=100` and the server will return the requested data in json format (once again sorted via timestamp).

As of now, the graph pages also do not work (its likely because they have been configured to only graph sensor id 0 or that the graphs just broke, at this point its probably better off rewriting that whole file using the hooks and libraries setup as a baseline). 

Lastly, the `Logs` tab shows the most recent logs from the server and any connected sensors. This log screen is something I quickly hacked together, and as such it has many flaws such as:
* It does not work unless you are viewing it in dark mode
* You need to click the `Logs` button to reload the page and see any new logs, there is no auto updater
* Reloading the page causes you to go back to the `Dashboard` page
* The `Restart` button in the top corner may or may not work, I do not remember
* It only displays the most recent n logs due to a limit on the log file size (this can and should be increased in the future, just change the maxBytes in the `handler = RotatingFileHandler(log_name, maxBytes= 3 * 1024, backupCount=1, encoding=None, delay=0)` line in the `bt-central.py` file

While on the server, there are a few things you may want to do, and some helpful code snippets that will help with that. A few of these commands depend on what version of the server you are running (older versions split `hfs.service` into two services), so make sure to try both versions if one does not work. These commands must be run while SSH'd onto the server. If you need more help, check out the [README](https://github.com/LESA-RPI/hfs.main/blob/main/sensor/server/README.md) file for the server.

##### Checking the Server Status

```
sudo systemctl status hfs-local.service
```
```
sudo systemctl status hfs.service
```

##### Restarting the Server

```
sudo systemctl restart hfs-local.service
```
```
sudo systemctl restart hfs.service
```

##### Updating the Server
Take note that if you want to update the server to a branch other than main, just replace the link `https://github.com/LESA-RPI/hfs.main/archive/refs/heads/main.zip` with a link to the proper branch (i.e. `https://github.com/LESA-RPI/hfs.main/archive/refs/heads/server-ui.zip`).

```
wget -O hfs.zip https://github.com/LESA-RPI/hfs.main/archive/refs/heads/main.zip && sudo unzip -o -j hfs.zip hfs.*/sensor/server/* -d /usr/local/src/hfs/ && rm hfs.zip && (cd /usr/local/src/hfs && sudo mkdir -p devices && sudo mkdir -p public && sudo mv -v *.html public/ && sudo mv -v *.css public/ && sudo touch public/public.log)
```

##### (Re)Installing the Server
If you think you need to do this, you are probably wrong. Please only run this if the PI has been corrupted beyond repair and you had to completely wipe it or if there is a new PI you are setting up as a server. 

> WARNING: Installing this takes an absurdly long time (10+ hours), so using the screen command is absolutely nessesary to prevent SSH timeout from occuring. Why does it take so long you may ask? Well, we rebuild both Node.js and Python from source. Yea.

```
wget -O hfs.zip "https://github.com/LESA-RPI/hfs.main/archive/refs/heads/main.zip" && sudo unzip -o -j hfs.zip 'hfs.*/sensor/server/*' -d /usr/local/src/hfs/ && rm hfs.zip

screen -S install

sudo sh /usr/local/src/hfs/install.sh
```

To detach from the screen, press `Ctrl-A` then `d`. To see detached screens, type `screen -ls`. To reconnect to the screen, type `screen -r install`. FInally, once the download is completed, make sure to close the screen (after detaching) with `screen -X -S install quit`.

##### Viewing the SQL Database

```
su - postgres -c 'psql -c "SELECT * FROM data ORDER BY timestamp DESC LIMIT 20"'
```

##### Clearing the SQL Database
This command will permenantly delete the entire SQL database, be warned.

```
su - postgres -c 'psql -c "TRUNCATE data"'
```

##### Starting the Bluetooth Services
This should only be done if the Python script is not working and needs to be debugged. Having multiple instances of this file running can cause issues, so do not run this command while the server is operational.

```
sudo python3 /usr/local/src/hfs/bt-central.py
```


# Accessing the Sensor
This will either be a quick ten minute thing or the worst expirence of your life. Good luck. 

If you just want to remotely deploy code to a client, look at the guide [here](https://github.com/LESA-RPI/hfs.main/tree/dev-deploy). For this to work, the client must be able to access the SLERC3 network. In addition, it might take a while for it to realize it should update in the first place. Plugging into the device and watching its command line helps greatly (described in the other guide I will link in a second). Just keep trying, we have had to wait 5+ minutes before it actually found the update on boot. 

If you broke the boot.py file (and by extension prevent the remote update from running) or if you just want to program in a more efficient way (and reccomended) way, check out this guide [here](https://github.com/LESA-RPI/hfs.main/blob/main/sensor/client/README.md). And yea, that's right, remote updates are not the reccomended way to do things. **But** they will work no matter how horribly your computer wants to treat you.
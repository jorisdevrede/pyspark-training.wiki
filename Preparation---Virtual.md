You can do this training either on the Databricks Community Platform, or use the prepared virtual that you can run locally on VirtualBox. These are the steps to get started with the virtual on a Windows machine.

<br/>

1. Open to the resource page.

   Go to [resource page](https://www.dropbox.com/sh/m0sf2hw3d39va1q/AAAWnrdV--Uu67VUaC2vlMkfa?dl=0) on Dropbox. This is a folder that contains everything you need to get up and running.

<br/>

2. Download and install VirtualBox.

   Get the `VirtualBox-6.0.0-127566-Win.exe` installer from the resource page and run it to install VirtualBox.

<br/>

3. Download and install VirtualbBox Extension Pack.

   Once you have installed VirtualBox you can get the `Oracle_VM_VirtualBox_Extension_Pack-6.0.0.vbox-extpack` from the resource page and install that too. Just double click the downloaded file and VirtualBox will take care of the rest.

<br/>

4. Start VirtualBox

   If you haven't already done so, start VirtualBox.

<br/>

5. Download and import the PySpark Appliance.

   Get the `spark-1804.ova` appliance from the resource page and save it to your local machine. In VirtualBox go to `File; Import Appliance...` and select the appliance you just downloaded. 

<br/>

6. Start the imported virtual.

   When your are done importing the appliance, it will appear on the left hand side of VirtualBox. Select it and press start to fire it up.

<br/>

7. Open a terminal.

   Once the desktop of the virtual appears you can either go to `Start; System Tools; LXTerminal` or press `Ctrl + Alt + T` to open a terminal.

<br/>

8. Start PySpark shell.

   Type `/opt/spark-2.4.0-bin-hadoop2.7/bin/pyspark`, hit Enter and you are ready to go!

   **NOTE** The csv for the exercises is located under `/home/ubuntu/data/wiki_movie_plots_deduped.csv` on the virtual or you can get it from the resource page.

<br/>

# TASK 3

This task is used for system monitoring and logging helps in checking the availability of the system.

---

## 1. Create a log script for the uptime.

Creating the /usr/local/bin directory if it doesn't exist. And writing the script content to the file.

A timestamped message is appended to the log file. And the system uptime output is also appended to the same log file.

![Alt Text](/materials/Task3/Step10.png)

![Alt Text](/materials/Task3/Step11.png)

Making the script executable by adding execute permissions.

![Alt Text](/materials/Task3/Step12.png)

---

## 2. Create the service unit file

Ensures the /etc/systemd/system directory exists.

The service unit file is defined which is divided into three sections.

Unit section includes a description about the service and After=network.target ensures the service start only after the network is available.

Service section includes Type=oneshot which indicates the service runs once and exits.

![Alt Text](/materials/Task3/Step13.png)

---

## 3. Create the Timer Unit File

The timer unit file is defined which is divided into three sections.

Unit section includes a description about the timer and specifies its purpose.

Timer section includes details such as OnBootSec=2min to trigger the service 2 minutes after system boot, OnUnitActiveSec=5min to run the service every 5 minutes after the timer becomes active, and Unit=log-uptime.service to link the timer to the corresponding service.

![Alt Text](/materials/Task3/Step14.png)

---

## 4. Setup the permissions and enable the services

Creates the log file and sets the file owner to root and group to root for system level control. The permissions is set to read-write for owner and read-only for others

![Alt Text](/materials/Task3/Step15.png)

The systemd is reloaded to configure the new unit files and the timer is enabled and it starts the timer.

![Alt Text](/materials/Task3/Step16.png)

---

## 5. Veify the logs

The service's status is checked.

![Alt Text](/materials/Task3/Step17.png)

The real-time logs is also monitored.

![Alt Text](/materials/Task3/Step18.png)

![Alt Text](/materials/Task3/Step20.png)

---

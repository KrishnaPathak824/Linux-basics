# TASK 1

Mounting /var on a separate partition is done as it contains variable data example logs which can grow fill up the root so making its own partition makes it stable.

## 1. Setup a standard partition for VM

Standard partition in Fedora setup was done with automatic mount points by allowing root SSH login and fedora installation was done

![Alt Text](/materials/Task1/Step1.png)
![Alt Text](/materials/Task1/Step2.png)
![Alt Text](/materials/Task1/Step3.png)
![Alt Text](/materials/Task1/Step4.png)

---

## 2. Created a additional virtual hard disk and created a new partition

#### 1. Added a virtual hard disk

Virtual disk of 2GB memory and 20GB storage was added

![Alt Text](/materials/Task1/Step5.png)

#### 2. Identified and created the new partition

Identified the partition using lbslk

![Alt Text](/materials/Task1/Step6.png)

Created partition using fdisk using commands p and q for creating a new partition and saving it.

![Alt Text](/materials/Task1/Step7.png)
![Alt Text](/materials/Task1/Step8.png)

---

## 3. The new partition was formatted with XFS and the partition was mounted temporarily

The partition was formatted to XFS and uuid was assigned to the partition

![Alt Text](/materials/Task1/Step9.png)

The temporary mount paint was created and the new partition is mounted

![Alt Text](/materials/Task1/Step10.png)

---

## 4. Copying the existing /var data to the new partition and renaming the original /var and mounting the new one

The rsync command was used to copy data. This command helps to preserve permissions too.

![Alt Text](/materials/Task1/Step11.png)
![Alt Text](/materials/Task1/Step12.png)

The partition is unmounted from the temporary mount point

![Alt Text](/materials/Task1/Step13.png)

The original /var was renamed which acts as a backup and the new /var directory is created and the new partition is mounted on the new /var.

![Alt Text](/materials/Task1/Step14.png)

---

## 5. The mount is made permanent automatically on boot.

Used ssh to copy the uuid of the partition

![Alt Text](/materials/Task1/Step15.png)

The /etc/fstab file is edited and the partition is mounted at every reboot

![Alt Text](/materials/Task1/Step16.png)

After the system is rebooted the var partition with existing /var files is retained

![Alt Text](/materials/Task1/Step17.png)
![Alt Text](/materials/Task1/Step18.png)

---

# TASK 2

The task demonstrates user privilege restrictions in Linux

---

## 1. Create a new user with Home Directory and rbash as shell

![Alt Text](/materials/Task2/Step1.png)

---

## 2. Create a limited environment for the new user

In the user's home directory private bin/ directory is created to hold allowed commands within the bash shell

The ownership of the allowed commands is given to the new user

![Alt Text](/materials/Task2/Step2.png)

Some of the allowed commands can be copied to this shell

![Alt Text](/materials/Task2/Step3.png)

---

## 3. Restricting the User's Command Environment

The ~/.bash_profile file is edited to add path and allow only command from the user's personal bin directory

![Alt Text](/materials/Task2/Step4.png)

---

## 4. The ownership and permission is modified so that the user cant bypass and modify the files.

![Alt Text](/materials/Task2/Step5.png)

---

## 5. The user enviroment is tested.

The pwd is not restricted to the user right now since it is a shell built-in command.

![Alt Text](/materials/Task2/Step6.png)

Then alias was added in the ~/.bash_profile to the pwd command so that it prints command is disabled.

![Alt Text](/materials/Task2/Step7.png)

After the alias was added the pwd command was disabled to the user.

![Alt Text](/materials/Task2/Step8.png)

---

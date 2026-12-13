# Description
This is a malicious script that, after execution, locks the system desktop and remains locked until the target enters the password. Of course, I should mention that in some cases it is defined to go to the Windows Task Scheduler and run again with each system reboot, but I do not guarantee that this will work on all systems. 🤝 I tested it myself on Windows 10 and it worked. Of course, the part that runs again with a reboot and restart of the system did not work. I said that I do not guarantee and in the end it locks all the keys on the system keyboard except the numbers and the Enter key and they cannot be used. This is a personal project and is for legal purposes, please do not abuse it.

# Script execution training?
First, download the Locky.py file from my GitHub page. In the second step, you need to run your cmd with Run as administrator mode. Make sure it is in this mode, otherwise it will not work. In the next step, you need to go to the path where the Locky.py file is located. After that, you need to have Python installed on your operating system, and then enter the following commands in the same file path.

```
pip install pyinstaller PySide6
```
```
pyinstaller --noconfirm --onefile --windowed --uac-admin --name="SystemLock" Locky.py
```
In the SystemLock section, you need to enter the name of your program and then press Enter to start the tool. This will take a few minutes, so grab a coffee and be patient until the job is done.

After completing a file with the same name you have chosen with the .exe extension, it gives you the tool to send it to the victim, and the victim must run it in Run as administrator mode. If the victim does not run it in this mode and double-clicks on the file, there is no need to worry, the program itself will take Administrator access to run it (:

# A screenshot of how the program works
![Lock Screen Preview](Locky.png)
Good By 👋♥️

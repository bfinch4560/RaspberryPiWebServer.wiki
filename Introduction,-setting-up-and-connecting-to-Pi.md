Hello!

I aim to host a website off an old Raspberry Pi I picked up a number of years ago. It is the Pi 3 and I will be building a website dedicated questioning if the Grand Canyon actually exists (no I won't go into detail why).

I am sure you are aware of the Raspberry Pi and how cool they are, but if not check out more about them here! [Raspberry Pi Website](https://www.raspberrypi.org/)

Requirements for this project: (WIP)

* Raspberry Pi of your choice
* SD card with adequate storage 
* Adequate power source for your Pi (Official power supply [here)](https://www.raspberrypi.org/products/raspberry-pi-universal-power-supply/)
* A way to write to that SD card, such as: laptop, USB adapter, etc. 
* A domain, while not technically necessary, will still be used in this tutorial.  

 I found the [domain](https://www.thegrandcanyondoesnotexist.com) I wanted was available for 12 bucks a year from Google and picked it up. 

Let's first get the Pi set up. The OS you use is really up to you but I will be using the recent Ubuntu Server 21.04 release. I chose this because I have used Ubuntu Server in the past and the folks at Raspberry Pi officially list Ubuntu Server under their "Third-Party Software" to be used on Pi. While you can also use the desktop release, I will be sticking with the server version to save on resources and because I will almost be exclusively remotely connecting to it via SSH.

Head [here](https://ubuntu.com/download/raspberry-pi) and download the recent 64-bit Ubuntu Server. Also download the Raspberry Pi Imager application from the Rasp guys [here](https://www.raspberrypi.org/software/). The imager software helps up set up a bootable disk to use with our Pi. 

Install the Imager software, hit Choose OS -> Use custom and navigate to our downloaded img file (which is archived so its extension is xz!)
![](https://i.imgur.com/Qoes0cC.jpg)

Once pushed back to the home screen hit choose storage 
![](https://i.imgur.com/qOCKUoH.png)

Find the storage device you will be using to boot your Pi from. I have a 16 GB micro sd card which I have plugged into a USB adapter because my computer has no micro-SD card slots(note: I was running into errors while writing the OS to the drive using my USB adapter solution, I ended up using my laptop and doing the same process)! Some laptops have SD card slots, so those are always an option! Anyways, select the device you want to write your files to (in my case the G:\ drive.)
![](https://i.imgur.com/1fIdNRL.png)

And hit WRITE! Do note all the data will be erased on the device so don't have taxes or that final manuscript for your auto biography on there. Wait for it to write...keep waiting...and...done!

If you are planning on using WiFi to access the internet with your Pi check out [this ](https://ubuntu.com/tutorials/how-to-install-ubuntu-on-your-raspberry-pi#3-wifi-or-ethernet)page from a tutorial from Ubuntu. I am using an ethernet cable which makes things easier!

Plug in your Pi to a power source (there are certain requirements for power so make sure you know them! I am using a generic micro usb cable and an Apple branded wall adapter!)

I attempted to find the IP address of the Pi by running the arp command on my windows command line and looking for a portion of its MAC address but couldn't find it! You may have better luck so I will add it here for you:
"arp -a | findstr b8-27-eb"

 but I just checked my router web portal and found it that way. 

![](https://i.imgur.com/YSE3zTV.png)

With my IP now known I will connect to it via SSH. I am using PuTTY ssh client because its great! I could assign a static internal IP to this device but am not going to during this tutorial. Feel free to do so if you are inclined. Stick with the defualt port of 22 and connect.

![](https://i.imgur.com/5YoSUjz.png)

On first login you will be prompted for a username and password. Use "ubuntu" for each. You will login and be immediately prompted to update your password, so choose something strong! Reconnect using your new credentials and now would be a good time to update and upgrade your various OS services and applications.
* "sudo apt update" -> "sudo apt upgrade" will accomplish this  

![](https://i.imgur.com/9eQaMSc.png)

That concludes the this portion of the tutorial! Check back in 5 years when I get to the next one ;-)
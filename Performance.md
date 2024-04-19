Medidator tries to make the most of your hardware, especially the CPU while generating its report.

This page attempts to explain performance as Meditator understands it, so that you may set expectations, or run it under the most ideal conditions for you if you are having issues.

### Test System:
![Performance](https://github.com/athomsfere/medidator/assets/4965123/660574be-bf4e-4e6a-97f7-c61db5732423)

The test system is likely better than many servers / PCs that will run this suite for a time. Above is the system debugging the application, with many browsers and other applications running.

Specs: 
AMD 7900x (12 Core, 24 logic)
64GB RAM
Several hard drives, SSDs and NVMe
Wifi 7 for the router and querying system.

Server is an Intel 10400F, 16GB RAM, using a wired connection to the router.
Storage are enterprise drives:
2x 8 TB @5400 RPM RAID 1
2x 12 TB @5400 RPM RAID 1

### Multithreaded
Medidator is programmed to take as much advantage from your CPU as possible. It will divide discovered folders amongst threads and give each logical processors a batch to process.

Assuming a quad core processor with hyper threading or AMD's Simultaneous Multi-Threading, and 100 folders to process:

Medidator will use 8 threads, and give each batch 12 or 13 folders. 

For the test system, the overall load added to the CPU is about 10%. 

### Bottle necks

Most likely, any performance issues will come from one of two bottle necks:

If querying local media (Stuff on a hard drive in your machine) it will be the read speed of your hard drive(s).

If query remote data, the most likely bottle neck will be network speed or the hard drive(s), whichever is slowest. 

### Results
As shown above the hard drives in my configuration is the bottle neck. On average though, I can query 2-300 movies in 11-15 seconds. Or ~700 items in a little over 30 seconds. I would expect larger collections to scale linearly.

If anything really weird happens, please report it.
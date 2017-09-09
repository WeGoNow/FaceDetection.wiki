## **WeGo**
Tested on Windows w Anaconda and on Raspberry Pi with Debian Stretch. 
Before you start, please make sure that prerequisites are met, otherwise it won't work.

1. Launch Terminal/Console
2. [Launch Anaconda Environment 
2. Navigate to Face Detection folder
3. execute: `python faceDetection.py`

![Result](https://github.com/WeGoNow/FaceDetection/blob/master/docHelp/faceDetectionResult.PNG)


***


## **Prerequisites**
* Python 2.7+
* OpenCV 2.4+
* libavcodec, libavformat, libswscale, libv4l, libxvidcore and libx264 (use the -dev versions if necessary) [Depending on how you plan to install/download openCV to the red stack device, you might have to download the libraries ahead of time, otherwise 'make' will fail. Also, in case you are running this on Stretch, don't try to give the compiler more cores, seems to have an issue with that]
* Being able to successfully run in a python console `import cv2`

### Addtl. HW Prerequisites if running on Raspberry Pi Debian
* Pi Camera
* USB Camera [V4L or V4L2 compatible]

### Windows 7 64bit && Win 10 64bit:
* Anaconda (https://www.anaconda.com/download/) [platform : win-64, conda version : 4.3.25]
Packages in environment at C:\ProgramData\Anaconda3\envs\sandbox::****
certifi                   2016.2.28                py27_0
cycler                    0.10.0                   py27_0
functools32               3.2.3.2                  py27_0
icu                       57.1                      vc9_0  [vc9]
jpeg                      9b                        vc9_0  [vc9]
libpng                    1.6.30                    vc9_1  [vc9]
matplotlib                2.0.2               np113py27_0
mkl                       2017.0.3                      0
numpy                     1.13.1                   py27_0
**opencv                    2.4.11**                   py27_1    menpo
openssl                   1.0.2l                    vc9_0  [vc9]
pip                       9.0.1                    py27_1
pyparsing                 2.2.0                    py27_0
pyqt                      5.6.0                    py27_2
**python                    2.7.13**                        1
python-dateutil           2.6.1                    py27_0
pytz                      2017.2                   py27_0
qt                        5.6.2                     vc9_6  [vc9]
setuptools                36.4.0                   py27_0
sip                       4.18                     py27_0
six                       1.10.0                   py27_0
subprocess32              3.2.7                    py27_0
tk                        8.5.18                    vc9_0  [vc9]
vs2008_runtime            9.00.30729.5054               0
wheel                     0.29.0                   py27_0
wincertstore              0.2                      py27_0
zlib                      1.2.11                    vc9_0  [vc9]*
* If one or more prerequs fail, try out Anaconda.  See ./anaconda/HowTo.txt for more info. 

### Debian Stretch (Raspberry Pi 3)
* OpenCV 3.3.0-dev
* Python 2.7.13
* libavcodec, libavformat, libswscale, libv4l, libxvidcore and libx264
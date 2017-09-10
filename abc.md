import platform
import subprocess
import os

def IsLinux():
    """
    Returns True if the uname()[0] is 'linux'
    """
    try:
        return platform.uname()[0].lower() == 'linux'
    except:
        return False

#TODO: Find better solution
def IsRaspberryPi():
    """
    Returns True if the uname()[4] starts with 'arm'. Pretty risky, but it will do for now.
    """
    try:
        return platform.uname()[4].lower().startswith('arm')
    except:
        return False

def GetFreeRAMinMB():
    """
    Return the total free RAM in MB. If an exception occurs, the return value is -1
    """
    try:
        availableRam = subprocess.check_output([“free”,”-m”])
        lines = availableRam.split("\n")
        return int(lines[2].split()[3])
    except:
        return -1

def GetUptimeInSeconds():
    """
    Return the total uptime in seconds. If an exception occurs, the return value is -1
    """
    try:
        uptime = subprocess.check_output(["uptime"])
        load_split = s.split("load average: ")
        up = load_split[0]
        return up[:up.rfind(",",0,len(up)-4)].split("up ")[1]
    except:
        return -1

def GetTemperatureInDegreeCelcius():
    """
    Return the temperature of the raspberry pi. If an exception occurs, the return value is -1
    """
    try:
        temperature = subprocess.check_output([“/opt/vc/bin/vcgencmd”, ”measure_temp”])
        return float(temperature.split(‘=’)[1][:-3])
    except:
        return -1.

def GetCPUSpeed():
    """
    Return the current CPU speec. If an exception occurs, the return value is -1
    """
    try:
        cpuSpeed = os.popen(‘/opt/vc/bin/vcgencmd get_config arm_freq’)
        return cpuSpeed.read()
    except:
        return -1.

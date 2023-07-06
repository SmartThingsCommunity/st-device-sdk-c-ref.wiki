## Symptom
`setup.py` script got failure 

```bash
user@linux:~/st-device-sdk-c-ref$ python3 setup.py esp32c3
Update submodule /home/user/st-device-sdk-c-ref/iot-core
Submodule 'iot-core' (https://github.com/SmartThingsCommunity/st-device-sdk-c.git) registered for path 'iot-core'
Cloning into '/home/user/st-device-sdk-c-ref/iot-core'...
Submodule path 'iot-core': checked out '65dd09d46ac95d4194164ae27ab8b4276fe347ae'
HEAD is now at 65dd09d Merge pull request #131 from SmartThingsCommunity/_update_v_1_8_10
Update submodule /home/user/st-device-sdk-c-ref/bsp/esp32c3
Submodule 'bsp/esp32c3' (https://github.com/espressif/esp-idf.git) registered for path 'bsp/esp32c3'
Cloning into '/home/user/st-device-sdk-c-ref/bsp/esp32c3'...
Submodule path 'bsp/esp32c3': checked out '2e74914051d14ec2290fc751a8486fb51d73a31e'
HEAD is now at 2e74914051 versions: Update version to 4.3.1
sh: 1: python: not found

Usage: python setup.py [BSP_NAME]
--------------------------------------------------
  ex) python setup.py esp32c3
  ex) python setup.py esp32s2
  ex) python setup.py esp32
  ex) python setup.py emw3166
  ex) python setup.py rtl8720c
  ex) python setup.py esp32_v3.3
  ex) python setup.py rtl8721c
  ex) python setup.py emw3080
  ex) python setup.py esp8266
  ex) python setup.py rtl8195
```

## Solution
Internal script is using `python` instead of `python3`. So if your build system doesn't have alias for `python3` or `python3.x` as `python`, You could meet error like below during running `setup.py` script.  
You can try one of below

### 1. install "python-is-python3"
```
sudo apt-get install python-is-python3
```
### 2. set alias
 Assuming your system has `/usr/bin/python3.10`
 ```
sudo vi ~/.bash_aliases 
alias python=/usr/bin/python3.10
alias python3=/usr/bin/python3.10
```
After then apply alisa
```
source ~/.bash_aliases
```
### 3. use "update-alternatives"
Assuming your system has `/usr/bin/python3.10`
```
sudo update-alternatives --install /usr/bin/python python /usr/bin/python3.10 20
```
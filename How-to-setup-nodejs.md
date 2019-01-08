### Set up NodeJS
1. Go to NodeJS Download page
2. Select **ARMv7** (RPi-3) or **ARMv6** (RPi-Zero)
3. Extract the downloaded file
4. At terminal change directory to go inside the extracted folder `cd <NodeJS_Folder_Path>` where *<NodeJS_Folder_Path>* is the path of the extracted folder
5. Enter `sudo cp -R * /usr/local/`
6. Enter `node -v` and `npm -v` to check the version of the NodeJS and NPM
7. Create new directory `NodeApp`
8. Download NPM Modules:<br/>
   i. `serialport`<br/>
   ii. `modbus-serial`<br/>
   iii. `firebase`<br/>
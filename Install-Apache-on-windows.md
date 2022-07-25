**Pre-requisite for Apache**.

1. Download and install VS16 binaries using below url 
   https://aka.ms/vs/17/release/VC_redist.x64.exe
2. Download Apache from below url.
   https://www.apachelounge.com/download/#google_vignette

**Install**

1. Extract zip file.
2. Create Apache24 folder under c directory
   c:/Apache24/
3. Copy extracted folder into Apache24.
4. The default folder for your your webpages is DocumentRoot "c:/Apache24/htdocs"

**Run**

1. Open a command prompt window and cd to the c:\Apache24\bin folder.
2. To Start Apache in the command prompt type:
   >httpd.exe

3. Press Enter. If there are any errors it will tell you. 
   Warnings will not stop Apache from working, they do need to be addressed none the less. 
   If there are no errors the cursor will sit and blink on the next line. 
  
4. You can test your installation by opening up your Browser and typing in the address:
   http://localhost
  
5. You can shut down Apache by pressing Ctrl+C (It may take a few seconds)
  
6. To install as a service. Open command prompt as Administrator and type:
   >httpd.exe -k install

7. You can start/stop the service with the command:
   >services.msc
  
8. To see all Command line options:
   >httpd -h

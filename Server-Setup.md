#How to setup the server
Linux Instructions Here: http://forum.kerbalspaceprogram.com/threads/92665-DMP-Linux-Server-Tools


#Configure the server
var loc = ServerFileLocation //set in the instructions you use

sudo nano -w default/Config/Settings.txt
sudo mv loc/default/DMPModControl.txt loc/default/DMPModControl_original.txt
git clone git@github.com:Falieson/falsworld_kerbin_client.git loc/
cp falsworld_kerbin_client/DMPModControl.txt loc/default/DMPModControl.txt
sudo dmpserver restart

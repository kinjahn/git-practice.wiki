#1/bin/bash

#Author:Leo
#Date: June 2022
#Description: QA java app deployment
if 
  [$UID -ne 0]
then
echo"You need root access to run this!"
exit 2
fi
#Make sure Java is installed
   echo" Installing Java,please be patient as this could take a while..."
   sleep2

yum install java-1.8* -y 
yum install wget unzip -y

#Download developer code
wget --user admin --password school1 http://96.126.114.68:8081/repository/ewr/bio/bio-2/v2/bio-2-v2-bio.jar

#Run the app

java -jar bio-2-v2-bio.jar
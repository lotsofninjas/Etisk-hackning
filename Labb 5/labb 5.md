## 5 Cloud, network attacks and reverse engineering

### 5.1.3 Cloud Scanning
**a)**  
`wget https://docs.oracle.com/iaas/tools/public_ip_ranges.json`  
Hämtade ned json fil med alla publicka ip-ranges

`jq -r '.regions[] | select(.region == "eu-frankfurt-1") | .cidrs[].cidr' public_ip_ranges.json > oci_frankfurt.txt`  
Skapade en .txt med alla ip-ranges för frankfurt.

![alt text](Bilder/1.png)  
Använde pytonskriptet för att räkna ut hur många adresser det rör sig om totalt.
Skriptet räknar ut antal IP-adresser för varje cidr-block och slår ihop dem.

**b)**
![alt text](Bilder/2.png)  

rate=1000 för att vara snäll mot nätverket.

### 5.1.4 Cloud Bucket Discovery

**a)**  
![alt text](Bilder/3.png) 

![alt text](Bilder/4.png) 

**b)**
Jag får 404, så jag kollade jag upp [OCI API Errors](http://docs.oracle.com/en-us/iaas/Content/API/References/apierrors.htm) och 404 är både om den inte finns eller om man inte är authentisierad.
![alt text](Bilder/5.png) 

![alt text](Bilder/6.png)

![alt text](Bilder/7.png)

Det finns en 403 NotAutoriozed med, men den är för "You do not have authorization to update one or more of the fields included in this request." så passar inte in här.  

### 5.2.1 Microsoft 365 Password Attacks

**a)**   
![alt text](Bilder/8.png)

![alt text](Bilder/9.png)

![alt text](Bilder/10.png)

![alt text](Bilder/11.png)

**2)**  
Använda MFAsweep för att se om det finns något i conditional access policies som man kan bypassa, om det finns emulerar man den enheter och gör ett försök.

### 5.2.2 Cloud SSRF/IMDS Attack

**a)**  
IMDS, en universell intern adress som molnservern använder för att hämta information om sig själv. Går inte att nå från utsidan, bara insidan där brandväggen litar på trafiken. Vilket gör den till ett bra byte för SSRF.  

**b)**  
![alt text](Bilder/12.png)

v1 svarar utan header på `curl http://169.254.169.254/opc/v1/instance/`  så jag kör v1 i nästa uppgift.

**c)**  
Får ut alla data direkt här
![alt text](Bilder/13.png)

**d)**  
Disable v1 är ju ett första steg.  
Sen kan vi blockera vad som går att hämta. En whitelist löser problemet exempelvis.  
Använda iptables. 

### 5.4.1 Task questions and help

**a)**  
![alt text](Bilder/14.png)

**b)**
Code: 19, så LANguard användes.

**c)**
![alt text](Bilder/15.png)

**d)**  
![alt text](Bilder/16.png)
Det var denna som fanns

**e)**  
![alt text](Bilder/17.png)

![alt text](Bilder/18.png)

**f)**  
Hittar IRC med PRIVMSG om nedladdningar, så kollar näramre på det och hittar att filen i privmsg#3 laddas ned och öppnas.
![alt text](Bilder/19.png)

Hittar även att en fil laddas ned genom tftp. Någon av dem, eller båda, är rimligtvis boven.
![alt text](Bilder/20.png)

**g)**  
Jag skulle väl säga att 192.168.1.103 med 00:d0:59:aa:af:80 är angriparen, eftersom den initierar hela mac-duplicerandet vad jag kan tyda och för att 192.168.1.1 rimligtvis är en gateway. Angriparen vill att trafik som skickas till gateway istället ska skickas till denne, så att denna faktiskt blir en man in the middle.  
Så här skulle väl offret vara 192.168.1.102 eftersom det är andra IP't som inte är till en gateway.

### 5.5.1 Forward SSH tunnel
![alt text](Bilder/21.png)

![alt text](Bilder/22.png)

### 5.5.2 Socks proxy SSH tunnel
![alt text](Bilder/23.png)

![alt text](Bilder/24.png)

![alt text](Bilder/25.png)

### 5.5.3 Double pivot SSH tunnel
![alt text](Bilder/26.png)

![alt text](Bilder/27.png)

### 5.6 Reverse engineer managed code

Det är Base64. Jag knappade in asdf och fick ut "YXNkZg==", och två avslutaden "==" är ju en aning bekant..  
Tog mig vidare till [Hash identifier](https://hashes.com/en/tools/hash_identifier) och klistrade in den där. Mycket riktigt, Base64.  
Och så för att bekräfta det 100% så drog jag en [CyberChef](https://toolbox.itsec.tamu.edu/#recipe=From_Base64('A-Za-z0-9%2B/%3D',true,false)&input=WVhOa1pnPT0) och fick där tillbaka min "asdf"-sträng.

### 5.7 Analysis of an unknown binary file

Vill börja med att påpeka att om man goolgar "by simpp backdoores system info" får man en träff här: [hela labben gjord av h22ahmmo 2025](https://hackmd.io/@0GRc69uDTmKW9ONgp3Rf_w/r1Anpnnxxg)

**a)**
Det är en backdoor:  
* Väntar på en speciell ping med ID 1337, Type 8 och Code 0, för att aktiveras
* Ansluter till angriparen på port 8000 med reverse shell `/bin/bash`
* Samlar systeminformation
* Döljer sig i processlistan
* Ignorerar försök att döda processen
* Slänger alla felmeddelanden så de inte syns i terminalen
* Kräver lösenord
* Styr bash history till /dev/null/ för att man inte ska kunna se vad angriparen har gjort i .bash_history

**b/c)** 
![alt text](Bilder/28.png)
![alt text](Bilder/29.png)
![alt text](Bilder/30.png)

**d)** 
[evilshell.c info](https://packetstorm.news/files/id/69560)

### 5.8 Lab feedback
**a)** 
Jag tycker det var en väldigt bra labb. Bygger vidare bra på annat man gjort, överlag varit bra steg upp labb för labb. 
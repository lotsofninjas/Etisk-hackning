## Labb 2 Etisk hackning - Pelle

### 2.1 Information gathering using DNS reconnaissance
a)  
-o	 Save output to %host.txt or to file specified by -o file  
-i	 Perform a whois lookup on the IP address of a host  
-w	 Perform a whois lookup on the domain name of a host  
-n	 Retrieve Netcraft.com information on a host  
-s	 Perform a search for possible subdomains  
-e	 Perform a search for possible email addresses  
-p	 Perform a TCP port scan on a host  
-f	 Perform a TCP port scan on a host showing output reporting filtered ports  
-b	 Read in the banner received from the scanned port  
-t 0-9 Set the TTL in seconds when scanning a TCP port ( Default 2 )  

b)
![image](Bilder/1.png)

![image](Bilder/2.png)

![image](Bilder/3.png)

![image](Bilder/4.png)

c)  
`dig du.se ns`

`dig ns1.du.se a`
`dig ns2.du.se a`

`dig @ip-address du.se AXFR`

d)
![image](Bilder/5.png)

![image](Bilder/6.png)

e)  
`netenum 192.168.50.0/24 > ip.txt`
Skapar en txt med hela CIDR /24 rangen

Sen gör den följande, eller liknande, för varje ip:
![image](Bilder/7.png)

f)   
Man går efter subdomains.

![image](Bilder/8.png)

![image](Bilder/9.png)

hosts.txt skapades med hostnames från \bf-dns\

g)  
Först och främst, de två scripten är ju väldigt enkla. Det är väl hostlistan som hade varit lite jobb.  
Men går det att göra enklare är det ju dumt att inte göra det.  
dnsenum var ju väldigt smidigt och gav MYCKET information.  
"Performing reverse lookup on 1280 ip addresses: " tog ju sin lilla tid med, så får man automatiska kafferaster är ju inte det en nackdel heller.  
fierce gillade jag med.

### 2.2 Target scanning with Nmap etc.
a)
![image](Bilder/10.png)

b)
![image](Bilder/11.png)

c)
![image](Bilder/12.png)

d)
![image](Bilder/13.png)
Få öppna portar och en brandvägg gör det klurigt för nmap som gissar lite.

e)
Testade med p0f. Gav mig inget mer, så gissningen är väl det bästa vi har. 
Ett BSD system, med portar för ip-telefoni öppna.

### 2.3 IP Filtering

a)
![image](Bilder/14.png)
Körde `sudo nmap -sS -Pn -p 1-1000 --stats-every 5s 130.243.36.2` för att se om det fanns något öppet. 
--stats-every 5s för att få se att det faktiskt händer saker, när det tar en evighet..
![image](Bilder/15.png)
Så ACK tillåts genom brandväggen medan SYN blockeras. Dvs inga nya anslutningar etableras från utsidan.

Gjorde ett försök med firewalk, men ICMP-filtrering hela vägen så det gav mig inget alls.

### 2.4 Crack hashes with rainbow tables
![image](Bilder/16.png)
Börjar med att läsa in pwddumpen.

![image](Bilder/17.png)
Sen lägger jag till tables och väljer vilket jag vbill börja med

![image](Bilder/18.png)
Många träffar direkt

![image](Bilder/19.png)
XP free fast gav inga fler träffar. Går över till Vista free och har alla 7.

Om jag förstått rätt så var LM standard i xp medan vista körde med NT, vilket förklarar varför xp table löste LM och vista NT.

### 2.5 Crack hashes with parallel computing
a)
![image](Bilder/20.png)
Mitt vm bråkade. Och eftersom det ska användas gpu till detta så kör jag direkt i windows.

![image](Bilder/21.png)


Testade de olika förslagen från hashid och det visade sig vara 2600, double md5.

b)
![image](Bilder/22.png)

![image](Bilder/23.png)

Hoppar över redovising på resten som var frivilligt.

Men det var en bra labb. Bra saker att ha med sig.



# Labb 1 Etisk hackning - Pelle VT 2026
Har kört på:  
Windows 11 host  
Kali i VMware  
Mitt hemmanätverk


## 1.1 Kali Linux basic usage
a)
USB mountas till /run/media/kali    
![image](Bilder/1.png)

b)
NAT var förvalt i vmware så jag låter det vara så länge. Kan köra bridge om jag vill låta den blir en egen klient i nätverket.
VM -> Settings -> Network Adapter
![image](Bilder/2.png)

c)
![image](Bilder/3.png)

d)
Inga lyssnande portar alls. En DHCP-klient på UDP och samba-anslutning på TCP
`ss` är ett modernare kommando än `netstat`
![image](Bilder/4.png)

## 1.2 Linux kernel params and simple make install of source
a) ![image](Bilder/5.png)

b)![image](Bilder/6.png)
![image](Bilder/7.png)


c)
`journalctl -b`
Lite väl lång oputput att slänga in prtsc på..

d)
`sudo ./mtr <host-ip>`

e)
Fick fel ja..
![image](Bilder/9.png)

## 1.3 Linux kernel modules
### 1.3.1 FUSE
a) 
`lsmod` listar  
`modprobe <modulnamn>` laddar  
`modprobe -r <>modulnamn>` avlastar  

b)
Inte separat modul  
![image](Bilder/10.png)

### 1.3.2 SSHFS

a)
![image](Bilder/11.png)

Mount `sshfs user@maggie.du.se:/home/user ~/sshfs`  
Unmount `fusermount -u ~/sshfs`  

b)
En klar fördel är ju att man använder ssh och så var det enkelt att sätta upp. Presterar bra på allt utom latency som väl heller inte var dålig men får bli nackdelen.

### 1.3.3 Linux kernel
a)
Ext4, JFS, XFS, GFS2, OCFS2, Btrfs, F2FS

b) 
För familj antar jag vi menar AMD och Intel.
Hittar X86 men inget om X86_64 men jag får väl anta att 64-bit är så pass standard att det är underförstått, medan 32-bit kan behöva förtydligas för att man ska vara säker.

c) 
`make menuconfig` öppnade GUI configen.
`make` kompilerar kernel enligt valen som görs i configen.
`make modules_install` installerar de valda modulerna.
`make install` installerar kernelen.

## 1.4 Remote access to Kali with SSH and VNC/RDP
### 1.4.1 SSH 
a+b)
enable istället för start om jag vill ha automatiskt start vid boot
![image](Bilder/12.png)
![image](Bilder/13.png)

### 1.4.2 Screen or Tmux
Create: `tmux new`, eller snarare `tmux new -s <namn>`
Detach: ctrl+b+d
Re-attach: `tmux attach -t <namn>`

### 1.4.3 VNC/RDP (voluntary task since some students got problems with this task)

![image](Bilder/14.png)
![image](Bilder/15.png)


## 1.5 Remote connection with NetCat shells and upload with TFTP
a)
![image](Bilder/16.png)

b)
![image](Bilder/17.png)

### 1.5.2 TFTP (voluntary task since some students got problems with this task)
a)
![image](Bilder/18.png)

![image](Bilder/19.png)

b)
UDP på port 69

c)
Här frågade jag GPT om hjälp. 
Fördelar:
Enkelt protokoll
Lättvikt
Snabbt på lokala nätverk
Ingen autentisiering

Nackdelar:
Då återkommer ju ingen autentisiering - Det beror på situationen om det är bra eller dåligt.
Osäkert utan kryptering.
UDP kan vara en nackdel, hänger på nätverket.

## 1.6 Lab feedback

a) Absolut. Jag har ju varit in och ut i linux under mer än 10 år men det ju så att när man inte gjort saker på några månader ett halvår är man lite vilse. Finns hur många kommandon som helst och det är inget man håller i huvudet, knappt när man är aktiv men absolut inte när det gått några månader..
Men ganska svårt att svara på för mig. Har man ingen erfarenhet så kan det säkert kännas matigt, som att man bara gör saker utan att förstå något alls. Men så känns det ju alltid att komma igång med linux. 
Sen är ju Linux bra på att få det att kännas att man inte förstår något alls och har tagit sig vatten över huvudet..

b) Jag tycker den var väldigt bra.
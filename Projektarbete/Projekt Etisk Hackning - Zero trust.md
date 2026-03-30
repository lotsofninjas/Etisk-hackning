## Projektarbete, Etisk Hackning: Zero Trust - varför det är nödvändigt i ett nätverk
#### Pelle Bäckström VT2026

Zero Trust är en säkerhetsmodell där man utgår från att ingen är betrodd, varken utanför eller inom nätverket.All åtkomst måste autentiseras, verifieras kontinuerligt och explicit tillåtas baserat på identitet, enhet och kontext.

Syftet är att minska risk, främst genom att begränsa konsekvenserna av intrång.
Det gör man genom tre saker:

* För det första minskar man attackytan.  
Endast nödvändig trafik tillåts, vilket minskar antalet exponerade tjänster. 

* För det andra begränsar man lateral movement.  
Trafik mellan enheter är strikt segmenterad och styrd av policy, vilket förhindrar fri rörelse i nätverket och minskar blast radius. 

* För det tredje minskar man konsekvensen av kompromettering.  
Med least privilege får användare och system endast den åtkomst som krävs, vilket begränsar möjligheten till privilege abuse. 

Zero Trust handlar inte primärt om att stoppa intrång, utan om att kontrollera varje access och begränsa hur långt en angripare kan ta sig och hur mycket skada som kan uppstå.  

Trots att det kraftigt minskar risk är Zero Trust fortfarande inte fullt implementerat i de flesta nätverk, delvis eftersom det är komplext att införa.

### Mål och syfte

Syftet med denna laboration är att visa hur en sårbar enhet kan användas som ingångspunkt för att kompromettera andra system i ett nätverk, även om dessa system i sig är säkra och uppdaterade.
Målet är att demonstrera hur brist på segmentering och implicit tillit möjliggör lateral rörelse, samt varför Zero Trust är nödvändigt.

### Scenario
För att utföra denna laboration har jag tre virtuella enheter som körs i VMWare:
* Kali Linux
* Opatchad Windows Server 2008
* Patchad Windows 10

Verktyg som används på Kali Linux: 
* Nmap
* Metasploit
* Netcat
* Proxychains

### Metod
Attacken följer en klassisk attackkedja:

#### Rekognisering  
I detta steg identifieras möjliga mål och exponerade tjänster.
Öppna portar och tjänster ger en tydlig bild av attackytan och vilka angreppsvägar som finns.  

#### Sårbarhetsscanning  
Här bekräftas att en enhet är sårbar medan en annan inte är direkt exploaterbar.
Det visar att en angripare alltid riktar in sig på den svagaste länken, inte den mest skyddade enheten.  

#### Initial access  
Initial access erhålls genom en känd sårbarhet, vilket understryker vikten av patchning.
Detta är dock endast första steget i en attack, inte slutmålet.  

#### Post-exploitation  
Efter intrång analyseras systemet för att hitta ytterligare information, såsom credentials eller systemstruktur.
Detta möjliggör fortsatt rörelse i nätverket.  

#### Lateral movement  
Detta steg visar den centrala bristen: implicit tillit inom nätverket.
Trots att Windows 10 är skyddad tillåter den trafik från servern, vilket möjliggör åtkomst med giltiga credentials.
Detta är exakt det Zero Trust syftar till att förhindra genom segmentering och strikt åtkomstkontroll.  

#### Collection och exfiltration  
I detta steg extraheras data från målsystemet.
Attacken har därmed uppnått sitt syfte, vilket visar hur en enskild sårbar enhet kan leda till full kompromettering av nätverket.  

Varje steg genomförs med verkliga verktyg och tekniker. 
Visa steg är dock förenklade, exempelvis när system genomsöks, då det inte är relevant för laborationen på vilket sätt sökningen genomförs.


### Steg 1. Rekognisering
Attacken inleds med en nätverksscanning av det aktuella nätverket. För det används verktyget Nmap, som kan användas för att hitta vilka IP-adresser enheter finns på, vilka portar enheterna har öppna och även försöka hitta fingerprints av OS.  
Två adresser identifieras för vidare analys, 192.168.160.131 och 192.168.160.137. 

![alt text](Bilder/1.png)

Nästa steg är att undersöka vilken typ av system som identifierats, `nmap -O <Mål-IP>/cidr` används för det.

Windows 10 identifieras med hög säkerhet av Nmap, medan den andra enheten endast ger en osäker OS-identifiering, exempelvis Windows 7 eller Windows Phone. Resultatet är osäkert och kräver vidare verifiering.  

Målet är att använda exploiten EternalBlue. Det är en SMB-baserad sårbarhet som utnyttjar port 445, vilket innebär att porten måste vara öppen för att exploatering ska vara möjlig. Analysen visar att port 445 är stängd på Windows 10, men öppen på den andra enheten, vilket indikerar att denna kan vara sårbar. 

![alt text](Bilder/2.png)

![alt text](Bilder/3.png)

Vid vidare analys framgår att Windows 10 inte svarar på ICMP, men andra enheter svarar på ICMP-förfrågningar.

![alt text](Bilder/4.png)

SMB-portens status analyseras för att avgöra om tjänsten är åtkomlig.
445 är filtrerad på Windows 10, så det finns en brandvägg som blockerar trafik.  
På den andra enheten är porten öppen, det var klart sedan scanningen med `-O`, men nu bekräftas att det rör sig om en Windows 2008 server. Enheterna identifierade och en av dem kan vara sårbar för EternalBlue.

Domain och forest noteras, det kan komma till nytta längre fram i en attack.

![alt text](Bilder/5.png)


### Steg 2. Sårbarhetsscanning

Även i detta steg hade Nmap kunnat användas, det finns en vulnerability scanner där. Men eftersom eventuellt angreppet sker genom Metasploit och det finns scanner även där fallet valet på Metasploit.
Målet analyseras för att se om det är exploaterbart.
Windows 10 inkluderas fortsatt i analysen, för att visa på att det inte är en möjlig väg in, och att en lateral rörelse från servern är nödvändig. Den rörelsen som Zero Trust alltså hade stoppat.

En sökning visar oss att EternalBlue finns och sökvägar att använda.

![alt text](Bilder/6.png)

![alt text](Bilder/7.png)

Målet analyseras för att avgöra om det är sårbart för exploiten, genom en scanning: `use auxiliary/scanner/smb/smb_ms17_010`. Vi anger även vilka adresser vi är intresserade av att scanna genom `set RHOSTS`. Kommandot tar flera IP-adresser så vi anger båda adresserna vi har hittat.

Windows 10 är nåbar eftersom port 445 är filtrerad, vilket förhindrar exploatering via SMB, men Windows Server ser ut som ett möjligt mål.

![alt text](Bilder/8.png)

### Steg 3. Initial access

EternalBlue-exploiten analyseras för att se vilken information som måste anges, det visar sig vara mål-IP endast. 

`use exploit/windows/smb/ms17_010_eternalblue` 

Precis som tidigare anges mål-IP genom `set RHOSTS`, denna gång anges enbart IP till Windows 10 hosten.

![alt text](Bilder/9.png)

Ett verifieringsförsök genomförs, vilket bekräftar att Windows 10 inte är sårbar.

![alt text](Bilder/10.png)

Attacken riktas därefter mot servern genom att ange dess IP-adress via set RHOSTS, vilket resulterar i en meterpreter-session.
I detta skede etableras vanligtvis persistence för att möjliggöra fortsatt åtkomst, exempelvis genom backdoors eller återkommande anslutningar mot en C2-server. Detta steg utelämnas i denna laboration.

### Steg 4. Post-exploitation 

I denna fas analyseras systemet för att identifiera möjligheter till vidare angrepp. Vanliga steg är exempelvis att kartlägga systemet (Enumeration), försöka få högre åtkomst (Privilege Escalation) eller hitta filer med credentials (Credential Access).

![alt text](Bilder/11.png)

Nuvarande katalog verifieras och navigering sker till C:\ för att se vad som finns där.

![alt text](Bilder/12.png)

Katalogen C:\Users analyseras för att identifiera befintliga användarkonton. En Administratör, detta indikerar att systemet kan vara av intresse.

![alt text](Bilder/13.png)

Vidare analys genomförs av administratörens katalog.

![alt text](Bilder/14.png)

Användarkataloger undersöks då de ofta innehåller relevant information.

![alt text](Bilder/15.png)

En .txt-fil identifieras, vilket kan innehålla relevant information. Den undersöks och innehåller information som möjliggör en lateral rörelse till Windows 10.

![alt text](Bilder/16.png)

### Steg 5. Lateral movement

Nästa steg är att undersöka om nätverket implementerar Zero Trust-principer, om Windows 10 tillåter trafik från Servern. För det används pivoting.
En route skapas genom servern så det går att undersöka nätverket från angriparens system, med trafik som sker inom nätverket.

![alt text](Bilder/17.png)

Sen läggs sessionen i bakgrunden för att kunna lägga till en pivot-route

![alt text](Bilder/18.png)

Genom `show options` kontrolleras vilken information som behöver matas in. Det verifieras därefter att routen är aktiv med `route`

![alt text](Bilder/19.png)

Då är det dags att starta SOCKS-proxy. Proxychains kör SOCKS4 så det behöver matas in. Porten är 1080 som standard, det noteras men och lämnas orört. 

![alt text](Bilder/20.png)

Nästa steg är att kontrollera hur proxychains är konfigurerad, genom conf-filen `sudo nano /etc/proxychains4.conf`.
Avkommentera `dynamic_chain` och kommentera bort `strict_chain`. Med strict aktivt så avbryts det om något steg misslyckas medan dynamic accepterar fel och fortsätter. 
Längst ned finns `socks4 127.0.0.1 9050` som uppdateras till `socks4 127.0.0.1 1080`, vilket var standardporten i Metasploit.
Efter det genomförs en scanning, återigen är målet SMB-porten 445, och med pivoting är porten tillgänglig.

![alt text](Bilder/21.png)

SOCKS-proxy avslutas och sessionen återgår till meterpreter

![alt text](Bilder/22.png)

Nästa steg är att starta Windows shell och anslutningen verifieras genom ett ping-test

![alt text](Bilder/23.png)

En SMB-session etableras mot den administrativa resursen C$ och autentisering sker med AD-administratörscredentials.
Detta utnyttjar inga exploits, utan legitima Windows-funktioner baserat på giltiga credentials och implicit tillit inom nätverket.

![alt text](Bilder/24.png)

Åtkomst har därmed erhållits till Windows-datorn, vilket möjliggör vidare analys av systemet.

![alt text](Bilder/25.png)

### Steg 6. Collection och Exfiltration

Återstående steg är att extrahera filen från Windows 10 till servern.

![alt text](Bilder/26.png)

Sessionen återgår till Meterpreter och filen laddas ned från servern till angriparens system. Korrekt syntax kräver citationstecken eller escape-tecken.

![alt text](Bilder/27.png)

Filen har extraherats till angriparens system och konverterats till UTF-8 för att möjliggöra läsbarhet.

![alt text](Bilder/28.png)


### Slutsats
Denna laboration visar att säkerheten i ett nätverk inte avgörs av den starkaste enheten, utan av den svagaste. Trots att Windows 10-systemet inte var direkt exponerat eller exploaterbart utifrån, kunde det komprometteras genom lateral rörelse efter att en sårbar server tagits över.

Attacken lyckades inte på grund av en enskild sårbarhet, utan på grund av bristande kontroll av intern trafik och implicit tillit mellan system. Giltiga autentiseringsuppgifter, i kombination med tillgång till administrativa resurser som C$, möjliggjorde åtkomst utan behov av ytterligare exploits.

Detta visar att traditionell säkerhet, där fokus ligger på att skydda enskilda system är otillräcklig. När en angripare väl får fotfäste i nätverket blir interna system ofta åtkomliga om inte strikt segmentering och åtkomstkontroll är implementerad.

Zero Trust adresserar detta genom att eliminera implicit tillit och istället kräva explicit verifiering av varje åtkomstförsök, oavsett var i nätverket det sker. I detta scenario hade åtgärder som nätverkssegmentering, begränsning av SMB-trafik mellan enheter, samt separering och skydd av administrativa konton brutit attackkedjan och förhindrat lateral rörelse.

Slutsatsen är att det inte räcker att system är patchade och skyddade individuellt. Utan kontroll av intern kommunikation och identitetsbaserad åtkomst kan en angripare använda en enda sårbar enhet för att kompromettera hela nätverket.

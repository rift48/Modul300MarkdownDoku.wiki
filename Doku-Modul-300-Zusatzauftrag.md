# **Doku Modul 300 - Thema 10, 20 und 30**
# Bash und Git

## **Was ist Bash?**

Die  Bourne-again shell auch bekannt als Bash ist eine Freie Unix Shell Software und gehört auch 
zum GNU Projekt. Bash wird in unserem fall dazu verwendet um sich via SSH auf Virtuelle Maschinen
zu verbinden.

## **Bash befehle**

### **Administrator, Start und Stop Services und System**

- **sudo [-i]** - Superuser werden, ein Password ist nicht erforderlich. –i = permanent

- **sudo service <servicename> start|stop** - Starten und Stoppen eines Services z.B. apache2, mysql

- **sudo shutdown –r now** - Restart des Betriebssystems

- **sudo shutdown –h now** - Stoppen des Betriebssystems.

### **Dateien bearbeiten und Filesystem**

- **ls, rm, mv, cd** - Anzeigen, löschen, verschieben von Dateien und Wechsel Verzeichnis

- nano oder [vi](http://debiananwenderhandbuch.de/vi.html) - Texteditoren

- **df –h, free –m, w** - Diskbelegung, Speicherbelegung, Auslastung CPU

### **Netzwerk**

- **ifconfig** – Ausgabe der eigenen IP-Adresse

- **netstat -a** oder **netstat -tulpen** - Ausgabe der verwendeten Network Ports

- **net lookup *hostname*** - IP-Adresse für Hostname ausgeben.

### **Prozesse**

- **ps -ef** oder **top** - Anzeige der aktiven Prozesse

- **kill *pid*** - Prozess laut Prozess-Id (Nummer) beenden

### **Hilfsprogramme**

- **curl http://*server*** - Aufruf einer Webseite oder eines HTTP REST Services
- **wget http://*server*/*datei*** - kopieren einer Datei von einem Webserver
- **dos2unix *Datei*** - Datei vom DOS ins UNIX/Linux Format umwandeln. Wird immer dann benötigt wenn eine Datei von Windows nach Linux kopiert wird und überflüssige CR enthält.

## **Was ist Git**

Git ist ebenfalls eine sogenannte freie Software und wird verwendet um die Versionen von Dateien 
zu verwalten. Git wurde durch Linux torvalds initiiert der ebenfalls stark am GNU Projekt 
beteiligt war.

## **Was ist GitHub?**

GitHub ist eine Webanwendung die mit Git zusammenarbeitet. Es ist essenziell eine Verwaltungswebsite
 für patches in Softwareprojekten die eingebaute bug Tracking Funktionen hat.
 
## **Was ist VirtualBox?**

Virtualbox ist eine Opensource Software von Oracle die für Virtualisierungen verwendet wird. Sie kann
sowohl Windows als auch Linux Virtualisieren und kann auch Snapshots erstellen.

## **Andere Virtualisierungslösungen**

Zu Oracles VirtualBox gibt es zahlreiche alternativen wie zum beispiel der VMware player. Der VMware
player hat eine Gratisversion, benötigt aber ein kostenpflichtiges Upgrade um funktionen wie Snapshots
zu erstellen. Die ist schade da das erstellen von snapshots wahrscheindlich eines der besten features 
von Virtualisierungssoftware ist. Dies sind beides beispiele von Typ 2 Hypervisor Virtualisierungslösungen
(das heisst sie laufen auf dem Host Betriebssystem anders als Typ 1 Hypervisors die Direkt auf dem Kernel 
Arbeiten.)

# **Vagrant**

Vagrant ist eine Freie Ruby Anwendung und wurde von HashiCop Entwickelt. Vagrant wird gebraucht für das
verwalten von virtuellen Maschinen und ermöglicht einfaches Software Deployment. Vagrant wird als Wrapper
zwischen Virtualisierungssoftwares wie (ESXi,Hyper-V,KVM,QEMU,Virtualbox,VMware) verwendet um eine einfache
Systemkonfiguration zu gewährleisten.

## **Wichtige Vagrant befehle**

## Wie man ein Vagrant File Erstellt

- mkdir ubuntu

- cd ubuntu

- vagrant init ubuntu/xenial64

- vagrant up --provider virtualbox


## Wie man zu einem Internen Server Verbindet

- vagrant box add http://10.1.66.11/vagrant/ubuntu/xenial64.box --name ubuntu/xenial64

- vagrant init ubuntu/xenial64

- vagrant up --provider virtualbox

## Wichtige Vagrant Befehlte

- **vagrant init ubuntu/xenial64** = inizialisiert das Vagrant File (Muss im gleichen verzeichniss ausgeführt werden) - Parameter geben an welches Betriebssystem gewählt wurde und welche Prozessor Architektur Simuliert werden soll. **(OS/Prozessor)**

- **vagrant up** = startet die VMs nach ausführen dieses Befehls

- **vagrant resume** = Die Angehaltene Maschine läuft nun weiter

- **vagrant Reload** = started die virtuelle Maschinen neu

- **vagrant ssh *VirtuelleMaschine*** = verbindet mit der Virtuellen Maschine

- **vagrant halt** = stoppt die Virtuelle Maschine

- **vagrant suspend** = Suspendiert die Virtuelle Maschine

- **vagrant Destroy** = Stoppt und Löscht die Virtuelle Maschien

- **vagrant box list** = Zeigt alle installierten Boxen an

- **vagrant box add *NAME* *URL*** = Lädt ein Image herunter

- **vagrant status** = zeigt den status der aktuellen Virtuellen Maschinen an

# Advanced Packaging Tool (APT)

Das APT ist ein Packetverwaltungssystem der im Linux bereich verwendet wird. Es verwendet den dpkg als Packetverwalter und besteht aus einer Programmbibliothek die als repository gebraucht wird.

## Nützliche Befehle
- **sudo apt-get update** - Repositories aktualisieren

- **sudo apt-get -y install apache2** - Webserver Apache installieren

- **sudo apt-get -y upgrade** - bestehende Software aktualisieren

- **sudo apt-get -y autoremove** - Aufräumen, nicht mehr benötigte Software entfernen

- **sudo apt-cache search [keyword]** - Suchen nach einem bestimmen Programmpaket.

- **sudo dpkg -i [Programmpaket]** - Installieren eines vorher downloadeten Programmpaketes

# cURL (Clients for URLs/CURL URL Request Library)¨

cURL wird verwented im Daten in Rechnernetzen zu übertragen. Das Programm cURL steht unter einer offenen MIT-Lizenz und ist bestandteil der meisten Linux Distributionene und auch von Max OS X. Viele Programmiersprache verwenden ebenfalls die enthaltene Programmbibliothek libcurl.

# Versionsverwaltung

Eine Versionsverwaltung ist ein System das Änderungen and Dokumenten oder Dateien Festhält und Archiviert. Versionsverwaltung wird hauptsächlich von Softwareentwicklern verwendet um die übersicht zu behalten in allen Dateien und Programmen.

Die Aufgaben der Versionsverwaltung sind

- Protokolliereung aller änderungen - Man kann immer komplett nachvollziehen was geschehen ist

- Wiederherstellung alter zustände - Alte zuständer können wiederhergestellt werden im falle von Datenverlust oder anderer Probleme

- Archivierung = Es ist immer möglich auf alle versionen zu zu greifen

- Gemeinsamer zugriff = oft Problematisch kann aber Probleme können verhindert werden.

- Gleichzeitiger Arbeitsfortschritt = Entwickler können Gleichzeitg am gleichen Projekt arbeiten für eine maximale effizienz

# Repository

Ein Repository  ist ein verwaltendes Verzeichniss welches mehrere verschiedene formen annemen kann je nach dem in welchem anwendungsbereich es gebrauch wird. Beispiele von Anwendungszwecken sind wie folgt.

- Programme (Software Repository)

- Publikationen (Dokumentenserver)

- Datenmodelle (Meta-daten Repository)

# Apache

Apache HTTP Server ist ein quellenoffenes und freies Produkt der Apache Software Foundation und der meistbenuzte im Internet.

Der Apache-Server kann sehr gut mit sogenannten Modulen erweitert werden, die bestimmte Zusatzfunktionen mitbringen und immer mit 'mod_' beginnen (z. B. mod_rewrite, mod_php5, mod_ssl).

Es gibt Module u. a. für

- SSL (mod_ssl für OpenSSL, mod_gnutls für GnuTLS)

- Einbindung und Verwendung von dynamischen Skriptsprachen (u. a. mod_php5, mod_perl, mod_python)

- Unterstützung von zusätzlichen Protokollen (WebDAV: mod_dav, mod_dav_fs, mod_dav_lock, mod_dav_repos)

- Authentifizierung (mod_auth*)

- Weiterleitung an andere Server (mod_proxy)

## Installation (Apache mit cgi Module)

- sudo apt-get install apache2 apache2-doc 
- sudo a2enmod cgi
- sudo service apache2 restart


## Webseiten ablegen und aufrufen
Die Inhalte für den Server werden in einem als "document root" bezeichneten Verzeichnis abgespeichert. Dies bedeutet, dass der Apache Webserver dort nach den auszuliefernden (HTML-)Dateien schaut

Beim Linux sind die Dateien im **/var/www/html** Verzeichnis.

Von Client Seite werden die dort abgelegten Dateien, im Browser, mittels **http://_IP-Adresse VM_** abgerufen. Auf dem Linux, mittels **http://localhost**. Der Apache zeigt darauf hin seine Standardseite an.

# REST

Representational State Transfer (abgekürzt REST, seltener auch ReST) bezeichnet ein Programmierparadigma für verteilte Systeme.

REST hat das Ziel, einen Architekturstil zu schaffen, der die Anforderungen des modernen Web besser darstellt. Dabei unterscheidet sich REST vor allem in der Forderung nach einer einheitlichen Schnittstelle von anderen Architekturstilen.

Alle bauen APIs. Grob geschätzt bestehen 80 Prozent der heute entwickelten Anwendungen im Kern aus einer oder mehreren serverseitigen Komponenten, die Geschäftslogik kapseln und diese ihren Clients über ein RESTful API zur Verfügung stellen. Ist das REST-Paradigma einmal verstanden, dann sind REST-APIs klar und einfach zu benutzen.

Wird über HTTP zugegriffen, entsprechen die REST Operationen den HTTP-Abfragemethoden.

# HTTP (Hypertext Transfer Protocol)

Das Hypertext Transfer Protocol (HTTP, englisch für Hypertext-Übertragungsprotokoll) ist ein Protokoll zur Übertragung von Nachrichten und Daten. Es wird hauptsächlich eingesetzt, um Webseiten (Hypertext-Dokumente) aus dem World Wide Web (WWW) in einen Webbrowser zu laden. Es ist jedoch nicht prinzipiell darauf beschränkt und auch als allgemeines Dateiübertragungsprotokoll sehr verbreitet.

Jede Nachricht besteht dabei aus zwei Teilen, dem Nachrichtenkopf (englisch Message Header, kurz: Header oder auch HTTP-Header genannt) und dem Nachrichtenrumpf (englisch Message Body, kurz: Body). Der Nachrichtenkopf enthält die Anfragemethode und Informationen über den Nachrichtenrumpf wie etwa verwendete Kodierungen oder den Inhaltstyp. Der Nachrichtenrumpf enthält die Nutzdaten (siehe HTML unten).

Von den Nachrichten gibt es zwei unterschiedliche Arten: die Anfrage (englisch Request) vom Client an den Server und die Antwort (englisch Response) als Reaktion darauf vom Server zum Client. Die mbed Board's können als HTTP Client oder als HTTP Server Eingesetzt werden.

## HTML

Die Hypertext Markup Language (engl. für Hypertext-Auszeichnungssprache), abgekürzt HTML, ist eine textbasierte maschinenlesbare Sprache (markup language) zur Strukturierung digitaler Dokumente wie Texte mit Hyperlinks, Bildern und anderen Inhalten.

HTML-Dokumente sind die Grundlage des World Wide Web und werden von Webbrowsern dargestellt.

# NodeJS

Node.js ist eine serverseitige Plattform in der Softwareentwicklung zum Betrieb von Netzwerkanwendungen.

Insbesondere lassen sich Webserver damit realisieren.

Node.js wird in der JavaScript-Laufzeitumgebung „V8“ ausgeführt, die ursprünglich für Google Chrome entwickelt wurde, und bietet daher eine ressourcensparende Architektur, die eine besonders große Anzahl gleichzeitig bestehender Netzwerkverbindungen ermöglicht.

# Cloud Computing

Cloud Computing ist die Ausführung von Programmen die gar nicht auf dem Lokalen Rechner installiert sind sondern über das Internet (oder eine ander verbindung) abgerufen und ausgeführt werden. Dies ist extrem praktisch da man so Software zur verfügung stellen kann ohne wirklich Rechenleistung einzubüssen. Dies bedeuted das man Datenspeicher und Datensicherheit, Rechenkapazität und Netzkapazität sparen kann.

## Technische Realisierungen von Cloud Computing
### Infrastruktur (Infrastructure as a Service - IaaS)

Die Infrastruktur oder „Cloud Foundation“ stellt die unterste Schicht im Cloud Computing dar. Der Benutzer greift hier auf bestehende Dienste innerhalb des Systems zu, verwaltet seine Recheninstanzen (virtuelle Maschinen) allerdings weitestgehend selbst.

### Plattform (Platform as a Service - PaaS)

Der Entwickler erstellt die Anwendung und lädt diese in die Cloud. Diese kümmert sich dann selbst um die Aufteilung auf die eigentlichen Verarbeitungseinheiten. Im Unterschied zu IaaS hat der Benutzer hier keinen direkten Zugriff auf die Recheninstanzen. Er betreibt auch keine virtuellen Server.

### Anwendung (Software as a Service - SaaS)

Die Anwendungssicht stellt die abstrakteste Sicht auf Cloud-Dienste dar. Hierbei bringt der Benutzer seine Applikation weder in die Cloud ein, noch muss er sich um Skalierbarkeit oder Datenhaltung kümmern. Er nutzt eine bestehende Applikation, die ihm die Cloud nach aussen hin anbietet.

Beispiele von Softwares welche diese methode benutzen

- IaC – Infrastructure as Code - Vagrant

- IaaS – Infrastructure as a service – VM – AWS , Azure

- IaaP – Infrastrucutre as a Platform – Docker – Openshift

- Saas – Software as a service – office365


# Dynamic Infrastructure Platforms


Eine dynamische Infrastruktur-Plattform ist ein System, das Rechen-Ressourcen bereitstellt (Virtualisiert), insbesondere CPU (compute), Speicher (storage) und Netzwerke (networks), und diese Programmgesteuert zuweist und verwaltet, sogenannte Virtuelle Maschinen (VM).

Beispiele sind:

- Public Cloud - AWS, Azure, Digital Ocean, Google, exoscale, ...

- Private Cloud - CloudStack, OpenStack, VMware vCloud, ...

- Lokale Virtualisierung - Oracle VirtualBox, Hyper-V, ...

- Hyperkonvergente Systeme - Rechner die die oben beschriebenen Eigenschaften in einer Hardware vereinen.

# Dynamic Infrastructure Platforms - Anforderungen

Damit "Infrastructure as Code" auf "Dynamic Infrastructure Platforms" genutzt werden können, müssen sie die folgenden Anforderungen erfüllen:

- Programmierbar - Ein Userinterface ist zwar angenehm und viele Cloud Anbieter haben eines, aber für "Infrastructure as Code" muss die Plattform via Programmierschnittstelle (API) ansprechbar sein.
- On-demand - Ressourcen (Server, Speicher, Netzwerke) schnell erstellen und vernichtet.
- Self-Service - Ressourcen anpassen und auf eigene Bedürfnisse zuschneiden.
- Portabel - Anbieter von Ressourcen müssen austauschbar sein.
- Sicherheit, Zertifizierungen (z.B. ISO 27001), ...

# Infrastructure as Code

"Infrastructure as Code" ist ein Paradigma zur Infrastruktur-Automation basierend auf Best Practices von der Softwareentwicklung.

Im Vordergrund stehen konsistente und wiederholbare Definitionen für die Bereitstellung von Systemen und deren Konfiguration.

Die Definitionen werden in Dateien zusammengefasst, gründlich Überprüft und automatisch ausgerollt.

## Ziele der "Infrastructure as Code"

- IT Infrastruktur wird unterstützt und ermöglicht Veränderung, anstatt Hindernis oder Einschränkung zu sein.

- Änderungen am System sind Routine, ohne Drama oder Stress für Benutzer oder IT-Personal.

- IT-Mitarbeiter verbringen ihre Zeit für wertvolle Dinge, die ihre Fähigkeiten fördern und nicht für sich wiederholende Aufgaben.

- Fachanwender Erstellen und Verwaltung ihre IT Ressourcen, die sie benötigen, ohne IT-Mitarbeiter

- Teams sind in der Lage, einfach und schnell, abgestürztes System wiederherzustellen.

- Verbesserungen sind kontinuierlich und keine teuren und riskanten "Big Bang" Projekte.

- Lösungen für Probleme sind durch Implementierung, Tests, und Messen institutionalisiert, statt diese in Sitzungen und Dokumente zu erörtern.

# Linux

Linux ist ein Betriessystem das man selber anpassen kann wie gewünscht. Der Linux Kernel ist eine Freie Software, was heisst das jeder sich seine eigene versoin eines Linux Betriessystemes basteln kann. Über die Jahre haben sich gewisse Betriessysteme wie Ubuntu, Debian, OpenSuse oder RedHat etabliert. Eine solceh abstpaltung des ursprünglichen Linux Kernels nennt man eine Distribution.











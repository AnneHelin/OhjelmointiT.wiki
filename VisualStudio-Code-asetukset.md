# Python -kehitystyöaseman asennus

Kehitysympäristö on luotu VMWare-virtuaalikoneeseen. VMWare-versi on '16.2.4 build-20089737'
Virtuaalikoneen asetukset ilmenevät seuraavasta taulukosta:

| Asetus | Arvo|
|--|--|
 RAM | 8 GB
 HDD | 60 GB
 CPU | 4 ydintä
 NIC | VMWare NAT

## Käyttöjärjestelmä

Virtuaalikoneen käyttöjärjestelmä on Windows 10 Enterprise 21H2 64 bit suomalaisin maa-asetuksin

Käyttäjätunnus: 'AnneH'
Salasana: 'Q2werty'

Käyttöjärjestelmän asennuksen lisäksi virtuaalikoneeseen on asennettu VMWare Tools.

## Sovellukset

Sovelluskehitystyötä varten koneeseen on asennettu seuraavat sovellukset:

| Ohjelmisto | Versio | Käyttötarkoitus |
|---|---|---|
Google Chrome | Version 104.0.5112.81 (64-bit) | Selain
Mozilla FireFox | 103.02 (64-bit | Selain
Draw.io Desktop | 20.2.3 | Piirto-ohjelma 
ShareX | 14.1.0 | Kuvaruutukaappaus ja kuvaeditointi
Git | 2.37.2.2 | Versionhallinta
Githubb Dekstop | 3.0.5 | Versionhallinta [https://desktop.github.com/](Download for Windows (64-bits)
Visual Studio Code | 1.70.1 | koodieditori [https://code.visualstudio.com/download]
Python | 3.9.13 | ohjelmointikieli [https://www.python.org/downloads/windows/](https://www.python.org/downloads/windows/)

### Visual Studio Code:n asetukset


''' 


Welcome to the OhjelmointiT wiki!
Destination location:
      C:\Users\AnneH\AppData\Local\Programs\Microsoft VS Code

Start Menu folder:
      Visual Studio Code

Additional tasks:
      Additional icons:
         Create a desktop icon
      Other:
         Add "Open with Code" action to Windows Explorer file context menu
         Add "Open with Code" action to Windows Explorer directory context menu
         Register Code as an editor for supported file types
         Add to PATH (requires shell restart)
'''
Visualstudio code vaatii toimiakseen Git:n asennuksen. Lisäksi on sallittavaa paikalliselle kiintolevylle tallennetujen PowerShell-skriptien suorittaminen komennolla
   Set-ExecutionPolicy -ExecutionPolicy RemoteSigned

### ShareX:N asetukset

'''
Destination location:
      C:\Program Files\ShareX

Additional tasks:
      Additional shortcuts:
         Create a desktop shortcut
         Show "Upload with ShareX" button in Windows Explorer context menu
         Create a send to shortcut
      Other tasks:
         Run ShareX when Windows starts
'''
### Python Visual Studio Codessa

Python vaatii joitakin laajennuksia toimiakseen kunnolla. Jotta käyttöjärjestelmän Python-asennus pysyisi puhtaana luodaan virtuaaliympäristö, johon lisäkirjastot assennetaan
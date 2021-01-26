# WinSCP avoimen lähdekoodin ftp - asiakasohjelma
WinSCP ohjelmistoa käytetään kotikoneelta etäopiskelussa käytetävien virtuaalokoneiden ja asennusmedioiden laataamiseen koulun ftp-palvelimelta `ftp://itftp.raisioakk.fi/`. Ftp-palvelin kuuntelee porttia 21.

## Asennus
Ohjelman lataus URL -osoitteesta `https://winscp.net/eng/download.php` asennushetkellä versio 5.17.9

> 1. latauspainike asennustiedostolle `WinSCP-5.17.9-Setup.exe`

> > ![WinSCP asennustiedoston lataus](https://github.com/MarkoHietapohja/MaTi/blob/main/Docs/Pictures/WinSCP%20lataus%20revitty.png)

2. asennus järjestelmänvalvojana resussienhallinnasta
> > ![run as administrator](https://github.com/MarkoHietapohja/MaTi/blob/main/Docs/Pictures/WinSCP%20asennustiedoston%20k%C3%A4ynnistys%20hakemistosta.png)

> hyväksytään asennus
> > ![hyvaksyminen](https://github.com/MarkoHietapohja/MaTi/blob/main/Docs/Pictures/WinSCP%20asennuksen%20hyv%C3%A4ksyminen.png)

> käyttöoikeussopimuksen hyväksyminen
> > ![käyttöoikeussopimus](https://github.com/MarkoHietapohja/MaTi/blob/main/Docs/Pictures/Lisenssi.png)

> asennustyypin valinnaksi tyypillinen valinta
> > ![asennsutyyppi](https://github.com/MarkoHietapohja/MaTi/blob/main/Docs/Pictures/K%C3%A4ytt%C3%B6liittym%C3%A4valinta.png)

> käyttöliittymän alkuasetusvalinta
> > ![Alkuasetus](https://github.com/MarkoHietapohja/MaTi/blob/main/Docs/Pictures/K%C3%A4ytt%C3%B6liittym%C3%A4valinta.png)

> asenna
> > ![asenna](https://github.com/MarkoHietapohja/MaTi/blob/main/Docs/Pictures/Asenna.png)

valitut asennusasetukset
```
Destination location:
      C:\Program Files (x86)\WinSCP

Setup type:
      Typical installation

Selected components:
      WinSCP application
      Drag & drop shell extension (allows direct downloads, may require restart)
      Pageant (SSH authentication agent)
      PuTTYgen (key generator)
      Translations

Additional tasks:
      Enable automatic check for application updates (recommended)
         Enable collecting anonymous usage statistics
      Create a desktop icon
      Add upload shortcut to Explorer's 'Send to' context menu
      Register to handle URL addresses

Initial user settings (can be changed later)
      Commander
```

> asennus valmis, Open Getting started page valinta avaa WinSCP dokumentaatio sivun selaimeen
> > ![valmis](https://github.com/MarkoHietapohja/MaTi/blob/main/Docs/Pictures/WinSCP-finish%20valinnat.png)

### It-opintojen ftp-palvelimen konfigurointi

> | Numero | Asetus tai toiminto | Arvo|
> |---|---|---|
> 1 | File protocol | FTP
> 2 | Encryption | Ei salausta (Non Encryption)
> 3 | Host name | itftp.raisioakk.fi
> 4 | Port number | 21 (FTP:n oletus)
> 5 | User name | itedu
> 6 | Password | Q2werty
> 7 | Tallennuspainike | Save
> 8 | Yhteydenmuodostuspainike | Login
> > :warning: Tallenna yhteysasetukset Save (7) painikkeella ennen Login (8) painikkeenpainamista jotta tehdyt asetukset jää talteen.

![login ftp](https://github.com/MarkoHietapohja/MaTi/blob/main/Docs/Pictures/WinSCP%20login%20malli%20numeroin.png)

## Käyttöliittymä

| Numero | Toiminto |
|---|---|
1 | Otsikkopalkki
2 | Valikkorivi
3 | Painikevalikko
4 | Istuntovälilehdet
5 | Oman koneen kansiot
6 | FTP-palvelimen kansiot

![WinSCP käyttöliittymä](https://github.com/MarkoHietapohja/MaTi/blob/main/Docs/Pictures/WinSCP_K%C3%A4ytt%C3%B6liittym%C3%A4.png)




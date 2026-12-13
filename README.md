# LakuCraftin verkkosivut

Valmis staattinen sivusto GitHub Pagesiin. Sivusto toimii ilman build-työkaluja.

## Ennen julkaisua

1. Avaa `config.js`.
2. Lisää `serverAddress`-kenttään oikea Minecraft-palvelimen osoite.
3. Tarkista Discord-kutsulinkki `index.html`-tiedostosta.
4. Tarkista äänestyssivujen osoitteet `config.js`-tiedoston `voteLinks`-listasta.

Älä lisää API-avaimia, salasanoja tai muita salaisuuksia tähän julkiseen sivustoon.

## Julkaisu GitHub Pagesissa

1. Luo GitHubiin uusi repository esimerkiksi nimellä `lakucraft-sivut`.
2. Lataa tämän kansion **sisältö** repositoryn juureen ja puske tiedostot `main`-haaraan.
3. Avaa repositorion **Settings → Pages**.
4. Valitse **Deploy from a branch**, branchiksi `main` ja kansioksi `/(root)`, sitten **Save**.
5. GitHub näyttää julkaistun sivun osoitteen Pages-asetuksissa.

Sivun voi esikatsella avaamalla `index.html` selaimessa.

Etusivun äänestysnapit luetaan `config.js`-tiedostosta. Ylläpito esitellään etusivulla, jossa on myös `assets/lakucraft-pelikuva-joulu.png`-kuvaa käyttävä kuvagalleria. Palvelimen osoite ja tilatiedot näkyvät vain `liity.html`-liittymissivulla; osoite kopioidaan `config.js`-tiedoston `serverAddress`-asetuksesta. Liittymissivulla on myös ohje Simple Voice Chat -asiakasmodin lataamiseen.

Sivuston tumma, sinisävyinen ulkoasu määritellään `quut-inspired.css`-tiedostossa. Etusivulla ei näytetä pelimuotoja tai palvelimen IP-osoitetta; liittymisohjeet ja osoite löytyvät `liity.html`-sivulta.

Kaikilla sivuilla on yhteinen alatunniste. Kauppa- ja arvo-ohjeet, ylläpitohakemus sekä rangaistuksen lievennyspyyntö ohjaavat tällä hetkellä Discordiin, koska erillisiä verkkokaupan ja hakemusten osoitteita ei ole asetettu. Arvojen ajantasaiset tiedot löytyvät etusivun "Miten saa arvoja?" -osiosta. Käyttöehdot ja tietosuojaseloste ovat sääntösivun alaosassa.

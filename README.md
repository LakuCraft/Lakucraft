# LakuCraftin verkkosivut

Valmis staattinen sivusto GitHub Pagesiin. Sivusto toimii ilman build-työkaluja.

## Päivittäminen

Muokkaa tiedostoja tässä repossa ja puske muutokset `main`-haaraan. GitHub Pages julkaisee juuren tiedostot automaattisesti.

`config.js` sisältää palvelimen osoitteen, Minecraft-version, Bedrock-portin ja äänestyssivut. Discord-kutsu ja sivujen sisältö ovat HTML-tiedostoissa. Älä lisää julkiseen repositorioon salasanoja tai API-avaimia.

## Sivusto

Sivusto: <https://lakucraft.github.io/Lakucraft/>

Etusivulta löytyvät pelimuodot, säännöt, palvelinhakemus ja rankit. Yhteisösivulla ovat äänestyslinkit, palvelinkuvat ja ylläpitotiimi. Liittymisohjeet ja palvelintiedot ovat omilla sivuillaan.

Yhteisösivun äänestysnapit luetaan `config.js`-tiedoston `voteLinks`-listasta. Palvelimen tila haetaan ulkoisesta statuspalvelusta.

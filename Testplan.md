# Testplan – Inlogfunctie (EchoChat)

## 1. Doel
Het doel van dit testplan is het verifiëren dat de inlogfunctie van EchoChat correct, veilig en gebruiksvriendelijk werkt voor eindgebruikers.

## 2. Scope
Dit testplan richt zich op:
- Inloggen met bestaande gebruikers
- Registratie van nieuwe gebruikers
- Validatie van invoervelden
- Foutafhandeling
- Beveiligingsaspecten rondom authenticatie

Niet binnen scope:
- Wachtwoord reset
- Autorisatie na inloggen

## 3. Testomgeving
- EchoChat backend (lokaal of testomgeving)
- Client applicatie (indien van toepassing)
- Database met vooraf aangemaakte testgebruikers

## 4. Testdata
| Gebruiker | Wachtwoord | Omschrijving |
|----------|------------|--------------|
| user1 | correct_pw | Geldige gebruiker |
| user2 | fout_pw | Verkeerd wachtwoord |
| onbekend | n.v.t. | Niet-bestaande gebruiker |

## 5. Functionele Testcases

### 5.1 Inloggen

| ID | Testcase | Invoer | Verwacht resultaat |
|----|----------|--------|-------------------|
| TC-01 | Succesvol inloggen | Geldige gebruikersnaam en wachtwoord | Gebruiker wordt ingelogd en krijgt toegang |
| TC-02 | Verkeerd wachtwoord | Geldige gebruikersnaam, fout wachtwoord | Foutmelding dat gegevens onjuist zijn |
| TC-03 | Onbekende gebruiker | Niet-bestaande gebruikersnaam | Foutmelding dat gebruiker niet bestaat |
| TC-04 | Lege velden | Geen gebruikersnaam en wachtwoord | Validatiemelding dat velden verplicht zijn |
| TC-05 | Alleen gebruikersnaam ingevuld | Gebruikersnaam zonder wachtwoord | Validatiemelding |
| TC-06 | Alleen wachtwoord ingevuld | Wachtwoord zonder gebruikersnaam | Validatiemelding |

## 6. Inputvalidatie

| Test | Invoer | Verwacht resultaat |
|-----|--------|-------------------|
| Lange invoer | Zeer lange gebruikersnaam | Invoer wordt geweigerd of beperkt |
| Speciale tekens | Script- of injectie-achtige invoer | Geen uitvoering, veilige foutmelding |
| Spaties | Gebruikersnaam met voor/achter spaties | Correct afgehandeld (trim of fout) |

## 7. Beveiligingstests

### 7.1 Authenticatie
- Inloggen is niet mogelijk zonder geldige combinatie van gebruikersnaam en wachtwoord
- Beveiligde functionaliteit is niet toegankelijk zonder ingelogd te zijn
- Authenticatiegegevens worden niet zichtbaar opgeslagen of teruggestuurd

### 7.2 Misbruik
- Meerdere mislukte inlogpogingen worden gedetecteerd
- Systeem blijft stabiel bij herhaalde foutieve pogingen

## 8. Gebruikerservaring

- Duidelijke foutmeldingen bij mislukte login
- Verplichte velden zijn visueel herkenbaar
- Inloggen via Enter-toets werkt
- Gebruiker blijft op loginpagina bij fouten

## 9. Acceptatiecriteria
- Alle functionele testcases slagen
- Onjuiste invoer leidt tot duidelijke foutmeldingen
- Geen beveiligingsproblemen bij login
- Inlogfunctie werkt consistent en betrouwbaar


# Test-report inlog functie:
- Login is compleet geslaagd op alle vakken, inloggen was in orde en er is geen revisie nodig. Alle validaties werken in orde en is geen extra werk aan nodig.
- Bij het testen van registratie bleek dat emails daar nog niet werden geregisteerd, hiervoor is een item aangemaakt en word aan de sprint toegevoegd.

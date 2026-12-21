# Uitfaseren Exchange 2019 On-Premise & Interne SMTP Relay (met behoud van Entra Connect)

![Exchange-2019-uitfaseren_plan Banner](Exchange-2019-uitfaseren_plan.png)

Dit document beschrijft het volledige, gefaseerde stappenplan om:
1. Alle interne ongeauthenticeerde SMTP-relay (poort 25) weg te migreren van Exchange 2019 naar Exchange Online (bij voorkeur via een interne relay-gateway of rechtstreeks waar passend).
2. De laatste on-premise Exchange 2019-server definitief uit te zetten volgens Microsofts officiële **Management Tools-only** methode.
3. **Entra Connect** (AD-synchronisatie) te blijven gebruiken voor het beheer van mailattributen in Active Directory.

> **Cruciale waarschuwing:** Verwijder Exchange 2019 **NOOIT** via *Control Panel* of `setup.exe /mode:Uninstall`. Daarmee worden de Exchange-attributen uit je Active Directory-schema verwijderd, wat je gesynchroniseerde gebruikers in Exchange Online breekt.

---

## Inhoudsopgave

- [Uitgangssituatie & Doelarchitectuur](#uitgangssituatie--doelarchitectuur)
- [Fase 1: Voorbereiding, Backup & Inventarisatie](#fase-1-voorbereiding-backup--inventarisatie)
- [Fase 2: Migratie & Uitfasering van Interne SMTP Relay](#fase-2-migratie--uitfasering-van-interne-smtp-relay)
- [Fase 3: Inrichten Exchange Management Tools-only Beheer-VM](#fase-3-inrichten-exchange-management-tools-only-beheer-vm)
- [Fase 4: Opruimen Hybride Configuratie, Connectoren & DNS](#fase-4-opruimen-hybride-configuratie-connectoren--dns)
- [Fase 5: Scream Test (VM uitschakelen)](#fase-5-scream-test-vm-uitschakelen)
- [Fase 6: Definitief Opruimen Active Directory & Server](#fase-6-definitief-opruimen-active-directory--server)
- [Beheer na Migratie (Dagelijkse PowerShell-commando's)](#beheer-na-migratie-dagelijkse-powershell-commandos)
- [Rollback Overzicht](#rollback-overzicht)

---

## Uitgangssituatie & Doelarchitectuur

| Component | Huidig | Doel |
| :--- | :--- | :--- |
| **Mailboxen** | Exchange Online | Exchange Online |
| **Identiteiten** | On-premise AD → Entra Connect | On-premise AD → Entra Connect |
| **SMTP Relay (intern)** | Ongeauthenticeerd op poort 25 via Exchange 2019 | Exchange Online Inbound Connector (via vast IP / interne relay-gateway), Direct Send of Graph API |
| **Attribuutbeheer** | Exchange 2019 Server (ECP / EMS) | Alleen **Exchange Management Tools** (PowerShell) op een beheer-VM |
| **On-premise Exchange** | Draaiende Exchange 2019 VM | Uitgezet en AD-objecten opgeruimd (geen patch-/CVE-last meer) |

---

## Fase 1: Voorbereiding, Backup & Inventarisatie

Voordat je wijzigingen aanbrengt, leg je de huidige configuratie vast voor zowel audit als rollback.

### Acties
1. **Maak een volledige export van de huidige Exchange-configuratie:**
   ```powershell
   # Uitvoeren in Exchange Management Shell (EMS) op Exchange 2019
   Get-HybridConfiguration | Export-Clixml C:\Backup\HybridConfig.xml
   Get-ReceiveConnector | Export-Clixml C:\Backup\ReceiveConnectors.xml
   Get-SendConnector | Export-Clixml C:\Backup\SendConnectors.xml
   Get-ClientAccessService | Select Name, AutoDiscoverServiceInternalUri | Export-Csv C:\Backup\SCP.csv -NoTypeInformation
   ```
2. **Maak een export van je Exchange Online-connectoren:**
   ```powershell
   Connect-ExchangeOnline
   Get-InboundConnector | Export-Clixml C:\Backup\EXO_InboundConnectors.xml
   Get-OutboundConnector | Export-Clixml C:\Backup\EXO_OutboundConnectors.xml
   ```
3. **Maak een VM-snapshot / backup** van je Exchange 2019-server (zonder lange retentie voor AD-tombstones; liever een verse image-backup).
4. **Exporteer je actuele DNS-zones** (intern en extern: MX, SPF, Autodiscover, DKIM, DMARC).

### Rollback
- In deze fase worden geen productiewijzigingen doorgevoerd; de exports dienen als herstelbasis voor alle volgende fases.

---

## Fase 2: Migratie & Uitfasering van Interne SMTP Relay

Het doel is om het verkeer op poort 25 richting Exchange 2019 terug te brengen naar **0 berichten per dag** over een periode van minimaal 14–30 dagen.

### Stap 2.1: Monitoring & Inventarisatie inschakelen
1. Zet **Protocol Logging** aan op de interne relay Receive Connector(s) van Exchange 2019:
   ```powershell
   Get-ReceiveConnector | Where-Object {$_.Name -like "*Relay*"} | Set-ReceiveConnector -ProtocolLoggingLevel Verbose
   ```
2. Verzamel en groepeer de logs dagelijks op `ClientIp` en `Sender` (via SIEM, firewall/NetFlow-logging of PowerShell op de Exchange transport logs).
3. Categoriseer elke gevonden bron:
   - **Eigen scripts / applicaties:** Migreer naar **Microsoft Graph API (`sendMail`)** of een dedicated mail-API.
   - **Alleen interne meldingen (printers, monitoring):** Geschikt voor **Direct Send** (`<domein>.mail.protection.outlook.com:25`) of interne relay-gateway.
   - **Externe ontvangers / legacy appliances:** Routeer via een lichte interne **SMTP relay-gateway** (bijv. Postfix met per-IP logging) → **Exchange Online Inbound Connector** (op basis van vast publiek NAT-IP + TLS).

### Stap 2.2: Doelpad inrichten
1. Maak in Exchange Online een **Inbound Connector** aan (*Partner organization → Microsoft 365*) op basis van je vaste publieke uitgaande IP-adres (of certificaat).
2. Controleer je **SPF-record** en voeg indien nodig het uitgaande NAT-IP of `include:spf.protection.outlook.com` correct toe.
3. Richt (aanbevolen) een interne relay-gateway in zodat je per interne server in de lokale logs blijft zien wie wat verstuurt.

### Stap 2.3: Wave-gewijze cutover
1. **Pilot:** Migreer 2–3 niet-kritieke bronnen. Valideer ontvangst, SPF/DKIM/DMARC-alignment en bounces in Exchange Online Message Trace.
2. **Productie-waves:** Migreer per groep (monitoring, backups, printers/scanners, ERP/overige servers).
3. **Zero-traffic check:** Controleer na de laatste migratie minimaal 14–30 dagen dat er geen enkele interne server meer op poort 25 tegen Exchange 2019 praat (let op maandelijkse/kwartaalrapportages en backup-jobs!).

### Stap 2.4: Quarantaine van poort 25 op Exchange 2019
1. Blokkeer poort 25 naar Exchange 2019 op de interne firewall of schakel de relay Receive Connector uit:
   ```powershell
   Get-ReceiveConnector -Identity "EXCH2019\Interne Relay" | Set-ReceiveConnector -Enabled $false
   ```
2. Monitor nog 1–2 weken op firewall-drops / meldingen van vergeten processen.

### Rollback (Fase 2)
- **Losse applicatie/server:** Zet de SMTP smart host van die specifieke server terug naar het IP/FQDN van Exchange 2019.
- **Algehele relay:** Zet de Receive Connector op Exchange 2019 weer aan:
  ```powershell
  Get-ReceiveConnector -Identity "EXCH2019\Interne Relay" | Set-ReceiveConnector -Enabled $true
  ```
  En open poort 25 weer op de interne firewall.

---

## Fase 3: Inrichten Exchange Management Tools-only Beheer-VM

Omdat Entra Connect actief blijft, moet je een ondersteunde manier behouden om mailattributen (`proxyAddresses`, `mail`, enz.) in AD te beheren.

### Acties
1. Zet een nieuwe, lichtgewicht Windows Server VM neer (domeinlid) die fungeert als beheerstation.
2. Installeer hierop **uitsluitend de Exchange Management Tools** van **exact dezelfde Cumulative Update (CU)-versie** als je Exchange 2019-server (via het Exchange 2019 ISO/installatiemedium: *Management Tools* selecteren, zonder Mailbox role).
3. Voeg op deze VM de benodigde beheerders toe aan de juiste AD/Exchange-beheergroepen.
4. Test vanuit PowerShell op de nieuwe VM of je een bestaand AD-object kunt uitlezen met:
   ```powershell
   Add-PSSnapin Microsoft.Exchange.Management.PowerShell.SnapIn
   Get-RemoteMailbox -ResultSize 5
   ```
5. Pas eventuele geautomatiseerde provisioning-scripts (bijv. HR/IAM) aan zodat ze voortaan deze beheer-VM aanroepen in plaats van de oude Exchange 2019-server.

### Rollback (Fase 3)
- De oude Exchange 2019-server is in deze fase nog volledig operationeel. Bij problemen met scripts of snap-ins val je direct terug op de Exchange Management Shell / ECP van de bestaande server.

---

## Fase 4: Opruimen Hybride Configuratie, Connectoren & DNS

### Acties
1. **Service Connection Point (SCP) leegmaken** op Exchange 2019 (voorkomt dat interne Outlook-clients naar de oude server zoeken):
   ```powershell
   Set-ClientAccessService -Identity "EXCH2019" -AutoDiscoverServiceInternalUri $null
   ```
2. **Hybride connectoren opruimen:**
   - Controleer en verwijder in **Exchange Online** de hybride Inbound/Outbound connectoren die nog naar je on-premise Exchange 2019-server verwijzen (laat je **nieuwe SMTP Relay Inbound Connector** uit Fase 2 uiteraard staan!).
   - Verwijder on-premise de Send Connector richting Microsoft 365.
3. **HybridConfiguration-object verwijderen (optioneel in deze stap of in Fase 6):**
   - Verwijder `HybridConfiguration` met `Remove-HybridConfiguration` zodra alle hybride mailflow is gestopt.
4. **DNS opschonen:**
   - Zorg dat `autodiscover.<domein>` extern en intern naar `autodiscover.outlook.com` wijst.
   - Controleer dat het **MX-record** direct naar Exchange Online (`<domein>.mail.protection.outlook.com`) wijst.
   - Verwijder het oude publieke IP van Exchange 2019 uit je **SPF-record** (nadat je zeker weet dat dit IP niet voor de nieuwe SMTP relay-gateway wordt gebruikt).
5. **Controleer Entra Connect:** Verifieer dat de synchronisatie zonder fouten blijft draaien.

### Rollback (Fase 4)
- Herstel het SCP-record vanuit je export in Fase 1 (`Set-ClientAccessService -AutoDiscoverServiceInternalUri ...`).
- Herstel DNS-records (verlaag de TTL 24–48 uur van tevoren naar 300 seconden voor snelle omschakeling!).
- Herstel de verwijderde hybride connectoren vanuit de `.xml`-backups uit Fase 1 (of door de *Hybrid Configuration Wizard* opnieuw te draaien).

---

## Fase 5: Scream Test (VM uitschakelen)

Voordat je de server definitief uit Active Directory verwijdert, draai je een veilige uitloopperiode.

### Acties
1. **Stop alle Exchange-services** op de Exchange 2019-VM (of schakel de VM netjes uit: *Shut Down*, **niet** verwijderen!).
2. **Monitor minimaal 2–4 weken** op:
   - Eventuele foutmeldingen in applicaties, monitoring of backup-jobs.
   - Mailflow (inkomend, uitgaand én alle interne SMTP-relay).
   - Entra Connect-synchronisatie (geen onverwachte attribuutfouten).
   - Gebruikersbeheer via de nieuwe Management Tools-only VM.

### Rollback (Fase 5)
- De rollback in deze fase is het eenvoudigst: **zet de Exchange 2019-VM weer aan**. Alle configuratie en data staan er nog exact zoals voor de uitschakeling.

---

## Fase 6: Definitief Opruimen Active Directory & Server

> **Let op:** Deze stap voer je pas uit na een succesvolle *scream test* zonder incidenten. Gebruik hiervoor de officiële **AD-opruimstappen van Microsoft** (*Permanently shut down the last Exchange server*), **niet** het de-installatieprogramma.

### Acties
1. **Zet de Exchange 2019-VM uit** en verbreek indien nodig de netwerkverbinding.
2. **Voer Microsofts officiële AD-opruimprocedure uit** (o.a. via de door Microsoft geleverde scripts/stappen om het server-object en de bijbehorende Exchange-configuratie-objecten in AD veilig op te ruimen, **met behoud van de Exchange-attributen op gebruikersobjecten**).
3. **Verwijder de `Exchange 2019`-VM** uit je hypervisor (VMware/Hyper-V) en ruim de bijbehorende backups/snapshots op volgens je bewaarbeleid.
4. **Update CMDB, monitoring en documentatie:** Verwijder checks op de oude Exchange 2019-server en voeg de Management Tools-only VM (en eventuele SMTP relay-gateway) toe.

### Rollback (Fase 6)
- Na het definitief opschonen van het Exchange-serverobject uit Active Directory is een directe rollback van de oude Exchange 2019-VM **niet meer mogelijk/ondersteund**.
- Heb je onverhoopt toch weer een draaiende Exchange-server nodig? Dan bouw je een nieuwe Exchange-server met `/Mode:RecoverServer` (of een verse installatie) volgens Microsoft-documentatie.

---

## Beheer na Migratie (Dagelijkse PowerShell-commando's)

Op de **Management Tools-only VM** kun je nu zonder draaiende Exchange-server je gebruikers blijven beheren (via de Exchange PowerShell snap-in):

```powershell
# Snap-in laden
Add-PSSnapin Microsoft.Exchange.Management.PowerShell.SnapIn

# Nieuwe remote mailbox aanmaken voor een AD-gebruiker
Enable-RemoteMailbox -Identity "j.jansen" -RemoteRoutingAddress "j.jansen@<tenant>.mail.onmicrosoft.com"

# Extra e-mailalias (proxyAddress) toevoegen
Set-RemoteMailbox -Identity "j.jansen" -EmailAddresses @{add="smtp:jan.jansen@jouwdomein.nl"}

# Gebruiker verbergen in de Global Address List (GAL)
Set-RemoteMailbox -Identity "j.jansen" -HiddenFromAddressListsEnabled $true
```

---

## Rollback Overzicht

| Fase | Impact | Rollback-snelheid | Rollback-methode |
| :--- | :--- | :--- | :--- |
| **Fase 1 (Backup)** | Geen | N.v.t. | Geen productiewijziging. |
| **Fase 2 (SMTP Relay)** | Middel | Minuten | Smart host terugzetten of Receive Connector weer inschakelen. |
| **Fase 3 (Mgmt Tools)** | Laag | Direct | Oude Exchange Management Shell / ECP blijft beschikbaar. |
| **Fase 4 (Hybride/DNS)** | Middel–Hoog | Minuten–Uren (afh. van DNS TTL) | SCP/DNS/Connectoren terugzetten vanuit exports in Fase 1. |
| **Fase 5 (Scream Test)** | Hoog | Minuten | Exchange 2019-VM weer aanzetten. |
| **Fase 6 (AD-opruiming)** | Definitief | Complex | Geen simpele VM-rollback; alleen herstel via officiële Exchange-recovery. |

# Changelog

## 0.1.20

### Nieuw
- **Nieuwe sensoren**
  - *COP kwartier*: de COP van het huidige kwartier, met kwartierhistorie.
  - *Duur laatste opwarmrun*: de werkelijke duur van de laatste afgeronde run, met start- en eindtijd.
  - *Boilertemperatuur*: de actuele gemiddelde temperatuur van de ingestelde probes, met de doeltemperatuur.
  - *Boilertemperatuur laatste run*: de gemiddelde boilertemperatuur tijdens de laatste run.
  - *Boilerstatus*: laat zien of de boiler nu echt verwarmt, plus de ruwe status.
- **Onderhoud: leertabel wissen.** Een nieuwe optie in het menu Configureren wist de geleerde opwarmsnelheid- en buitentemperatuurtabellen, pas na een bevestiging. De opwarmruns en de COP-historie blijven staan.
- **Twee leersporen voor de backup-bijverwarming.** Naast de gecombineerde tabel leert de integratie nu apart met de backup-schakelaar aan (bijverwarming geblokkeerd) en uit (bijverwarming toegestaan). Een spoor telt per band pas mee vanaf 3 metingen. Tot die tijd geldt de gecombineerde tabel, voor "toegestaan" met een gemeten backupfactor.
- **Grafiek met historie.** *Opwarmverwachting* en *Opwarmblok zon* bewaren de waarden van afgelopen kwartieren. De grafiek loopt daardoor van deadline − 24 u tot de deadline, ook voor COP en zonne-overschot. *Opwarmblok zon* heeft een nieuw attribuut `overschot` met het zonne-overschot per kwartier.
- **Meer attributen.**
  - *Boiler opwarmduur*: `backupfactor`, `doeltemperatuur_effectief`, `plan_marge`, `voorspelling_nauwkeurigheid` en `uitschieter_runs`.
  - *Gemeten COP boiler*: `tabel_cop`, `kalibratiefactor`, `runs_gebruikt`, `factor_afgeleid` en `backup_stand`.
  - *Boiler opwarmen volgend blok*: prijs, kosten, duur, blok en alternatieven, net als bij het huidige blok.

### Verbeterd
- **Gemeten COP opnieuw opgezet.** De COP-tabel bepaalt het verloop met de buitentemperatuur en de gemeten runs bepalen het niveau. COP(T) = tabel(T) × kalibratiefactor. De factor is de mediaan van gemeten/tabel-COP over recente runs met dezelfde backupstand. Runs met een kleine temperatuurstijging tellen niet mee. Voorheen was de COP het gemiddelde van de 5 runs met de dichtstbijzijnde buitentemperatuur.
- **Opwarmsnelheid.** De kwadratische fit is vervangen door een dalende, gewogen fit door de gemeten banden. De buitentemperatuurfactor stijgt met de buitentemperatuur en is genormaliseerd op 10 °C.
- **Realistische einddoeltemperatuur.** De boiler stopt op zijn eigen thermostaat net onder het doel. De duurschatting rekent daarom naar de temperatuur waarop recente runs echt eindigden.
- **Planmarge uit de praktijk.** De planning reserveert de berekende duur maal de P80 van de verhouding werkelijke/voorspelde duur over recente runs, nooit minder dan de berekende duur. De sensor toont de berekende duur zelf.
- **Uitschieters leren niet mee.** Een run met een veel lagere COP dan recente runs (tapwater, ontdooien) vervuilt de tabellen niet meer. Het leren gebeurt pas als de run is afgerond.
- **Rundetectie op basis van de boilerstatus.** De boilerstatus is leidend, niet alleen de energiemeter. Een tijdelijk onbeschikbare status (defrost, time-out van de koppeling) houdt een lopende run nog 5 minuten open. Zolang de status verwarmen meldt, lopen de run en het leren door, ook als de meter even niets meldt.
- **Meteronderbrekingen.** Komt de meter terug na een onderbreking, dan telt het opgelopen verbruik bij dezelfde run. Bij een echte meterreset wordt de run afgebroken. Is het verbruik onvolledig, dan bewaart de run wel de duur en temperatuur, maar laat hij verbruik en COP leeg. Zo ontstaat er geen valse hoge COP.
- **Backup-schakelaar betrouwbaarder.** Een Zigbee-relais kan een commando missen. Het terugschakelen aan het eind van de run wordt daarom na enkele seconden gecontroleerd en zo nodig herhaald.

### Gewijzigd
- De geplande opwarmduur schakelt de boiler niet meer uit. De boiler stopt op zijn eigen thermostaat. Een vangnet van maximaal 3 uur per run (`BOILER_MAX_RUN_MINUTES`) vervangt de vaste marge van 15 minuten (`BOILER_MARGIN_MINUTES`).

## 0.1.19
- Eerste publieke versie.

# Sjekkliste App utvikling
Et forsøk på å lage en sjekkliste for deler av appen som oftest konfigureres. Tanken er ikke å bruke alt for hver app, men heller bruke listen selv. 

## applicationmetadata.json
- [ ] Logo satt riktig
- [ ] Appnavn er satt for alle språk
- [ ] `copyInstanceSettings: true`
- [ ] `enableFileScan: true`

## appsettings.json
- [ ] `FeatureManagement.NewPdfGeneration: true`

## policy.xml
- [ ] Riktig roller er satt
- [ ] Authentication level er satt riktig

## process.bpmn
- [ ] For flere prosess-steg, så er disse konfigurert

## Logikk 
- [ ] Klienter
- [ ] Instantiation
- [ ] DataProcessing
- [ ] Validation

## Modell
- [ ] Datamodel
- [ ] model.prefill.json

## Options
- [ ] Statiske kodelister
- [ ] IAppOptionsProvider

## UI
- [ ] Layouts
- [ ] Summary

## Tests
- [ ] Unit tests skrevet
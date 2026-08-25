# Origon Sync — nedlastinger

Dette repoet holder installasjonsfiler og selvoppdateringsartefakter for
Origon Sync. Kildekoden ligger i et privat repo; hver release her bygges og
publiseres automatisk av CI derfra.

- **Installasjon:** last ned nyeste `.dmg` (macOS) eller `-setup.exe`
  (Windows) fra [releases](../../releases/latest). Managed Windows-maskiner
  får appen via Intune/Firmaportalen.
- **Selvoppdatering:** appen sjekker `latest.json` her ved oppstart og tilbyr
  oppdatering. Oppdateringene er kryptografisk signert; appen installerer
  ingenting som ikke er bygget av vår pipeline.

Feilmeldinger og spørsmål rettes internt i Origon — ikke her.

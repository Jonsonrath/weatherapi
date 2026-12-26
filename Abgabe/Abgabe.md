# Abgabe: GitHub Actions erweitern – Smoke-Test, Release & Discord

## Abgabe-Checkliste
- [x] Grüner Workflow-Lauf mit erfolgreichem Smoke-Test: https://github.com/Jonsonrath/weatherapi/actions/runs/49563601526
- [x] Release v1.0.0 mit ZIP (`weather-api-v1.0.0.zip`): https://github.com/Jonsonrath/weatherapi/releases/tag/v1.0.0 (Tag-Lauf: https://github.com/Jonsonrath/weatherapi/actions/runs/49564109356)
- [x] Grüne Discord-Nachricht: `screenshots/discord-gruen.png` (Text der Nachricht unten)
- [ ] Rote Discord-Nachricht: `screenshots/discord-rot.png` – noch offen (Experiment 1 mit `/WeatherForecastXYZ` pushen)
- [x] Antworten auf die Kontrollfragen

## Grüne Discord-Nachricht (Text)
> Success: Weather-API: v1.0.0
> Ausgelöst von Jonsonrath
> Ref: refs/tags/v1.0.0
> Event: push
> Commit: c2cb629 Add smoke test, release and Discord notify jobs
> Workflow: Build and deploy ASP.Net Core app to an Azure Web App

## Kontrollfragen
1. Warum kann ein Deployment grün sein, obwohl die API nicht funktioniert? → Der Deploy-Schritt (`azure/webapps-deploy`) prüft nur, ob die Dateien hochgeladen wurden, nicht ob die App startet und antwortet. Das prüft erst der Smoke-Test.
2. Warum gibt es in Program.cs keine Startseite und kein Swagger? → Swagger wird nur bei `app.Environment.IsDevelopment()` aktiviert; Azure läuft als Production. Es gibt kein `MapGet("/")`, nur `/weatherforecast` – daher 404 auf der Start-URL.
3. Warum steht `contents: write` nur beim Job release? → Least Privilege: global gilt `contents: read`, deploy hat `contents: none`. Nur release muss eine Release anlegen und braucht Schreibrechte; ein kompromittierter Schritt in anderen Jobs kann so nichts ins Repo schreiben.
4. Was passiert ohne `if:` bei notify, wenn der Build fehlschlägt? → Jobs werden standardmäßig übersprungen, wenn ein Job in `needs` fehlschlägt. notify liefe nicht, es käme keine Discord-Nachricht. Mit `if: always()` läuft er trotzdem und meldet „failure“.
5. Warum `@v4` hinter jeder Action? → Die Version legt fest, welcher Code läuft. Ohne Angabe ist `uses` ungültig; mit einem beweglichen Ref (z. B. Branch) könnten Breaking Changes oder kompromittierter Code ungeprüft in den Workflow kommen. Am sichersten ist ein Commit-SHA.

## Experimente
### Aufgabe 1 – `/WeatherForecastXYZ`
App antwortet mit 404 → Health-Check schlägt nach 10 Versuchen (10 s Abstand) fehl → Job deploy rot, release übersprungen, notify meldet „failure“ (rote Discord-Nachricht). Das Deployment selbst war erfolgreich, nur der Pfad ist falsch.
### Aufgabe 2 – `if:` auskommentiert, Push auf main
- release läuft auch ohne Tag und schlägt beim Schritt „Release erstellen“ fehl, weil `github.ref` = `refs/heads/main` kein Tag ist (GitHub-Releases brauchen einen Tag). Genaue Fehlermeldung: _(aus dem Log eintragen)_
- ZIP heißt `weather-api-main.zip`, weil `github.ref_name` bei einem Branch-Push `main` ist.
- Mit `if:` wieder drin: release wird als „Skipped“ angezeigt (Bedingung falsch, kein Fehler).

## Workflow
Workflow-Datei: `.github/workflows/azure-webapps-dotnet-core.yml` (Jobs: build → deploy inkl. Smoke-Test → release (nur bei v*-Tags) → notify (immer)).

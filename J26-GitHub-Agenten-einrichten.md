Mit J26 startest du aus einem Jeeves-Verbesserungsvorschlag einen Planungs-, Umsetzungs- oder Review-Lauf. GitHub Actions führt die Modelle aus. Jeeves zeigt dir den Link zum Lauf.

| Zugang | Wo hinterlegen? | Wofür? |
| --- | --- | --- |
| OpenAI-API-Schlüssel | GitHub-Repository-Secret `OPENAI_API_KEY` | Codex mit GPT-6.2 Sol auf High für Planung und Review, auch vor der Umsetzung |
| Anthropic-API-Schlüssel | GitHub-Repository-Secret `ANTHROPIC_API_KEY` | Claude Sonnet 5.5 für die Umsetzung |
| GitHub Personal Access Token | Jeeves-Verbindung **GitHub-Agent auslösen**, Feld **Neues Geheimnis** | Workflow im Repository starten |

Die drei Werte gehören jeweils in das angegebene Geheimnisfeld. Im Wiki, in Issues und in der Repository-Konfiguration verwendest du nur die Namen der Secrets.

## 1. Voraussetzungen prüfen

1. Stelle eine Jeeves-Version mit [J26](https://github.com/gdsanger/Jeeves/pull/160) bereit. In **Verbindungen → Neue Verbindung** muss die Verbindungsart **GitHub-Agent auslösen** verfügbar sein.
2. Der Workflow **Jeeves development agent** muss unter **Actions** im Ziel-Repository sichtbar sein. Seine Datei `.github/workflows/jeeves-agent.yml` muss auf dem Default-Branch und auf `main` liegen. [Workflow auf main](https://github.com/gdsanger/Jeeves/blob/main/.github/workflows/jeeves-agent.yml)
3. Für den Test aus Jeeves brauchst du einen freigegebenen Verbesserungsvorschlag mit einem über Jeeves erstellten GitHub-Issue im Ziel-Repository. Ist das Issue noch nicht angelegt, nutze am freigegebenen Vorschlag **GitHub-Issue zur Freigabe vorbereiten** und bestätige anschließend die Freigabe. Die Issue-Verbindung ist in [ADR 0133](https://github.com/gdsanger/Jeeves/blob/main/docs/adr/0133-publish-approved-improvements-as-github-issues.md) beschrieben.

### Wenn die Liste der Verbesserungsvorschläge leer ist

1. Öffne unter **Weiterentwicklung → Gesammelte Funktionslücken** einen bestätigten Befund. Falls es dort noch keinen passenden Eintrag gibt, öffne einen Fall, Supportfall oder Vorgang mit einem konkreten Problem. Wähle **Fähigkeit prüfen** und beschreibe kurz, wo du nicht weitergekommen bist.
2. Wenn Jeeves eine **Mögliche Funktionslücke** findet und der Befund zum Fall passt, gib dem Eintrag einen Titel und klicke **Befund bestätigen und sammeln**. Öffne anschließend den gesammelten Befund.
3. Klicke **Verbesserungsvorschlag vorbereiten**. Damit erscheint der Entwurf in der Liste. Beschreibe das gewünschte Ergebnis, klicke **Für die Planung freigeben** und lege danach das GitHub-Issue wie oben beschrieben an. Eine separate Bewertung von Häufigkeit, Nutzen und Aufwand ist für diesen Ablauf optional.

## 2. OpenAI und Anthropic in GitHub Actions hinterlegen

1. Öffne in der OpenAI-Plattform **API keys**, wähle das gewünschte Projekt und erstelle mit **Create new secret key** einen Schlüssel. Das API-Projekt braucht Abrechnung oder Guthaben und Zugriff auf `gpt-6.2-sol`. [OpenAI-API-Schlüssel](https://platform.openai.com/api-keys) · [GPT-6.2 Sol](https://developers.openai.com/api/docs/models/gpt-6.2-sol)
2. Öffne in der Claude Console **API keys**, wähle den gewünschten Workspace und erstelle mit **Create key** einen Schlüssel. Der Workspace braucht API-Guthaben oder eine aktive API-Abrechnung und Zugriff auf Claude Sonnet 5.5. [Claude-API-Schlüssel](https://platform.claude.com/keys/api-keys)
3. Öffne im GitHub-Repository **Settings → Secrets and variables → Actions → Secrets**. Klicke **New repository secret**, trage als **Name** `OPENAI_API_KEY` und als **Secret** den OpenAI-Schlüssel ein. Speichere mit **Add secret**. [Actions-Secrets für Jeeves](https://github.com/gdsanger/Jeeves/settings/secrets/actions)
4. Wiederhole Schritt 3 mit `ANTHROPIC_API_KEY` und dem Claude-Schlüssel. Lege beide bei **Repository secrets** an. [GitHub-Anleitung für Repository-Secrets](https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/use-secrets#creating-secrets-for-a-repository)

## 3. GitHub-Token für Jeeves erstellen

1. Melde dich auf GitHub mit einem Konto mit Schreibzugriff auf das Ziel-Repository an. Die Codex-Action prüft die Schreibberechtigung des Kontos, das den Workflow ausgelöst hat. [Berechtigungsprüfung der Codex-Action](https://github.com/openai/codex-action#inputs)
2. Gehe in deinen persönlichen GitHub-Einstellungen zu **Developer settings → Personal access tokens → Fine-grained tokens → Generate new token**. Vergib einen erkennbaren Namen, zum Beispiel `Jeeves J26 Actions`, und wähle ein Ablaufdatum.
3. Wähle als **Resource owner** den Repository-Inhaber, bei Jeeves also `gdsanger`. Wähle unter **Repository access** den Eintrag **Only select repositories** und darin **Jeeves**.
4. Setze unter **Repository permissions** die Berechtigung **Actions** auf **Read and write**. GitHub ergänzt den erforderlichen Lesezugriff auf Metadaten. Weitere Berechtigungen braucht J26 für dieses Token nicht. Erzeuge das Token mit **Generate token** und kopiere den angezeigten Wert für Schritt 4. [GitHub-Anleitung für Fine-grained Tokens](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens#creating-a-fine-grained-personal-access-token)

## 4. Jeeves konfigurieren

1. Setze in der Umgebung deiner Jeeves-Instanz das Ziel-Repository. Wenn die Einstellung bereits für J24 gesetzt ist, verwende denselben Wert.

   ```dotenv
   JEEVES_IMPROVEMENT_GITHUB_REPO=gdsanger/Jeeves
   ```

   Beim dokumentierten Docker-Setup steht der Eintrag in `/etc/jeeves/jeeves.env`. Die Änderung greift beim nächsten Deployment oder wenn du Web und Worker wie in der Betriebsanleitung neu erstellst. [Jeeves-Betriebsanleitung](https://github.com/gdsanger/Jeeves/blob/main/docs/deployment.md#operation)

2. Öffne in Jeeves **Verbindungen → Neue Verbindung** und lege die Verbindung mit diesen Werten an.

   | Feld | Wert |
   | --- | --- |
   | Name | `GitHub Actions – Jeeves` |
   | Slug | `github-actions-jeeves` |
   | Art | **GitHub-Agent auslösen** |
   | Konfiguration | `{"repo": "gdsanger/Jeeves"}` |
   | Neues Geheimnis | Das GitHub-Token aus Schritt 3 |
   | Tägliches Schreiblimit | Eine positive Anzahl erlaubter Workflow-Starts pro Tag |
   | Aktiv | Aktivieren |

3. Speichere und öffne wieder **Verbindungen**. Klicke bei der neuen Verbindung auf **Werkzeuge abgleichen**.
4. Markiere unter **Werkzeuge einstufen** das Werkzeug `dispatch_agent`, wähle **Schreibend** und klicke **Ausgewählte einstufen**. Für das Ziel-Repository muss genau eine aktive Verbindung der Art **GitHub-Agent auslösen** vorhanden sein. Die bestehenden Verbindungen für GitHub-Lesezugriffe und die Issue-Erstellung haben eigene Aufgaben. [Technische Einrichtung in ADR 0135](https://github.com/gdsanger/Jeeves/blob/main/docs/adr/0135-start-improvement-agents-in-github-actions.md#adr-0135--start-improvement-agents-in-github-actions-one-approval-per-stage)

## 5. Einen Plan als ersten Test starten

1. Öffne in Jeeves **Weiterentwicklung** und den Verbesserungsvorschlag mit seinem verknüpften GitHub-Issue. Wähle für den Test ein Issue, dessen Inhalt für den Modelldienst geeignet ist.
2. Gehe zu **GitHub-Issue → Agenten in GitHub Actions**. Klicke bei **Plan erstellen** auf **Zur Freigabe vorbereiten**.
3. Prüfe in der Freigabe Repository, Rolle `plan` und Issue-Nummer. Klicke **Freigeben**.
4. Öffne anschließend den **Workflow-Lauf** am Verbesserungsvorschlag. Warte auf den Status **Success**. Lade unten auf der Laufseite unter **Artifacts** das Paket `jeeves-plan` herunter und öffne `codex.md`. Ein vorhandener Lauf-Link bestätigt den Start. Der GitHub-Status und das Artefakt bestätigen das Ergebnis.

Falls du gerade keinen passenden Fall hast, kannst du den Workflow und den OpenAI-Zugang separat testen. Öffne in GitHub **Actions → Jeeves development agent → Run workflow**, wähle `main`, setze `role` auf `plan`, trage unter `issue` die Nummer eines vorhandenen, für den Test geeigneten Issues im selben Repository ein und setze `pull` auf `0`. Bei diesem manuellen Test bleibt die Übergabe aus Jeeves noch zu prüfen. [Jeeves development agent](https://github.com/gdsanger/Jeeves/actions/workflows/jeeves-agent.yml)

## Umsetzung und Review

- **Umsetzen** erstellt im selben Lauf einen neuen Sol-Plan und gibt ihn zusammen mit dem Issue an Claude. Lade `jeeves-implement` herunter. `base-sha.txt` nennt den Stand für `implementation.patch`. Prüfe den Patch, wende ihn auf einem Arbeitsbranch an und öffne einen PR gegen `main`.
- Für **Review** trägst du den offenen PR beim Verbesserungsvorschlag unter **Pull Requests zur Umsetzung** ein und klickst **Pull Request zuordnen**. Sobald Jeeves den offenen PR eingelesen hat, bereitest du seine Review-Freigabe vor. Unter `jeeves-review` liegen `codex.md` und `revisions.txt` mit Basis- und Head-SHA.
- GitHub speichert die Artefakte sieben Tage. Du veröffentlichst und mergst den PR über den üblichen GitHub-Ablauf.

## Häufige Probleme

| Was siehst du? | Was prüfst du? |
| --- | --- |
| Der Abschnitt **Agenten in GitHub Actions** fehlt. | Die installierte Version enthält J26 und der Vorschlag zeigt ein aus Jeeves veröffentlichtes Issue. |
| Jeeves meldet eine fehlende freigegebene Actions-Verbindung. | Repository in der Umgebungsvariable und im Verbindungs-JSON abgleichen. Prüfen, ob genau eine aktive Actions-Verbindung ein Token hat und `dispatch_agent` **Schreibend** ist. |
| Jeeves meldet **Unklar**. | Zuerst unter **Actions → Jeeves development agent** nach einem passenden Lauf für Issue und Rolle suchen. Kontrolliere anschließend den Workflow auf `main` sowie Repository-Auswahl, Berechtigung und Ablaufdatum des GitHub-Tokens. |
| Ein Workflow-Lauf ist fehlgeschlagen. | Den ersten fehlgeschlagenen Schritt in GitHub Actions öffnen. Beim Modellschritt Secret-Name, API-Abrechnung und Modellzugriff prüfen. Beim Codex-Schritt auch den Schreibzugriff des GitHub-Kontos prüfen, das den Lauf ausgelöst hat. Bei einem bereits gestarteten Lauf kannst du den GitHub-Dialog **Re-run jobs** nutzen, wenn er angeboten wird. |
| Der PR erscheint nicht beim Review. | Prüfen, ob er in Jeeves zugeordnet, noch offen und gegen `main` im Issue-Repository gerichtet ist. Auf den nächsten GitHub-Abgleich warten, falls Jeeves den PR gerade erst aufgenommen hat. |

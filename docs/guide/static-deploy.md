<!--
  LIES FOLGENDEN ABSCHNITT, WENN DU EINE NEUE DEPLOYMENT-PLATFORM HINZUFÜGEN WILLST.

  Es steht dir frei, einen PR einzureichen, der einen neuen Abschnitt mit einem Link zu deiner Plattform hinzufügt.
  Ein Deployment-Guide deiner Plattform wird hinzugefügt, wenn er diese Kriterien erfüllt:

  1. Benutzer sollten ihre Seite kostenlos bereitstellen können.
  2. Kostenlose Angebote sollten die Website auf unbestimmte Zeit hosten und sind nicht zeitlich begrenzt.
     Das Angebot einer begrenzten Anzahl von Rechenressourcen oder der Anzahl von Websites im Austausch ist in Ordnung.
  3. Die verlinkten Anleitungen dürfen keine bösartigen Inhalte enthalten.
  4. Die Plattform muss seit mindestens einem Jahr in Betrieb sein. Bitte belege dies
     in deiner PR-Beschreibung.

  Das Vite-Team kann die Kriterien ändern und die aktuelle Liste von Zeit zu Zeit überprüfen.
  Wenn ein Abschnitt entfernt wird, werden wir die ursprünglichen PR-Autoren vorher anpingen.
-->

# Bereitstellen einer statischen Website

Die folgenden Anleitungen basieren auf einigen gemeinsamen Annahmen:

- Du verwendest den Standardausgabeort für den Build (`dist`). Dieser Ort [kann mit `build.outDir` geändert werden](/config/build-options.md#build-outdir), und du kannst die Anweisungen aus diesen Anleitungen in diesem Fall ableiten.
- Du verwendest npm. Du kannst äquivalente Befehle verwenden, um die Skripte auszuführen, wenn du Yarn oder andere Paketmanager verwendest.
- Vite ist als lokale Entwicklungsumgebungsabhängigkeit in deinem Projekt installiert, und du hast die folgenden npm-Skripte eingerichtet:

```json [package.json]
{
  "scripts": {
    "build": "vite build",
    "preview": "vite preview"
  }
}
```

Es ist wichtig zu beachten, dass `vite preview` für die lokale Vorschau des Builds gedacht ist und nicht als Produktionsserver gedacht ist.

:::tip HINWEIS
Diese Anleitungen bieten Anweisungen für die Bereitstellung einer statischen Vite-Website. Vite unterstützt auch Server-seitiges Rendern. SSR bezieht sich auf Front-End-Frameworks, die die gleiche Anwendung in Node.js ausführen, sie in HTML vorrendern und schließlich auf dem Client verarbeiten. Wirf einen Blick auf den [SSR-Leitfaden](./ssr), um mehr über dieses Feature zu erfahren. Wenn du andererseits eine Integration mit traditionellen serverseitigen Frameworks suchst, wirf stattdessen einen Blick auf den [Leitfaden zur Backend-Integration](./backend-integration).
:::

## Erstellen der Anwendung

Du kannst den Befehl `npm run build` ausführen, um die Anwendung zu erstellen.

```bash
$ npm run build
```

Standardmäßig wird die Build-Ausgabe in `dist` platziert. Du kannst diesen `dist`-Ordner auf einer deiner bevorzugten Plattformen bereitstellen.

## Lokales Testen der Anwendung

Sobald du die Anwendung erstellt hast, kannst du sie lokal testen, indem du den Befehl `npm run preview` ausführst.

```bash
$ npm run preview
```

Der Befehl `vite preview` startet einen lokalen statischen Webserver, der die Dateien aus `dist` unter `http://localhost:4173` bereitstellt. Dies ist eine einfache Möglichkeit, um zu überprüfen, ob der Produktionsbuild in deiner lokalen Umgebung in Ordnung aussieht.

Du kannst den Port des Servers konfigurieren, indem du die `--port`-Flagge als Argument übergibst.

```json [package.json]
{
  "scripts": {
    "preview": "vite preview --port 8080"
  }
}
```

Jetzt startet der `preview`-Befehl den Server unter `http://localhost:8080`.

## GitHub Pages

1. **Vite-Konfiguration aktualisieren**

   Setze die korrekte `base` in `vite.config.js`.

   Wenn du auf `https://<USERNAME>.github.io/` oder auf eine benutzerdefinierte Domain über GitHub Pages (z. B. `www.example.com`) bereitstellst, setze `base` auf `'/'`. Alternativ kannst du `base` aus der Konfiguration entfernen, da es auch standardmäßig auf `'/'` eingestellt ist.

   Wenn du auf `https://<USERNAME>.github.io/<REPO>/` deployst (z. B. dein Repository befindet sich unter `https://github.com/<USERNAME>/<REPO>`), dann setze `base` auf `'/<REPO>/'`.

2. **GitHub Pages aktivieren**

   Geh in deinem Repository zu **Settings → Pages**. Unter **Build and deployment**, öffne das **Source**-Dropdown und wähle **GitHub Actions**.

   GitHub stellt deine Seite nun mit Hilfe eines [Workflows](https://docs.github.com/en/actions/concepts/workflows-and-actions/workflows) von GitHub Actions bereit. Dies ist notwendig, da Vite einen Build-Schritt vor dem Deployment benötigt.

3. **Einen Workflow erstellen**

   Erstelle eine neue Datei in deinem Repository unter `.github/workflows/deploy.yml`. Du kannst auch auf **“create your own”** aus dem vorherigen Schritt klicken. Dadurch wird ein Einstiegsworkflow für dich erstellt.

   Hier ist ein Beispielworkflow, welcher Abhängigkeiten mit Hilfe von npm installiert, die Seite baut und bereitstellt, wenn du Änderungen in den `main`-Branch pushst:

   <<< ./static-deploy-github-pages.yaml#content [.github/workflows/deploy.yml]

## GitLab Pages und GitLab CI

1. Leg den richtigen `base` in `vite.config.js` fest.

   Wenn du auf `https://<BENUTZERNAME oder GRUPPE>.gitlab.io/` bereitstellst, kannst du `base` weglassen, da es standardmäßig auf `'/'` eingestellt ist.

   Wenn du auf `https://<BENUTZERNAME oder GRUPPE>.gitlab.io/<REPO>/` bereitstellst, z. B. wenn dein Repository unter `https://gitlab.com/<BENUTZERNAME>/<REPO>` zu finden ist, setze `base` auf `'/<REPO>/'`.

2. Erstelle eine Datei namens `.gitlab-ci.yml` im Stammverzeichnis deines Projekts mit dem folgenden Inhalt. Dadurch wird deine Website erstellt und bereitgestellt, sobald du Änderungen an deinem Inhalt vornimmst:

   ```yaml [.gitlab-ci.yml]
   image: node:lts
   pages:
     stage: deploy
     cache:
       key:
         files:
           - package-lock.json
         prefix: npm
       paths:
         - node_modules/
     script:
       - npm install
       - npm run build
       - cp -a dist/. public/
     artifacts:
       paths:
         - public
     rules:
       - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH
   ```

## Netlify

1. Installiere die [Netlify CLI](https://docs.netlify.com/api-and-cli-guides/cli-guides/get-started-with-cli/) mit `npm install -g netlify-cli`.
2. Erstelle eine neue Website mit `netlify init`.
3. Stell mit `netlify deploy` bereit.

Die Netlify-CLI wird dir eine URL bereitstellen, um eine Vorschau der Anwendung zu betrachten. Wenn du die Anwendung produktiv bereitstellen willst, kannst du die `prod`-Flag nutzen, indem du `netlify deploy --prod` ausführst.

### Netlify with Git

1. Pushe deinen Code in ein Git-Repository (GitHub, GitLab, BitBucket, Azure DevOps).
2. [Importiere das Projekt](https://app.netlify.com/start) in Netlify.
3. Wähle den Branch, das Ausgabeverzeichnis und setze bei Bedarf Umgebungsvariablen.
4. Klicke auf **Deploy**.
5. Deine Vite-App wird bereitgestellt!

Nachdem dein Projekt importiert und bereitgestellt wurde, erzeugen alle nachfolgenden Pushes auf andere Branches als den Produktionsbranch sowie Pull-Requests eine [Vorschau](https://docs.netlify.com/deploy/deploy-types/deploy-previews/) und alle Änderungen am Produktionsbranch (üblicherweise `main`), resultieren in einer [produktiven Bereitstellung](https://docs.netlify.com/deploy/deploy-overview/#definitions).

## Vercel

### Vercel CLI

1. Installiere die [Vercel CLI](https://vercel.com/cli) mit `npm i -g vercel` und führe `vercel` aus, um bereitzustellen.
2. Vercel erkennt, dass du Vite verwendest, und aktiviert die richtigen Einstellungen für deine Bereitstellung.
3. Deine Anwendung ist bereitgestellt! (z.B. [vite-vue-template.vercel.app](https://vite-vue-template.vercel.app/))

### Vercel für Git

1. Pushe deinen Code in dein Git-Repository (GitHub, GitLab, Bitbucket).
2. [Importiere dein Vite-Projekt](https://vercel.com/new) in Vercel.
3. Vercel erkennt, dass du Vite verwendest, und aktiviert die richtigen Einstellungen für deine Bereitstellung.
4. Deine Anwendung ist bereitgestellt! (z.B. `https://<PROJECTNAME>.vercel.app/`)

Nachdem dein Projekt importiert und bereitgestellt wurde, werden alle nachfolgenden Pushes auf Zweige [Preview-Bereitstellungen generieren](https://vercel.com/docs/deployments/environments#preview-environment-pre-production), und alle Änderungen am Produktionszweig (üblicherweise "main") führen zu einer [Produktionsbereitstellung](https://vercel.com/docs/deployments/environments#production-environment).

Erfahre mehr über die [Git-Integration von Vercel](https://vercel.com/docs/concepts/git).

## Cloudflare
### Cloudflare Workers

Das [Cloudflare-Vite-Plugin](https://developers.cloudflare.com/workers/vite-plugin/) stellt eine Integration für Cloudflare Workers bereit und nutzt die Environment API von Vite, um serverseitigen Code während der Entwicklung in der Cloudflare Workers-Laufzeitumgebung auszuführen.

Um Cloudflare Workers zu einem bereits existierenden Vite-Projekt hinzuzufügen, musst du das Plugin installieren und es in deiner Konfiguration hinzufügen:

```bash
$ npm install --save-dev @cloudflare/vite-plugin
```

```js [vite.config.js]
import { defineConfig } from 'vite'
import { cloudflare } from '@cloudflare/vite-plugin'

export default defineConfig({
  plugins: [cloudflare()],
})
```

```jsonc [wrangler.jsonc]
{
  "name": "my-vite-app",
}
```

Nachdem du `npm run build` ausgeführt hast, kannst du deine Anwendung mit `npx wrangler deploy` bereitstellen.

Du kannst auch einfach Backend-APIs zu deiner Vite-Anwendung hinzufügen, um sicher mit Cloudflare-Ressourcen zu kommunizieren. Dies läuft in der Workers-Laufzeitumgebung während der Entwicklung und wird neben dem Frontend bereitgestellt. Sieh dir für eine vollständige Anleitung das [Cloudflare-Vite-Plugin-Tutorial](https://developers.cloudflare.com/workers/vite-plugin/tutorial/) an.

### Cloudflare Pages

### Cloudflare Pages mit Git

Cloudflare Pages bietet dir einen Weg, deine Anwendung direkt bei Cloudflare bereitzustellen, ohne eine Wrangler-Datei pflegen zu müssen.

1. Pushe deinen Code in dein Git-Repository (GitHub, GitLab).
2. Melde dich im Cloudflare-Dashboard an und wähle dein Konto unter **Account-Startseite** > **Workers & Pages** aus.
3. Wähle **Neues Projekt erstellen** und die Option **Pages**, wähle dann Git aus.
4. Wähle das Git-Projekt aus, das du bereitstellen möchtest, und klicke auf **Einrichtung beginnen**.
5. Wähle je nach dem von dir ausgewählten Vite-Framework das entsprechende Framework-Preset in den Build-Einstellungen aus. Andernfalls kannst du die Befehle, die für den Build deines Projekts benötigt werden, und das erwartete Ausgabeverzeichnis angeben.
6. Dann speichern und bereitstellen!
7. Deine Anwendung ist bereitgestellt! (z.B. `https://<PROJECTNAME>.pages.dev/`)

Nachdem dein Projekt importiert und bereitgestellt wurde, generieren alle nachfolgenden Pushes auf Branches [Preview-Bereitstellungen](https://developers.cloudflare.com/pages/platform/preview-deployments/), es sei denn, sie wurden in deinen [Branch-Build-Steuerungen](https://developers.cloudflare.com/pages/platform/branch-build-controls/) ausgeschlossen. Alle Änderungen am Produktionszweig (üblicherweise "main") führen zu einer Produktionsbereitstellung.

Du kannst auch benutzerdefinierte Domänen hinzufügen und benutzerdefinierte Build-Einstellungen auf Pages verwalten. Erfahre mehr über [Cloudflare Pages Git-Integration](https://developers.cloudflare.com/pages/configuration/git-integration/).

## Google Firebase

1. Installiere [firebase-tools](https://www.npmjs.com/package/firebase-tools) mit `npm i -g firebase-tools`.

2. Erstelle die folgenden Dateien im Wurzelverzeichnis deines Projekts:

  ::: code-group

   ```json [firebase.json]
   {
     "hosting": {
       "public": "dist",
       "ignore": [],
       "rewrites": [
         {
           "source": "**",
           "destination": "/index.html"
         }
       ]
     }
   }
   ```

   ```js [.firebaserc]
   {
     "projects": {
       "default": "<YOUR_FIREBASE_ID>"
     }
   }
   ```

   :::

3. Nach dem Ausführen von `npm run build` kannst du mit dem Befehl `firebase deploy` bereitstellen.

## Surge

1. Installiere [Surge](https://www.npmjs.com/package/surge) mit `npm i -g surge`.

2. Führe `npm run build` aus.

3. Stell die Anwendung mit dem Befehl `surge dist` bereit.

Du kannst auch auf eine [benutzerdefinierte Domain](https://surge.sh/help/adding-a-custom-domain) bereitstellen, indem du `surge dist yourdomain.com` hinzufügst.

## Azure Static Web Apps

Du kannst deine Vite-Anwendung schnell mit dem Microsoft Azure [Static Web Apps](https://aka.ms/staticwebapps)-Dienst bereitstellen. Du benötigst:

- Ein Azure-Konto und einen Abonnement-Key. Du kannst hier ein [kostenloses Azure-Konto erstellen](https://azure.microsoft.com/free).
- Deinen App-Code, der in [GitHub](https://github.com) gepusht wird.
- Die [SWA-Erweiterung](https://marketplace.visualstudio.com/items?itemName=ms-azuretools.vscode-azurestaticwebapps) in [Visual Studio Code](https://code.visualstudio.com).

Installiere die Erweiterung in VS Code und navigiere zum Root-Verzeichnis deiner App. Öffne die Static Web Apps-Erweiterung, melde dich bei Azure an und klicke auf das '+'-Symbol, um eine neue Static Web App zu erstellen. Du wirst aufgefordert, anzugeben, welchen Abonnement-Key du verwenden möchtest.

Folge dem Assistenten, der von der Erweiterung gestartet wird, um deiner App einen Namen zu geben, ein Framework-Preset auszuwählen und das App-Root-Verzeichnis (normalerweise `/`) und den Build-Datei-Speicherort `/dist` festzulegen. Der Assistent wird ausgeführt und erstellt einen GitHub-Workflow in deinem Repository in einem `.github`-Ordner.

Die Aktion wird dazu verwendet, deine App bereitzustellen (verfolge ihren Fortschritt im Tab "Aktionen" deines Repositorys) und sobald sie erfolgreich abgeschlossen ist, kannst du deine App über die in der Fortschrittsansicht der Erweiterung angezeigte Adresse durch Klicken auf die Schaltfläche "Website durchsuchen" anzeigen.

## Render

Du kannst deine Vite-Anwendung als statische Website auf [Render](https://render.com/) bereitstellen.

1. Erstelle ein [Render-Konto](https://dashboard.render.com/register).

2. Klicke im [Dashboard](https://dashboard.render.com/) auf die Schaltfläche **Neu** und wähle **Statische Website** aus.

3. Verknüpfe dein GitHub/GitLab-Konto oder verwende ein öffentliches Repository.

4. Gib einen Projektnamen und einen Zweig an.
   - **Build Command**: `npm install && npm run build`
   - **Publish Directory**: `dist`

5. Klicke auf **Statische Website erstellen**. Deine App sollte unter `https://<PROJECTNAME>.onrender.com/` bereitgestellt sein.

Standardmäßig löst jede neue Änderung, die auf den angegebenen Zweig hochgeladen wird, automatisch eine neue Bereitstellung aus. [Auto-Deploy](https://render.com/docs/deploys#configuring-auto-deploys) kann in den Projekteinstellungen konfiguriert werden.

Du kannst auch eine [benutzerdefinierte Domäne](https://render.com/docs/custom-domains) zu deinem Projekt hinzufügen.

## Flightcontrol

Stell deine statische Website mit [Flightcontrol](https://www.flightcontrol.dev/?ref=docs-vite) bereit, indem du diese [Anweisungen](https://www.flightcontrol.dev/docs/reference/examples/vite?ref=docs-vite) befolgst.

## xmit Hosting statischer Websites

Stell deine statische Website mit [xmit](https://xmit.co) bereit, indem du diese [Anleitung](https://xmit.dev/guides/vite-quickstart/) befolgst.

## Zephyr Cloud

[Zephyr Cloud](https://zephyr-cloud.io) ist eine Bereitstellungsplattform, die sich direkt in deinen Build-Prozess integrieren lässt und eine globale Edge-Verteilung für Modulverbünde und andere Arten von Anwendungen bietet.

Zephyr verfolgt einen anderen Ansatz als andere Cloud-Anbieter. Es lässt sich direkt in den Vite-Build-Prozess integrieren, sodass jedes Mal, wenn du den Entwicklungsserver für deine Anwendung erstellst oder ausführst, dieser automatisch mit Zephyr Cloud bereitgestellt wird.

Befolge die Schritte im [Leitfaden für die Bereitstellung mit Vite](https://docs.zephyr-cloud.io/bundlers/vite), um zu starten.

## EdgeOne Pages

Stell deine statische Seite mit Hilfe von [EdgeOne Pages](https://edgeone.ai/products/pages) bereit, indem du diesen [Anweisungen](https://pages.edgeone.ai/document/vite) folgst.
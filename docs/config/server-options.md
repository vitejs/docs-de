# Server-Optionen

Sofern nicht anders angegeben, gelten die Optionen in diesem Abschnitt nur für `dev`.

## server.host

- **Typ:** `string | boolean`
- **Standard:** `'localhost'`

Geben Sie an, auf welchen IP-Adressen der Server lauschen soll.
Setzen Sie dies auf `0.0.0.0` oder `true`, um auf allen Adressen zu lauschen, einschließlich LAN- und öffentlichen Adressen.

Dies kann über die CLI mit `--host 0.0.0.0` oder `--host` festgelegt werden.

:::tip HINWEIS

Es gibt Fälle, in denen andere Server möglicherweise anstelle von Vite antworten.

Der erste Fall tritt auf, wenn `localhost` verwendet wird. Node.js' [`dns.setDefaultResultOrder`](https://nodejs.org/docs/latest-v24.x/api/dns.html#dnssetdefaultresultorderorder) beeinflusst, in welcher Reihenfolge DNS-aufgelöste Adressen sortiert werden, und Browser verwenden möglicherweise eine andere aufgelöste Adresse als die, auf die Vite hört. Vite gibt die aufgelöste Adresse aus, wenn sie sich unterscheidet.

Der zweite Fall tritt auf, wenn Platzhalterhosts (z. B. `0.0.0.0`) verwendet werden. Dies liegt daran, dass Server, die auf Nicht-Platzhalterhosts lauschen, Vorrang vor denen haben, die auf Platzhalterhosts lauschen.

:::

::: tip Zugriff auf den Server in WSL2 von Ihrem LAN aus

Wenn Sie Vite unter WSL2 ausführen, reicht es nicht aus, `host: true` festzulegen, um auf den Server von Ihrem LAN aus zuzugreifen.
Weitere Informationen finden Sie im [WSL-Dokument](https://learn.microsoft.com/en-us/windows/wsl/networking#accessing-a-wsl-2-distribution-from-your-local-area-network-lan).

:::

## server.allowedHosts

- **Typ:** `string[] | true`
- **Standard:** `[]`

Die Hostnamen, auf die Vite reagieren darf.
`localhost` und Domänen unter `.localhost` und alle IP-Adressen sind standardmäßig erlaubt.
Bei der Nutzung von HTTPS wird diese Prüfung übersprungen.

Wenn eine Zeichenkette mit `.` startet, wird der Hostname ohne den `.` zugelassen und alle Subdomänen unter dem Hostnamen. Zum Beispiel `.example.com` erteilt eine Erlaubnis für `example.com`, `foo.example.com` und `foo.bar.example.com`. Wenn der Wert auf `true` gesetzt wird, ist es dem Server gestattet, auf Anfragen beliebiger Hosts zu reagieren.

::: details Welche Hosts können bedenkenlos hinzugefügt werden?

Hosts, bei denen Sie die Kontrolle darüber haben, zu welchen IP-Adressen sie aufgelöst werden, können Sie bedenkenlos zur Liste der zugelassenen Hosts hinzufügen.

Zum Beispiel, wenn Sie die Domäne `vite.dev` besiten, können Sie `vite.dev` und `.vite.dev` zur Liste hinzufügen. Falls Sie Domäne nicht besitzen und dem Besitzer der Domäne nicht vertrauen können, sollten Sie diese nicht hinzufügen.

Besonders Top-Level-Domains wie `.com` sollten niemals zur Liste hinzugefügt werden. Der Grund dafür ist, dass jedermann eine Domäne wie `example.com` kaufen könnte und kontrollieren könnte, zu welcher IP-Adresse sie aufgelöst wird.

:::

::: danger

Das Setzen des Wertes `server.allowedHosts` auf `true` erlaubt jeder Webseite Anfragen an den Entwicklungs-Server mit Hilfe von DNS-Rebinding-Angriffen zu senden und den Quellcode und Inhalt Ihrer Webseite herunterzuladen. Wir empfehlen immer eine explizite Liste von zulässigen Hosts zu verwenden. Siehe [GHSA-vg6x-rcgg-rjx6](https://github.com/vitejs/vite/security/advisories/GHSA-vg6x-rcgg-rjx6) für mehr Details.

:::

::: details Konfiguration via Umgebungsvariable
Sie können die Umgebungsvariable `__VITE_ADDITIONAL_SERVER_ALLOWED_HOSTS` setzen, um zusätzliche berechtigte Hosts hinzuzufügen. Trennen Sie mehrere Hosts durch Kommas (z. B. `host1.example.com,host2.example.com`).
:::

## server.port

- **Typ:** `number`
- **Standard:** `5173`

Geben Sie den Serverport an. Beachten Sie, dass Vite automatisch den nächsten verfügbaren Port ausprobiert, wenn der Port bereits verwendet wird. Daher ist dies möglicherweise nicht der tatsächliche Port, auf den der Server hört.

## server.strictPort

- **Typ:** `boolean`

Legen Sie fest, dass der Server bei Verwendung des Ports bereits in Verwendung ist, anstatt automatisch den nächsten verfügbaren Port auszuprobieren.

## server.https

- **Typ:** `https.ServerOptions`

Aktivieren Sie TLS + HTTP/2. Der Wert ist ein [Option-Objekt](https://nodejs.org/api/https.html#https_https_createserver_options_requestlistener), dass an `https.createServer()` weitergegeben wird.

Ein gültiges Zertifikat ist erforderlich. Für eine grundlegende Einrichtung können Sie [@vitejs/plugin-basic-ssl](https://github.com/vitejs/vite-plugin-basic-ssl) zu den Projekt-Plugins hinzufügen, das automatisch ein selbstsigniertes Zertifikat erstellt und zwischenspeichert. Wir empfehlen jedoch, eigene Zertifikate zu erstellen.

## server.open

- **Typ:** `boolean | string`

Öffnen Sie die App automatisch im Browser beim Start des Servers. Wenn der Wert eine Zeichenfolge ist, wird er als Pfadname der URL verwendet. Wenn Sie den Server in einem bestimmten Browser öffnen möchten, den Sie mögen, können Sie die Umgebungsvariable `process.env.BROWSER` festlegen (z. B. `firefox`). Sie können auch `process.env.BROWSER_ARGS` festlegen, um zusätzliche Argumente zu übergeben (z. B. `--incognito`).

`BROWSER` und `BROWSER_ARGS` sind auch spezielle Umgebungsvariablen, die in der `.env`-Datei festgelegt werden können, um sie zu konfigurieren. Weitere Details finden Sie in [dem `open`-Paket](https://github.com/sindresorhus/open#app).

**Beispiel:**

```js
export default defineConfig({
  server: {
    open: '/docs/index.html',
  },
})
```

## server.proxy

- **Typ:** `Record<string, string | ProxyOptions>`

Konfigurieren Sie benutzerdefinierte Proxyregeln für den Entwicklungsserver. Erwartet ein Objekt mit `{ Schlüssel: Optionen }`-Paaren. Alle Anfragen, die mit diesem Schlüssel beginnen, werden an das angegebene Ziel weitergeleitet. Wenn der Schlüssel mit `^` beginnt, wird er als `RegExp` interpretiert. Die Option `configure` kann verwendet werden, um auf die Proxyinstanz zuzugreifen. Wenn eine Anfrage mit den konfigurierten Proxy-Regeln übereinstimmt, wird diese nicht von Vite transformiert.

Beachten Sie, dass bei Verwendung von nicht relativem [`base`](/config/shared-options.md#base) jeder Schlüssel mit diesem `base` vorangestellt werden muss.

Erweitert [`http-proxy-3`](https://github.com/sagemathinc/http-proxy-3#options). Weitere Optionen finden Sie [hier](https://github.com/vitejs/vite/blob/main/packages/vite/src/node/server/middlewares/proxy.ts#L13).

In einigen Fällen möchten Sie möglicherweise auch den zugrunde liegenden Entwicklungsserver konfigurieren (z. B. um benutzerdefinierte Middlewares zur internen [connect](https://github.com/senchalabs/connect)-App hinzuzufügen). Um dies zu tun, müssen Sie Ihr eigenes [Plugin](/guide/using-plugins.html) schreiben und die Funktion [configureServer](/guide/api-plugin.html#configureserver) verwenden.

**Beispiel:**

```js
export default defineConfig({
  server: {
    proxy: {
      // string shorthand:
      // http://localhost:5173/foo
      //   -> http://localhost:4567/foo
      '/foo': 'http://localhost:4567',
      // with options:
      // http://localhost:5173/api/bar
      //   -> http://jsonplaceholder.typicode.com/bar
      '/api': {
        target: 'http://jsonplaceholder.typicode.com',
        changeOrigin: true,
        rewrite: (path) => path.replace(/^\/api/, ''),
      },
      // with RegExp:
      // http://localhost:5173/fallback/
      //   -> http://jsonplaceholder.typicode.com/
      '^/fallback/.*': {
        target: 'http://jsonplaceholder.typicode.com',
        changeOrigin: true,
        rewrite: (path) => path.replace(/^\/fallback/, ''),
      },
      // Verwendung der Proxyinstanz
      '/api': {
        target: 'http://jsonplaceholder.typicode.com',
        changeOrigin: true,
        configure: (proxy, options) => {
          // proxy wird eine Instanz von 'http-proxy-3' sein
        },
      },
      // Proxying websockets or socket.io:
      // ws://localhost:5173/socket.io
      //   -> ws://localhost:5174/socket.io
      // Verwenden Sie die Option `rewriteWsOrigin` mit Vorsicht, da es den Proxy für CSRF-Angriffe anfällig machen kann.
      '/socket.io': {
        target: 'ws://localhost:5174',
        ws: true,
        rewriteOrigin: true,
      },
    },
  },
})
```

::: warning Origin-Prüfung für WebSockets

Vite prüft den Origin von WebSocket-Anfragen vor dem Weiterleiten nicht. Es wird erwartet, dass das Proxy-Ziel den `Origin`-Header prüft oder andere Prüfungen vornimmt. Beachten Sie, dass die Option `rewriteWsOrigin` den Origin auf den Ziel-Origin umschreibt, wodurch die Origin-Prüfung umgangen wird.

:::

## server.cors

- **Typ:** `boolean | CorsOptions`
- **Standard:** `{ origin: /^https?:\/\/(?:(?:[^:]+\.)?localhost|127\.0\.0\.1|\[::1\])(?::\d+)?$/ }` (erlaubt localhost, `127.0.0.1` und `::1`)

Konfigurieren Sie CORS für den Entwicklungsserver. Übergeben Sie ein [Optionsobjekt](https://github.com/expressjs/cors#configuration-options), um das Verhalten fein abzustimmen, oder `false`, um es zu deaktivieren.

::: danger

Das Setzen des Wertes `server.allowedHosts` auf `true` erlaubt jeder Webseite Anfragen an den Entwicklungs-Server zu senden und den Quellcode und Inhalt herunterzuladen. Wir empfehlen immer eine explizite Liste von zulässigen Ursprüngen zu verwenden.

:::

## server.headers

- **Typ:** `OutgoingHttpHeaders`

Legen Sie die Serverantwortheader fest.

## server.hmr

- **Typ:** `boolean | { overlay?: boolean }`

Deaktivieren oder konfigurieren Sie das HMR-Verhalten.

Setzen Sie `server.hmr.overlay` auf `false`, um das Serverfehler-Overlay zu deaktivieren.

::: warning Veraltete Optionen

Die WebSocket-bezogenen Optionen (`protocol`, `host`, `port`, `path`, `clientPort`, `timeout`, `server`) sind veraltet. Verwenden Sie stattdessen [`server.ws`](#server-ws). Diese Optionen werden automatisch synchronisiert, sodass bestehende Konfigurationen weiterhin funktionieren.

:::

## server.ws

- **Typ:** `false | { protocol?: string, host?: string, port?: number, path?: string, timeout?: number, clientPort?: number, server?: Server }`

Konfiguriert die Optionen der WebSocket-Verbindung. Setzen Sie den Wert auf `false`, um die WebSocket-Verbindung vollständig zu deaktivieren.

- `protocol` – WebSocket-Protokoll (`ws` oder `wss`)
- `host` – Host des WebSocket-Servers
- `port` – Port des WebSocket-Servers
- `path` – WebSocket-Pfad
- `clientPort` – Überschreibt den Port nur auf der Clientseite, sodass Sie das WebSocket auf einem anderen Port bereitstellen können als dem, auf dem der Clientcode danach sucht
- `timeout` – Verbindungs-Timeout in Millisekunden (Standard: 30000)
- `server` – Verwendet einen eigenen HTTP-Server für WebSocket-Verbindungen

Wenn `server.ws.server` definiert ist, verarbeitet Vite die WebSocket-Verbindungsanfragen über den bereitgestellten Server. Wenn sich Vite nicht im Middleware-Modus befindet, versucht Vite, WebSocket-Verbindungsanfragen über den vorhandenen Server zu verarbeiten. Dies kann hilfreich sein, wenn Sie selbstsignierte Zertifikate verwenden oder Vite über ein Netzwerk auf einem einzelnen Port verfügbar machen möchten.

```js
export default defineConfig({
  server: {
    ws: {
      protocol: 'wss',
      host: 'localhost',
      port: 3001,
    },
  },
})
```

Schauen Sie sich [`vite-setup-catalogue`](https://github.com/sapphi-red/vite-setup-catalogue) für einige Beispiele an.

:::tip HINWEIS

Mit der Standardkonfiguration wird erwartet, dass Reverse-Proxys vor Vite WebSocket-Proxying unterstützen. Wenn der Vite HMR-Client keine Verbindung zum WebSocket herstellen kann, fällt der Client auf die direkte Verbindung zum Vite HMR-Server zurück und umgeht die Reverse-Proxys:

```
Direkter WebSocket-Verbindungsrückfall. Weitere Informationen finden Sie unter https://vite.dev/config/server-options.html#server-ws, um den vorherigen Verbindungsfehler zu entfernen.
```

Der Fehler, der im Browser angezeigt wird, wenn der Rückfall erfolgt, kann ignoriert werden. Um den Fehler zu vermeiden, indem Sie die Reverse-Proxys direkt umgehen, können Sie entweder:

- Konfigurieren Sie den Reverse-Proxy so, dass er auch WebSocket proxyt
- Setzen Sie [`server.strictPort = true`](#server-strictport) und legen Sie `server.ws.clientPort` auf denselben Wert wie `server.port`
- Legen Sie `server.ws.port` auf einen anderen Wert als [`server.port`](#server-port)

:::

## server.forwardConsole

- **Typ:** `boolean | { unhandledErrors?: boolean, logLevels?: ('error' | 'warn' | 'info' | 'log' | 'debug')[] }`
- **Standard:** automatisch (`true`, wenn ein KI-Entwicklungsagent mit Hilfe von [`std-env`](https://www.npmjs.com/package/std-env) erkannt wird, ansonsten `false`)

Weiterleitung von Events in der Browser-Laufzeitumgebung zur Vite-Server-Konsole während der Entwicklung.

- `true` aktiviert die Weiterleitung für unbehandelte Fehler und `console.error` / `console.warn` Logmeldungen.
- `unhandledErrors` steuert die Weiterleitung von nicht abgefangenen Ausnahmen und nicht behandelten Promise-Ablehnungen.
- `logLevels` kontrolliert, welche `console.*`-Aufrufe weitergeleitet werden.

Zum Beispiel:

```js
export default defineConfig({
  server: {
    forwardConsole: {
      unhandledErrors: true,
      logLevels: ['warn', 'error'],
    },
  },
})
```

Wenn unbehandelte Fehler weitergeleitet werden, werden diese mit erweiterter Formatierung im Terminal des Servers aufgezeichnet. Zum Beispiel:

```log
1:18:38 AM [vite] (client) [Unhandled error] Error: this is test error
 > testError src/main.ts:20:8
     18|
     19| function testError() {
     20|   throw new Error('this is test error')
       |        ^
     21| }
     22|
 > HTMLButtonElement.<anonymous> src/main.ts:6:2
```

## server.warmup

- **Typ:** `{ clientFiles?: string[], ssrFiles?: string[] }`
- **Verwandt:** [Aufwärmen häufig verwendeter Dateien](/guide/performance.html#warm-up-frequently-used-files)

Aufwärmen der zu transformierenden Dateien und Zwischenspeichern der Ergebnisse im Voraus. Dies verbessert das anfängliche Laden der Seite bei Serverstarts und verhindert Transformations-Wasserfälle.

`clientFiles` sind Dateien, die nur im Client verwendet werden, während `ssrFiles` Dateien sind, die nur in SSR verwendet werden. Sie akzeptieren ein Array von Dateipfaden oder [`tinyglobby`-Mustern](https://superchupu.dev/tinyglobby/comparison) Mustern relativ zum `root`.

Stellen Sie sicher, dass Sie nur Dateien hinzufügen, die häufig verwendet werden, um den Vite Dev Server beim Start nicht zu überlasten.

```js
export default defineConfig({
  server: {
    warmup: {
      clientFiles: ['./src/components/*.vue', './src/utils/big-utils.js'],
      ssrFiles: ['./src/server/modules/*.js'],
    },
  },
})
```

## server.watch

- **Typ:** `object | null`

Dateisystem-Überwachungsoptionen, die an [chokidar](https://github.com/paulmillr/chokidar/tree/3.6.0#api) weitergegeben werden sollen.

Wenn der Bundled-Dev-Modus aktiviert ist, werden zusätzlich [Rolldown-Watch-Optionen](https://rolldown.rs/reference/InputOptions.watch) (zum Beispiel `watcher.usePolling`, `watcher.pollInterval`, `watcher.useDebounce`, `watcher.debounceDuration`, `include`, `exclude`) akzeptiert. Die reinen chokidar-Optionen werden weiterhin vom chokidar-Watcher verwendet, der nach wie vor Dateien außerhalb des Modulgraphen überwacht, etwa Abhängigkeiten der Konfigurationsdatei und Env-Dateien.

Der Vite Server Watcher überwacht das `root` und überspringt standardmäßig die Verzeichnisse `.git/`, `node_modules/`, `test-results/`, Vites `cacheDir` und Vites `build.outDir`. Wenn eine überwachte Datei aktualisiert wird, wendet Vite HMR an und aktualisiert nur bei Bedarf die Seite.

Wenn auf `null` gesetzt, werden keine Dateien überwacht. [`server.watcher`](/guide/api-javascript.html#vitedevserver) stellt einen kompatiblen Ereignis-Emitter bereit, aber der Aufruf von `add` oder `unwatch` hat keine Wirkung.

::: warning Überwachen von Dateien in `node_modules`
Es ist derzeit nicht möglich, Dateien und Pakete in `node_modules` zu überwachen. Für weitere Fortschritte und Umwege hierzu können Sie [issue #8619](https://github.com/vitejs/vite/issues/8619) verfolgen.
:::

::: warning Verwendung von Vite unter Windows Subsystem for Linux (WSL) 2
Wenn Sie Vite unter WSL2 ausführen, funktioniert das Dateisystem-Watching nicht, wenn eine Datei von Windows-Anwendungen (nicht WSL2-Prozess) bearbeitet wird. Dies liegt an [einer WSL2-Beschränkung](https://github.com/microsoft/WSL/issues/4739). Dies gilt auch für die Verwendung von Docker mit einem WSL2-Backend.

Um das Problem zu beheben, können Sie Folgendes tun:

- **Empfohlen**: Verwenden Sie WSL2-Anwendungen, um Ihre Dateien zu bearbeiten.
  - Es wird außerdem empfohlen, den Projektordner außerhalb des Windows-Dateisystems zu verschieben. Der Zugriff auf das Windows-Dateisystem von WSL2 aus ist langsam. Durch Entfernen dieses Overheads wird die Leistung verbessert.
- Setzen Sie `{ usePolling: true }`.
  - Beachten Sie, dass [`usePolling` zu einer hohen CPU-Auslastung führt](https://github.com/paulmillr/chokidar/tree/3.6.0#performance).

:::

## server.middlewareMode

- **Typ:** `boolean | { server: http.Server }`
- **Standard:** `false`

Erstellen Sie den Vite-Server im Middleware-Modus.

Wenn ein [Proxy](./server-options#server-proxy) für WebSocket eingerichtet ist, sollte `server` angegeben werden, damit der Proxy korrekt gebunden wird.

- **Verwandte Themen:** [appType](./shared-options#apptype), [SSR - Einrichten des Entwicklungsservers](/guide/ssr#setting-up-the-dev-server)

- **Beispiel:**

```js
import express from 'express'
import { createServer as createViteServer } from 'vite'

async function createServer() {
  const app = express()

  // Erstellen Sie den Vite-Server im Middleware-Modus
  const vite = await createViteServer({
    server: { middlewareMode: true },
    // don't include Vite's default HTML handling middlewares
    appType: 'custom',
  })
  // Verwenden Sie Vites Connect-Instanz als Middleware
  app.use(vite.middlewares)

  app.use('*', async (req, res) => {
    // Since `appType` is `'custom'`, should serve response here.
    // Note: if `appType` is `'spa'` or `'mpa'`, Vite includes middlewares
    // to handle HTML requests and 404s so user middlewares should be added
    // before Vite's middlewares to take effect instead
  })
}

createServer()
```

## server.fs.strict

- **Typ:** `boolean | 'extended'`
- **Standard:** `true` (standardmäßig aktiviert seit Vite 2.7)

Beschränken Sie das Servieren von Dateien außerhalb von [`server.fs.allow`](#server-fs-allow), das standardmäßig das Stammverzeichnis des Arbeitsbereichs ist.

Setzen Sie den Wert auf `'extended'`, um die Zugriffsprüfungen auch auf Module anzuwenden, die von Plugins per `load` geladen werden – ausgenommen IDs, die mit `\0` beginnen.

## server.fs.allow

- **Typ:** `string[]`

Beschränken Sie, welche Dateien der Dev-Server servieren kann, sowohl unterhalb des Projektstammverzeichnisses als auch über `/@fs/`. Wenn `server.fs.strict` auf `true` oder `'extended'` gesetzt ist, führt der Zugriff auf Dateien außerhalb dieser Verzeichnisliste, die nicht von einer erlaubten Datei importiert werden, zu einem 403-Fehler.

Sowohl Verzeichnisse als auch Dateien können angegeben werden.

Vite sucht nach dem Stammverzeichnis des potenziellen Arbeitsbereichs und verwendet es als Standardwert. Ein gültiger Arbeitsbereich erfüllt die folgenden Bedingungen, andernfalls wird auf das [Projektstammverzeichnis](/guide/#index-html-and-project-root) zurückgegriffen.

- enthält das Feld `workspaces` in `package.json`
- enthält eine der folgenden Dateien
  - `lerna.json`
  - `pnpm-workspace.yaml`

Akzeptiert einen Pfad, um das benutzerdefinierte Arbeitsverzeichnis anzugeben. Dies kann ein absoluter Pfad oder ein Pfad relativ zum [Projektstammverzeichnis](/guide/#index-html-and-project-root) sein. Zum Beispiel:

```js
export default defineConfig({
  server: {
    fs: {
      // Erlaube das Servieren von Dateien vom Stammverzeichnis des Projekts bis zu einer Ebene höher
      allow: ['..'],
    },
  },
})
```

Wenn `server.fs.allow` angegeben ist, wird die automatische Suche nach dem Arbeitsbereichsstamm deaktiviert. Um das ursprüngliche Verhalten zu erweitern, wird ein Dienstprogramm `searchForWorkspaceRoot` zur Verfügung gestellt:

```js
import { defineConfig, searchForWorkspaceRoot } from 'vite'

export default defineConfig({
  server: {
    fs: {
      allow: [
        // Suchen Sie nach dem Arbeitsbereichsstamm
        searchForWorkspaceRoot(process.cwd()),
        // Ihre benutzerdefinierten Regeln
        '/path/to/custom/allow_directory',
        '/path/to/custom/allow_file.demo',
      ],
    },
  },
})
```

## server.fs.deny

- **Typ:** `string[]`
- **Standard:** `['.env', '.env.*', '*.{crt,pem,key,p12,pfx,cer,der}', '.npmrc', '.yarnrc.yml', '**/.git/**']`

Blockier-Liste für sensible Dateien, deren Bereitstellung durch den Vite-Entwicklungsserver eingeschränkt ist. Diese hat eine höhere Priorität als [`server.fs.allow`](#server-fs-allow). [Picomatch-Muster](https://github.com/micromatch/picomatch#globbing-features) werden unterstützt.

Das Setzen dieser Option ersetzt die Standardliste vollständig. Nehmen Sie alle Standardmuster, die Sie beibehalten möchten, in Ihre eigene Liste auf.

::: tip HINWEIS

Diese Blockliste wird nicht auf [das `public`-Verzeichnis](/guide/assets.md#the-public-directory) angewendet. Alle Dateien in dem `public`-Verzeichnis werden ohne Filterung bereitgestellt, da sie beim Build direkt in das Ausgabeverzeichnis kopiert werden.

:::

::: tip HINWEIS

Der Deny-Filter wird auf die Modul-ID sowie auf die ID ohne Query-Parameter angewendet. Da ein Plugin in seinem `load`-Hook beliebige Dateien lesen kann (einschließlich der Auflösung von Symlinks auf gesperrte Pfade), kann Vite nicht garantieren, dass eine gesperrte Datei nicht über einen alternativen Pfad erreichbar ist. Falls es einen alternativen Pfad gibt, nehmen Sie ihn ebenfalls in die Deny-Liste auf.

:::


## server.origin

- **Typ:** `string`

Definiert den Ursprung der generierten Asset-URLs während der Entwicklung.

```js
export default defineConfig({
  server: {
    origin: 'http://127.0.0.1:8080',
  },
})
```

## server.sourcemapIgnoreList

- **Typ:** `false | (sourcePath: string, sourcemapPath: string) => boolean`
- **Standard:** `(sourcePath) => /(?:^|[\\/])node_modules(?:[\\/]|$)/.test(sourcePath)`

Gibt an, ob Quelldateien in der Server-Sourcemap ignoriert werden sollen, die verwendet wird, um die [`x_google_ignoreList`-Source-Map-Erweiterung](https://developer.chrome.com/blog/devtools-better-angular-debugging/#the-x_google_ignorelist-source-map-extension) zu füllen.

`server.sourcemapIgnoreList` entspricht [`build.rolldownOptions.output.sourcemapIgnoreList`](https://rolldown.rs/reference/OutputOptions.sourcemapIgnoreList) für den Entwicklungsserver. Ein Unterschied zwischen den beiden Konfigurationsoptionen besteht darin, dass die Rolldown-Funktion für `sourcePath` einen relativen Pfad aufruft, während `server.sourcemapIgnoreList` mit einem absoluten Pfad aufgerufen wird. Während der Entwicklung haben die meisten Module die Karte und die Quelle im selben Verzeichnis, sodass der relative Pfad für `sourcePath` der Dateiname selbst ist. In diesen Fällen erleichtern absolute Pfade ihre Verwendung.

Standardmäßig werden alle Pfade ausgeschlossen, die `node_modules` als Pfadsegment enthalten. Sie können `false` übergeben, um dieses Verhalten zu deaktivieren, oder, um die volle Kontrolle zu haben, eine Funktion, die den Quellpfad und den Sourcemap-Pfad akzeptiert und zurückgibt, ob der Quellpfad ignoriert werden soll.

```js
export default defineConfig({
  server: {
    // Dies ist der Standardwert und fügt alle Dateien, die node_modules
    // als Pfadsegment enthalten, zur Ignorierungsliste hinzu.
    sourcemapIgnoreList(sourcePath, sourcemapPath) {
      return /(?:^|[\\/])node_modules(?:[\\/]|$)/.test(sourcePath)
    }
  }
};
```

:::tip HINWEIS
[`server.sourcemapIgnoreList`](#server-sourcemapignorelist) und [`build.rolldownOptions.output.sourcemapIgnoreList`](https://rolldown.rs/reference/OutputOptions.sourcemapIgnoreList) müssen unabhängig voneinander festgelegt werden. `server.sourcemapIgnoreList` ist eine serverseitige Konfiguration und erhält ihren Standardwert nicht aus den definierten Rolldown-Optionen.
:::

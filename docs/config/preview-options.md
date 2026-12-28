# Vorschau-Optionen

Sofern nicht anders angegeben, werden die Optionen in diesem Abschnitt nur auf die Preview angewendet.

## preview.host

- **Typ:** `string | boolean`
- **Standard:** [`server.host`](./server-options#server-host)

Gib an, auf welchen IP-Adressen der Server lauschen soll.
Setze dies auf `0.0.0.0` oder `true`, um auf allen Adressen zu lauschen, einschließlich LAN- und öffentlicher Adressen.

Dies kann über die Befehlszeile mit `--host 0.0.0.0` oder `--host` festgelegt werden.

:::tip HINWEIS

Es gibt Fälle, in denen andere Server anstelle von Vite antworten könnten.
Weitere Details findest du unter [`server.host`](./server-options#server-host).

:::

## preview.allowedHosts

- **Typ:** `string[] | true`
- **Standard:** [`server.allowedHosts`](./server-options#server-allowedhosts)

Beschreibt die Hostnamen, auf die Vite reagieren darf.

Siehe [`server.allowedHosts`](./server-options#server-allowedhosts) für mehr Details.

## preview.port

- **Typ:** `number`
- **Standard:** `4173`

Leg den Serverport fest. Beachte, dass Vite automatisch den nächsten verfügbaren Port versucht, wenn der Port bereits verwendet wird. Daher muss dies nicht unbedingt der tatsächliche Port sein, auf dem der Server lauscht.

**Beispiel:**

```js
export default defineConfig({
  server: {
    port: 3030
  },
  preview: {
    port: 8080
  }
})
```

## preview.strictPort

- **Typ:** `boolean`
- **Standard:** [`server.strictPort`](./server-options#server-strictport)

Setze dies auf `true`, um den Vorgang zu beenden, wenn der Port bereits verwendet wird, anstatt automatisch den nächsten verfügbaren Port zu versuchen.

## preview.https

- **Typ:** `https.ServerOptions`
- **Standard:** [`server.https`](./server-options#server-https)

Aktiviere TLS + HTTP/2.

Siehe [`server.https`](./server-options#server-https) für mehr Details.

## preview.open

- **Typ:** `boolean | string`
- **Standard:** [`server.open`](./server-options#server-open)

Öffne die App automatisch im Browser beim Start des Servers. Wenn der Wert ein `string` ist, wird er als Pfadname der URL verwendet. Wenn du den Server in einem bestimmten Browser öffnen möchtest, kannst du die Umgebungsvariable `process.env.BROWSER` setzen (z.B. `firefox`). Du kannst auch `process.env.BROWSER_ARGS` setzen, um zusätzliche Argumente zu übergeben (z.B. `--incognito`).

`BROWSER` und `BROWSER_ARGS` sind auch spezielle Umgebungsvariablen, die du in der `.env`-Datei konfigurieren kannst. Weitere Details findest du in [dem `open`-Paket](https://github.com/sindresorhus/open#app).

## preview.proxy

- **Typ:** `Record<string, string | ProxyOptions>`
- **Standard:** [`server.proxy`](./server-options#server-proxy)

Konfiguriere benutzerdefinierte Proxyregeln für den Vorschau-Server. Erwartet ein Objekt von `{ Schlüssel: Optionen }`-Paaren. Wenn der Schlüssel mit `^` beginnt, wird er als `RegExp` interpretiert. Die `configure`-Option kann verwendet werden, um auf die Proxyinstanz zuzugreifen.

Verwendet [`http-proxy-3`](https://github.com/sagemathinc/http-proxy-3). Vollständige Optionen [hier](https://github.com/sagemathinc/http-proxy-3#options).

## preview.cors

- **Typ:** `boolean | CorsOptions`
- **Standard:** [`server.cors`](./server-options#server-cors)

Konfiguriere CORS für den Vorschau-Server.

Siehe [`server.cors`](./server-options#server-cors) für mehr Details.

## preview.headers

- **Typ:** `OutgoingHttpHeaders`
- **Standard:** [`server.headers`](./server-options#server-headers)

Leg Serverantwort-Header fest.

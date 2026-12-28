---
title: Vite 8.4 is out!
author:
  name: The Vite Team
date: 2026-11-26
sidebar: false
head:
  - - meta
    - property: og:type
      content: website
  - - meta
    - property: og:title
      content: Announcing Vite 8.4
  - - meta
    - property: og:image
      content: https://vite.dev/og-image-announcing-vite8-4.webp
  - - meta
    - property: og:url
      content: https://vite.dev/blog/announcing-vite8-4
  - - meta
    - property: og:description
      content: Vite 8.4 Release Announcement

  - - meta
    - name: twitter:card
      content: summary_large_image
---

# Vite 8.4 ist da!

_26. November 2026_

![Titelbild zur Ankündigung von Vite 8.4](/og-image-announcing-vite8-4.webp)

Schnelllinks:

- [Dokumentation](/)
- Übersetzungen: [简体中文](https://cn.vite.dev/), [日本語](https://ja.vite.dev/), [Español](https://es.vite.dev/), [한국어](https://ko.vite.dev/), [Deutsch](https://de.vite.dev/)
- [GitHub-Changelog](https://github.com/vitejs/vite/blob/main/packages/vite/CHANGELOG.md)

Probieren Sie Vite 8.4 online auf [vite.new](https://vite.new) aus oder erstellen Sie lokal eine Vite-App mit Ihrem bevorzugten Framework, indem Sie `pnpm create vite` ausführen. Weitere Informationen finden Sie im [Leitfaden „Erste Schritte“](/guide/).

Wir laden Sie ein, uns dabei zu helfen, Vite zu verbessern (und sich den mehr als [1.300 Mitwirkenden am Vite-Kern](https://github.com/vitejs/vite/graphs/contributors) anzuschließen) – ebenso wie unsere Abhängigkeiten oder Plugins und Projekte im Ökosystem. Mehr dazu erfahren Sie in unserem [Leitfaden für Mitwirkende](https://github.com/vitejs/vite/blob/main/CONTRIBUTING.md). Ein guter Einstieg ist es, [Issues zu sichten](https://github.com/vitejs/vite/issues), [PRs zu reviewen](https://github.com/vitejs/vite/pulls), Test-PRs auf Basis offener Issues einzureichen und andere in den [Discussions](https://github.com/vitejs/vite/discussions) oder im [Hilfeforum](https://discord.com/channels/804011606160703521/1019670660856942652) von Vite Land zu unterstützen. Wenn Sie Fragen haben, treten Sie unserer [Discord-Community](https://chat.vite.dev) bei und sprechen Sie mit uns im [#contributing-Kanal](https://discord.com/channels/804011606160703521/804439875226173480).

Bleiben Sie auf dem Laufenden und vernetzen Sie sich mit anderen, die auf Vite aufbauen, indem Sie uns auf [Bluesky](https://bsky.app/profile/vite.dev) oder [X](https://twitter.com/vite_js) folgen.

## Funktionen {#features}

### Allow-List-basierte Prüfung beim Ausliefern von Dateien {#allow-list-based-file-serve-check}

Die Prüfung beim Ausliefern von Dateien über [`server.fs`](/config/server-options#server-fs-strict) ist eine Sicherheitsfunktion, die verhindert, dass Dateien ausgeliefert werden, falls der Dev-Server für Angreifer erreichbar ist. Sie wurde erstmals in Vite 2.7 eingeführt und über die Jahre verbessert. Die Prüfung verfolgte einen Block-List-basierten Ansatz, bei dem Sie und Vite die sensiblen Dateien auflisten mussten. Das war anfangs sinnvoll, da eine der Funktionen von Vite implizite Einstiegspunkte sind.

Aufgrund der Natur des Block-List-Ansatzes mussten wir immer wieder Umgehungen beheben, die Eigenheiten des Dateisystems und des HTTP-Parsings ausnutzen. Bisher haben wir den Block-List-Ansatz nachgebessert, um möglichst wenig Brüche im Ökosystem zu verursachen. Da die Zahl der Angriffe jedoch zunimmt, führt Vite 8.4 eine strengere, Allow-List-basierte Prüfung ein. `server.fs.strict: 'extended'` wurde hinzugefügt, um die Prüfungen auch auf Module anzuwenden, die von Plugins geladen werden. Außerdem registriert Vite referenzierte Module jetzt nicht nur über `import` in der Allow-List, sondern auch auf anderen Wegen, etwa über `url()` in CSS.

Wenn Sie `server.fs.strict: 'extended'` mit `server.fs.allow: []` kombinieren, können Sie sich jetzt für den Allow-List-basierten Ansatz entscheiden. Dann werden nur Dateien zugelassen, die vom Einstiegspunkt aus referenziert werden, einschließlich transitiver Referenzen. Wir beabsichtigen, in der nächsten Major-Version standardmäßig auf diesen Ansatz umzustellen.

Wenn ein Plugin ein Modul erzeugt, das ein Asset nicht per `import` referenziert, kann es [`this.environment.addSafeModule`](/guide/api-environment-plugins#registering-safe-modules) aufrufen, damit Nutzer das referenzierte Modul nicht zu `server.fs.allow` hinzufügen müssen.

### Erneutes Laden dynamischer Importe {#refetching-dynamic-imports}

[Die HTML-Spezifikation wurde](https://github.com/whatwg/html/pull/10327) im Juli dahingehend aktualisiert, dass Browser fehlgeschlagene Modulabrufe bei dynamischen Importen erneut versuchen dürfen. Das neue Verhalten ist in Chrome 156+, Firefox 155+ und Safari Technology Preview 252 implementiert. Vite 8.4 verbessert den Preload-Helfer für dynamische Importe, sodass das CSS des dynamischen Chunks erneut abgerufen wird, wenn der dynamische Import erneut ausgeführt wird.

```js
export const onClick = async () => {
  // Vorher: Dieser Import warf einen Fehler,
  //         wenn der Abruf fehlschlug – selbst beim zweiten Klick
  //
  // Nachher: Der Import gelingt, wenn der Abruf beim zweiten
  //          Klick erfolgreich ist, auch wenn der erste fehlschlug
  //          (sofern der Browser es unterstützt)
  const SuccessComponent = await import('./Success.ts')
  render(SuccessComponent)
}
```

### Subpath-Imports in CSS-`url()` {#subpath-imports-in-css-url}

Vite unterstützt [Subpath-Imports](https://nodejs.org/docs/latest-v26.x/api/packages.html#subpath-imports) schon seit einiger Zeit, allerdings bisher nicht in CSS-`url()`. Grund dafür war der Konflikt mit Hash-URLs.

Jetzt versucht Vite, die URL als Subpath-Import aufzulösen, und greift auf die unveränderte Hash-URL zurück, wenn die Auflösung fehlschlägt.

Wir empfehlen nun, Subpath-Imports statt [`resolve.alias`](/config/shared-options#resolve-alias) oder [tsconfig-Pfaden](/config/shared-options#resolve-tsconfigpaths) zu verwenden, da sie von Node.js und TypeScript unterstützt werden.

### Erkennung doppelter CLI-Prozesse {#duplicate-cli-process-detection}

Vite erkennt jetzt doppelte CLI-Prozesse. Wenn Sie für dasselbe Projekt mit ähnlichen Optionen einen Dev-Server starten, während bereits einer läuft, beendet sich Vite mit einer Fehlermeldung, damit dasselbe Projekt nicht doppelt läuft:

```
Found another Vite dev process for this project at http://localhost:5173/ (PID 12345).
Pass --bypass-lock to bypass this check.
```

### Source Phase Imports für Wasm {#wasm-source-phase-import}

[Source Phase Imports](https://github.com/tc39/proposal-source-phase-imports) für Wasm werden jetzt in Vite unterstützt. Sie können Wasm-Dateien jetzt per Source Phase Import importieren und erhalten den Wert als `WebAssembly.Module`:

```ts
import source mod from './mod.wasm'

const instance = await WebAssembly.instantiate(mod, {
  './imports.js': { someFunc: () => {} },
})
```

Dies wird von TypeScript 7.1 unterstützt werden, das [sich derzeit in der Beta befindet](https://devblogs.microsoft.com/typescript/announcing-typescript-7-1-beta/). Sobald TypeScript 7.1 stabil ist, werden wir empfehlen, es anstelle [der Vite-spezifischen Funktion `.wasm?init`](/guide/features#manual-initialization) zu verwenden.

Weitere Details finden Sie im [Leitfaden](/guide/features#esm-integration).

### Hochexperimenteller Bundled-Dev-Modus für SSR {#highly-experimental-bundled-dev-mode-for-ssr}

Hochexperimentelle Unterstützung für den Bundled-Dev-Modus bei SSR ist jetzt verfügbar. Sie bildet die Grundlage für die Unterstützung des Bundled-Dev-Modus in Meta-Frameworks. Wir arbeiten weiter daran.

## Weitere Änderungen {#other-changes}

Weitere Funktionen und Fehlerbehebungen finden Sie im [Changelog](https://github.com/vitejs/vite/blob/v8.4.0/packages/vite/CHANGELOG.md).

## Danksagungen {#acknowledgments}

Vite 8.4 wurde dank unserer Community aus Mitwirkenden, den Maintainern im Ökosystem und dem [Vite-Team](/team) möglich. Vite wird Ihnen von [VoidZero](https://voidzero.dev) in Partnerschaft mit [Bolt](https://bolt.new/) und [Nuxt Labs](https://nuxtlabs.com/) zur Verfügung gestellt. Wir danken außerdem unseren Sponsoren auf [Vites GitHub Sponsors](https://github.com/sponsors/vitejs) und [Vites Open Collective](https://opencollective.com/vite).

# Contributing to X Money Printer / Contribuir a X Money Printer

[English](#english) · [Español](#espanol)

<a id="english"></a>

## English

Contribute code, documentation, translations, bug reports, accessibility improvements, or local video workflows. X Money Printer is an independent open-source app by Pixcomp, outside Pixcomp Open Suite.

Open an [issue](https://github.com/sergioxdev1/x-moneyprinter/issues) with the problem, steps to reproduce it, and the expected behavior. Use sample scripts and media you have permission to share. Discuss the scope of larger changes in an issue first.

Fork the repository, follow [Getting started](README.md#getting-started), and work on a feature branch. Open a focused pull request explaining what changed, how you verified it, and any limitations. All changes require the owner's approval: do not push implementation changes directly to `main`, merge a PR, or enable auto-merge.

Submit only material you have the right to share under [MPL-2.0](LICENSE). Preserve the [MoneyPrinter MIT notice](LICENSES/MoneyPrinter-MIT.txt), FujiwaraChoki attribution, and applicable third-party notices. See [NOTICE.md](NOTICE.md).

Before opening a code PR:

```sh
uv run python -m compileall Backend scripts
uv run pytest
node --check Frontend/app.js
git diff --check
```

For documentation-only changes, check links, language navigation, examples, and `git diff --check`. For interface changes, review the form, advanced options, final generation status, and browser console. Keep credentials, models, local databases, virtual environments, logs, and generated videos out of Git.

<a id="espanol"></a>

## Español

Puedes aportar código, documentación, traducciones, reportes de errores, mejoras de accesibilidad o flujos de video locales. X Money Printer es una app independiente y de código abierto de Pixcomp, fuera de Pixcomp Open Suite.

Abre un [issue](https://github.com/sergioxdev1/x-moneyprinter/issues) con el problema, los pasos para reproducirlo y el resultado esperado. Usa guiones de ejemplo y medios que tengas permiso para compartir. Para cambios grandes, comenta primero el alcance en un issue.

Crea un fork y sigue las [instrucciones de instalación](README.md#empezar).

Todas las mejoras deben enviarse mediante pull request para aprobación del propietario.
Trabaja en una rama propia, aporta material que puedas compartir bajo [MPL-2.0](LICENSE), conserva el [aviso MIT heredado](LICENSES/MoneyPrinter-MIT.txt) y la atribución a FujiwaraChoki,
y no hagas push de cambios de implementación directamente a `main`.
No fusiones PR ni actives merge automático. Explica qué cambió, cómo lo verificaste y cualquier limitación. Consulta [NOTICE.md](NOTICE.md).

Antes de abrir un PR de código:

```sh
uv run python -m compileall Backend scripts
uv run pytest
node --check Frontend/app.js
git diff --check
```

Si solo cambias documentación, revisa enlaces, navegación entre idiomas, ejemplos y `git diff --check`.
Para cambios de interfaz, revisa el formulario en el navegador, sus opciones avanzadas,
el estado final de generación y la consola. Documenta lo probado y cualquier limitación.
No subas claves, modelos, bases de datos locales, entornos virtuales, logs ni videos generados.

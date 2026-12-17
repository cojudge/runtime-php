# runtime-php

A Cojudge runtime plugin: run PHP locally without Docker, using a standalone
PHP 8.4 CLI build from [static-php-cli](https://github.com/crazywhalecc/static-php-cli).

```bash
cojudge plugin install cojudge/runtime-php
```

Checking answers on problems also needs the grader (`cojudge/runtime-java`),
which is installed alongside. The Playground works without it. Requires
Cojudge 0.14.0 or newer.

PHP is downloaded at install time (pinned, sha256-verified); this repo only
holds the manifest. The archives are mirrored unchanged from
[dl.static-php.dev](https://dl.static-php.dev/static-php-cli/) as assets of
this repo's release, so installs don't depend on that server keeping old
builds. Windows on ARM uses the x64 build through Windows' x64 emulation.

PHP is distributed under the [PHP License](https://www.php.net/license/).

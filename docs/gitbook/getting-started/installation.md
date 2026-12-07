# Installation

## Requirements

- A server version that has passed the BeastKits compatibility checks for the release.
- The Java runtime named in that release's compatibility table. BeastKits bytecode targets Java 8.
- The matching BeastLib build installed as a separate plugin. BeastKits declares it as a hard dependency and uses its relocated/runtime-managed Gson, HikariCP, MySQL/Protobuf, MariaDB, MongoDB/BSON, H2, PostgreSQL/Checker Qual, Jedis/Commons Pool/JSON-java, and SLF4J classes.

Use the Java runtime certified for the exact platform row. BeastLib 1.6.30 performs a first-start managed-library bootstrap; the runtime must be able to establish HTTPS connections to its configured repositories. If that bootstrap aborts, BeastKits deliberately remains disabled even on legacy Bukkit builds that incorrectly leave BeastLib's enabled flag set.

Vault, PlaceholderAPI, BeastTokens, and Essentials are optional. A kit that requires a missing non-optional provider is denied; it is never silently made free.

## Install

1. Stop the server.
2. Place BeastLib and the BeastKits core jar in plugins.
3. Start the server.
4. Check console for the READY lifecycle message.
5. Open plugins/BeastKits/config.yml and choose the tested storage provider you intend to use.
6. Replace example database passwords before enabling remote storage.
7. Run /bka validate.
8. Grant any dynamic kit permissions, for example BeastKits.Kit.Trailblazer.
9. Test /beastkit, /beastkit Trailblazer, and /beastkitpreview Trailblazer 1 with a non-operator account.

Do not copy beastkits-changes.yml or Placeholder.yml into the plugin data folder. They are project memory and documentation, not runtime resources.

## Upgrade

Back up the BeastKits data directory and database before replacing a release. Managed YAML files contain ConfigVersion. When an automatic migration is required, BeastKits first creates a recoverable backup and then preserves existing values and comments where possible.

The native multi-module BeastKits format is not an in-place upgrade of the historical plugin that used root-level `kits-menu.yml`, `preview-menu.yml`, and `messages.yml` plus unversioned `Kits/*.yml` item files. Do not install this release over that directory. Preserve or rename the complete old `plugins/BeastKits` directory, then let this release create a separate empty data directory. There is currently no automatic legacy BeastKits converter. On startup, BeastKits detects those legacy root markers before installing or updating managed files and fails closed with migration guidance.

After an upgrade:

1. Start the server.
2. Run /bka validate.
3. Review the generated migration and validation reports.
4. Confirm menus and one claim on a staging player.

A malformed optional key produces a precise validation issue. BeastKits does not replace a whole file merely because one key is wrong.

Use the shaded core JAR from the server release. The developer API artifact is intended for plugin integrations.

# Horizon Android + Java bridge + Java API

Mantenha neste repositório só: `.github/workflows/build-java-bridge.yml` e `java-bridge-android.patch`.
Actions > Build Horizon + Java bridge > Run workflow. O APK sai em "Artifacts".

Teste no celular: coloque um `.jar` Fabric em `horizon-mods`, feche o Horizon por completo, abra de novo,
entre num mundo e digite `/javahello` e `/javahello hud`.

A API Java atual oferece comandos, HUD de texto, chat/log, posição do jogador, relógio e callbacks de tick/chat.
Ela ainda não conecta registros de entidades/blocos nem geração de mundo ao motor Rust; portanto, mods como
Naturalist ainda não adicionam animais ou plantas ao Horizon.

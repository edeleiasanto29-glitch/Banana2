# Horizon Android + Java bridge + Java API

Mantenha neste repositório só: `.github/workflows/build-java-bridge.yml` e `java-bridge-android.patch`.
Actions > Build Horizon + Java bridge > Run workflow. O APK sai em "Artifacts".

Teste no celular: importe um `.jar` Fabric pelo seletor de mods ou coloque-o em `horizon-mods`,
feche o Horizon por completo, abra de novo,
entre num mundo e digite `/javahello` e `/javahello hud`.

A API Java atual oferece comandos, HUD de texto, chat/log, posição do jogador, relógio e callbacks de tick/chat.
Ela ainda não conecta registros de entidades/blocos nem geração de mundo ao motor Rust; portanto, mods como
Naturalist ainda não adicionam animais ou plantas ao Horizon.

O importador mantém uma cópia dos JARs Fabric em `horizon-java-mods` para que o Java bridge continue
carregando o mod depois que o JAR original é convertido em conteúdo nativo e removido de `horizon-mods`.

## Experimento do servidor Java

O patch também adiciona uma inicialização experimental de registries vanilla e um servidor Java espelho.
Para habilitá-los, crie `vanilla-bootstrap.on` ou `mirror-server.on` dentro de `horizon-mods`. O servidor
requer aceitação explícita da EULA: aceite em `java-game/eula.txt` ou crie `mirror-server-eula.on` em
`horizon-mods`. Ele só pode escutar em `127.0.0.1`; o progresso fica em
`java-game/mirror-status.txt`.

O bootstrap amplia o heap para 384–512 MB; o servidor espelho usa 512–768 MB.
Isso não conecta os registries Java ao mundo/renderizador Rust, nem faz os conteúdos aparecerem no
Horizon. O servidor pode não iniciar quando o JAR de cliente da versão não inclui as classes de servidor;
nesse caso, o motivo é registrado no arquivo de status e o jogo nativo continua funcionando.

# 📚 Referência da API Hytale Server

Este documento fornece uma referência abrangente da API Hytale Server, extraída do `HytaleServer.jar`.

**Total de Classes API:** 2.959 classes distribuídas em 664 pacotes

## 📖 Índice de Conteúdos

- [📚 Referência da API Hytale Server](#-referência-da-api-hytale-server)
  - [📖 Índice de Conteúdos](#-índice-de-conteúdos)
  - [🎯 Conceitos Fundamentais](#-conceitos-fundamentais)
    - [Estrutura de Pacotes](#estrutura-de-pacotes)
  - [🔌 Sistema de Plugins](#-sistema-de-plugins)
    - [JavaPlugin (Classe Base)](#javaplugin-classe-base)
    - [Propriedades Principais (de PluginBase):](#propriedades-principais-de-pluginbase)
    - [Métodos de PluginBase:](#métodos-de-pluginbase)
    - [Helper de Configuração:](#helper-de-configuração)
    - [JavaPluginInit](#javaplugininit)
    - [Ciclo de Vida do Plugin](#ciclo-de-vida-do-plugin)
  - [⚙️ HytaleServer](#️-hytaleserver)
    - [Campos Principais:](#campos-principais)
    - [Métodos Principais:](#métodos-principais)
  - [⚙️ Configuração do Servidor](#️-configuração-do-servidor)
    - [HytaleServerConfig](#hytaleserverconfig)
    - [Constantes:](#constantes)
    - [Métodos Principais:](#métodos-principais-1)
    - [WorldConfig](#worldconfig)
  - [🌍 Universo \& Mundo](#-universo--mundo)
    - [Universe](#universe)
    - [Métodos Principais:](#métodos-principais-2)
    - [World](#world)
    - [Constantes:](#constantes-1)
    - [Métodos Principais:](#métodos-principais-3)
    - [EntityStore](#entitystore)
    - [Métodos Principais:](#métodos-principais-4)
  - [👥 Jogadores](#-jogadores)
    - [PlayerRef](#playerref)
    - [Métodos Principais:](#métodos-principais-5)
    - [Estático:](#estático)
    - [Player (Entidade)](#player-entidade)
    - [Constantes:](#constantes-2)
    - [Métodos Principais:](#métodos-principais-6)
    - [Estático:](#estático-1)
  - [👾 Entidades](#-entidades)
    - [Entity](#entity)
    - [Constantes:](#constantes-3)
    - [Métodos Principais:](#métodos-principais-7)
    - [LivingEntity](#livingentity)
    - [Constantes:](#constantes-4)
    - [Métodos Principais:](#métodos-principais-8)
    - [Tipos de Entidades Comuns](#tipos-de-entidades-comuns)
  - [🧩 Componentes](#-componentes)
    - [Sistema de Componentes (ECS)](#sistema-de-componentes-ecs)
    - [ComponentType](#componenttype)
    - [Store](#store)
    - [Métodos Principais:](#métodos-principais-9)
    - [Ref](#ref)
    - [Holder](#holder)
  - [💬 Comandos](#-comandos)
    - [CommandManager](#commandmanager)
    - [CommandSender](#commandsender)
    - [Criando Comandos](#criando-comandos)
  - [⚡ Eventos](#-eventos)
    - [EventRegistry](#eventregistry)
    - [Métodos do EventRegistry:](#métodos-do-eventregistry)
    - [Eventos Canceláveis](#eventos-canceláveis)
    - [Eventos Comuns](#eventos-comuns)
      - [Eventos do Jogador (`com.hypixel.hytale.server.core.event.events.player`):](#eventos-do-jogador-comhypixelhytaleservercoreeventeventsplayer)
      - [Eventos ECS (`com.hypixel.hytale.server.core.event.events.ecs`):](#eventos-ecs-comhypixelhytaleservercoreeventeventsecs)
      - [Eventos do Mundo (`com.hypixel.hytale.server.core.universe.world.events`):](#eventos-do-mundo-comhypixelhytaleservercoreuniverseworldevents)
      - [Eventos do Servidor (`com.hypixel.hytale.server.core.event.events`):](#eventos-do-servidor-comhypixelhytaleservercoreeventevents)
      - [Eventos de Permissão (`com.hypixel.hytale.server.core.event.events.permissions`):](#eventos-de-permissão-comhypixelhytaleservercoreeventeventspermissions)
  - [⏰ Agendamento \& Tarefas](#-agendamento--tarefas)
    - [Usando HytaleServer.SCHEDULED\_EXECUTOR](#usando-hytaleserverscheduled_executor)
    - [TaskRegistry](#taskregistry)
    - [World.execute() para Segurança de Thread](#worldexecute-para-segurança-de-thread)
  - [🔐 Permissões](#-permissões)
    - [PermissionsModule](#permissionsmodule)
    - [HytalePermissions](#hytalepermissions)
    - [PermissionHolder](#permissionholder)
    - [Comandos de Permissão](#comandos-de-permissão)
  - [🕐 Sistema de Tempo](#-sistema-de-tempo)
    - [WorldTimeResource](#worldtimeresource)
    - [Métodos Principais:](#métodos-principais-10)
    - [Constantes:](#constantes-5)
  - [🧱 Blocos \& Itens](#-blocos--itens)
    - [BlockType](#blocktype)
    - [ItemType](#itemtype)
    - [ItemStack](#itemstack)
  - [🎒 Inventário](#-inventário)
    - [ItemStack](#itemstack-1)
    - [Constantes:](#constantes-6)
    - [Métodos Principais:](#métodos-principais-11)
    - [Inventory](#inventory)
    - [IDs de Seção:](#ids-de-seção)
    - [Capacidades Padrão:](#capacidades-padrão)
    - [Constantes:](#constantes-7)
    - [Métodos Principais:](#métodos-principais-12)
    - [ItemContainer](#itemcontainer)
    - [Métodos Principais:](#métodos-principais-13)
    - [Tipos de Contêiner](#tipos-de-contêiner)
    - [Filtros de Slot](#filtros-de-slot)
  - [💬 Mensagens](#-mensagens)
    - [Message](#message)
    - [Métodos Principais:](#métodos-principais-14)
  - [🎯 Interações](#-interações)
    - [Sistema de Interação](#sistema-de-interação)
    - [Tipos de Interação](#tipos-de-interação)
      - [Interações Sem Alvo (nenhum alvo necessário):](#interações-sem-alvo-nenhum-alvo-necessário)
      - [Interações do Cliente (lado do cliente):](#interações-do-cliente-lado-do-cliente)
      - [Tipos de Seletor (`interaction.config.selector`):](#tipos-de-seletor-interactionconfigselector)
  - [📦 Módulos Integrados](#-módulos-integrados)
    - [Sistema de Sono](#sistema-de-sono)
      - [PlayerSomnolence (Componente)](#playersomnolence-componente)
      - [PlayerSleep (Estados)](#playersleep-estados)
    - [Sistema de Clima](#sistema-de-clima)
    - [Sistema de Dano](#sistema-de-dano)
    - [Sistema de Desova](#sistema-de-desova)
    - [Portais](#portais)
    - [NPCs](#npcs)
    - [Agricultura](#agricultura)
    - [Combate](#combate)
    - [Crafting](#crafting)
    - [Montarias](#montarias)
    - [Sistema de Fluidos](#sistema-de-fluidos)
    - [Física de Blocos](#física-de-blocos)
    - [Itens Depiouíveis](#itens-depiouíveis)
    - [Teleporte](#teleporte)
    - [Parkour](#parkour)
    - [Escalada](#escalada)
    - [Deslize de Agachamento](#deslize-de-agachamento)
    - [Rolamento de Segurança](#rolamento-de-segurança)
    - [Geração de Mundo](#geração-de-mundo)
    - [Instâncias](#instâncias)
    - [Desova de Blocos](#desova-de-blocos)
    - [Tick de Bloco](#tick-de-bloco)
    - [Descoberta de Terras](#descoberta-de-terras)
    - [Editor de NPC](#editor-de-npc)
    - [Editor de Ativos](#editor-de-ativos)
    - [Ferramentas do Construtor](#ferramentas-do-construtor)
    - [Macro de Comando](#macro-de-comando)
    - [Conjunto de Tags](#conjunto-de-tags)
    - [Ambientação](#ambientação)
  - [🔢 Utilitários de Matemática](#-utilitários-de-matemática)
    - [Vector3d (Precisão dupla)](#vector3d-precisão-dupla)
    - [Vector3f (Precisão flutuante)](#vector3f-precisão-flutuante)
    - [Vector3i (Inteiro)](#vector3i-inteiro)
    - [Transform](#transform)
    - [Classes de Matemática Adicionais](#classes-de-matemática-adicionais)
    - [Subpacotes:](#subpacotes)
  - [🌐 Protocolo de Rede](#-protocolo-de-rede)
    - [Pacotes](#pacotes)
  - [🚫 Controle de Acesso](#-controle-de-acesso)
    - [Sistema de Banimento](#sistema-de-banimento)
    - [Tipos de Banimento:](#tipos-de-banimento)
    - [Lista Branca](#lista-branca)
  - [💡 Melhores Práticas](#-melhores-práticas)
    - [Segurança de Thread](#segurança-de-thread)
    - [Padrão de Acesso a Recursos](#padrão-de-acesso-a-recursos)
    - [Registro de Evento](#registro-de-evento)
    - [Execução de Comando](#execução-de-comando)
  - [📋 Comandos Integrados](#-comandos-integrados)
    - [Comandos de Tempo](#comandos-de-tempo)
    - [Comandos de Modo de Jogo](#comandos-de-modo-de-jogo)
    - [Comandos de Teleporte](#comandos-de-teleporte)
    - [Gerenciamento de Jogadores](#gerenciamento-de-jogadores)
    - [Comandos da Lista Branca](#comandos-da-lista-branca)
    - [Comandos de Permissão](#comandos-de-permissão-1)
    - [Comandos de Mundo](#comandos-de-mundo)
    - [Comandos de Item](#comandos-de-item)
    - [Comandos de Entidade](#comandos-de-entidade)
    - [Comandos de Clima](#comandos-de-clima)
    - [Comandos do Servidor](#comandos-do-servidor)
  - [🗺️ Sistema de Aventura](#️-sistema-de-aventura)
    - [Quests](#quests)
    - [Diálogos](#diálogos)
    - [Agricultura](#agricultura-1)
    - [Objetivos](#objetivos)
  - [🎨 Sistema de UI](#-sistema-de-ui)
    - [Páginas](#páginas)
    - [Janelas](#janelas)
    - [HUD](#hud)
    - [Construtor de UI](#construtor-de-ui)
  - [🔐 Codecs \& Serialização](#-codecs--serialização)
    - [BuilderCodec](#buildercodec)
    - [Codecs Comuns](#codecs-comuns)
  - [📚 Índice Completo de Pacotes](#-índice-completo-de-pacotes)
    - [Pacotes Principais](#pacotes-principais)
    - [Sistema de Componentes](#sistema-de-componentes)
    - [Módulos Integrados](#módulos-integrados)
    - [Utilitários](#utilitários)

## 🎯 Conceitos Fundamentais

### Estrutura de Pacotes

```
com.hypixel.hytale.server.core          - Funcionalidades principais do servidor
com.hypixel.hytale.server.core.universe - Universo, Mundo, Jogadores
com.hypixel.hytale.server.core.entity   - Sistema de entidades
com.hypixel.hytale.server.core.command  - Sistema de comandos
com.hypixel.hytale.server.core.event    - Sistema de eventos
com.hypixel.hytale.server.core.modules  - Módulos do servidor (tempo, clima, etc.)
com.hypixel.hytale.server.core.plugin   - API de Plugins
com.hypixel.hytale.builtin              - Recursos integrados do jogo
com.hypixel.hytale.component            - Sistema de componentes ECS
com.hypixel.hytale.protocol             - Pacotes de rede
com.hypixel.hytale.math                 - Utilitários de matemática (vetores, transformações)
```

## 🔌 Sistema de Plugins

### JavaPlugin (Classe Base)

**Pacote:** `com.hypixel.hytale.server.core.plugin`

```kotlin
class MeuPlugin(init: JavaPluginInit) : JavaPlugin(init) {
    override fun setup() { /* Chamado durante a fase de configuração do plugin */ }
    override fun start() { /* Chamado quando o plugin é ativado */ }
    override fun shutdown() { /* Chamado quando o plugin é desativado */ }
}
```

### Propriedades Principais (de PluginBase):

- **logger:** `HytaleLogger` - Registrador do plugin
- **manifest:** `PluginManifest?` - Informações do manifesto do plugin
- **eventRegistry:** `EventRegistry` - Registrar listeners de eventos
- **commandRegistry:** `CommandRegistry` - Registrar comandos
- **dataDirectory:** `Path` - Diretório de dados do plugin (use getDataDirectory())
- **taskRegistry:** `TaskRegistry` - Registrar tarefas agendadas
- **entityStoreRegistry:** `ComponentRegistryProxy<EntityStore>` - Registrar componentes de entidades
- **chunkStoreRegistry:** `ComponentRegistryProxy<ChunkStore>` - Registrar componentes de chunk
- **blockStateRegistry:** `BlockStateRegistry` - Registrar estados de blocos
- **entityRegistry:** `EntityRegistry` - Registrar entidades personalizadas
- **assetRegistry:** `AssetRegistry` - Registrar ativos personalizados
- **clientFeatureRegistry:** `ClientFeatureRegistry` - Registrar recursos do cliente

### Métodos de PluginBase:

```kotlin
fun getName(): String                    // Nome do plugin
fun getLogger(): HytaleLogger           // Obter registrador
fun getIdentifier(): PluginIdentifier   // Identificador do plugin
fun getManifest(): PluginManifest?      // Manifesto do plugin
fun getDataDirectory(): Path            // Caminho do diretório de dados
fun getState(): PluginState             // Estado atual
fun getCommandRegistry(): CommandRegistry
fun getEventRegistry(): EventRegistry
fun getTaskRegistry(): TaskRegistry
fun getEntityRegistry(): EntityRegistry
fun getBlockStateRegistry(): BlockStateRegistry
fun getAssetRegistry(): AssetRegistry
fun getBasePermission(): String         // Nó de permissão base
fun isDisabled(): Boolean
fun isEnabled(): Boolean
```

### Helper de Configuração:

```kotlin
// Criar um arquivo de configuração para seu plugin
val config: Config<MinhaClasseConfig> = withConfig(MinhaClasseConfig.CODEC)
val config: Config<MinhaClasseConfig> = withConfig("nome-customizado.json", MinhaClasseConfig.CODEC)
```

### JavaPluginInit

Passado ao construtor do plugin, contém dados de inicialização.

### Ciclo de Vida do Plugin

1. **Construction** - Plugin instanciado com JavaPluginInit
2. **PreLoad** - preLoad() chamado (assíncrono, retorna CompletableFuture)
3. **Setup** - setup() chamado para registrações
4. **Start** - start() chamado quando o servidor está pronto
5. **Shutdown** - shutdown() chamado quando o servidor para

## ⚙️ HytaleServer

**Pacote:** `com.hypixel.hytale.server.core`

O singleton principal do servidor que fornece acesso aos sistemas principais.

```kotlin
// Acessar o executor agendado global para tarefas em segundo plano
val executor: ScheduledExecutorService = HytaleServer.SCHEDULED_EXECUTOR

// Agendar uma tarefa repetida
executor.scheduleAtFixedRate({
    // Seu código de tarefa
}, 0, 1, TimeUnit.SECONDS)
```

### Campos Principais:

- **DEFAULT_PORT:** `Int` - Porta padrão do servidor
- **SCHEDULED_EXECUTOR:** `ScheduledExecutorService` - Agendador global para tarefas em segundo plano

### Métodos Principais:

- `getEventBus(): EventBus` - Barramento de eventos global
- `getPluginManager(): PluginManager` - Gerenciamento de plugins
- `getCommandManager(): CommandManager` - Gerenciamento de comandos
- `getConfig(): HytaleServerConfig` - Configuração do servidor
- `shutdownServer()` - Desligar o servidor
- `shutdownServer(ShutdownReason)` - Desligar com motivo

## ⚙️ Configuração do Servidor

### HytaleServerConfig

**Pacote:** `com.hypixel.hytale.server.core`

Configuração de servidor acessível em tempo de execução.

```kotlin
// Acessar via caminho estático
val configPath = HytaleServerConfig.PATH
```

### Constantes:

- **VERSION:** `Int` - Versão da configuração
- **DEFAULT_MAX_VIEW_RADIUS:** `Int` - Raio de visão padrão
- **PATH:** `Path` - Caminho do arquivo de configuração

### Métodos Principais:

```kotlin
fun getServerName(): String
fun setServerName(String)
fun getMotd(): String
fun setMotd(String)
fun getPassword(): String
fun setPassword(String)
fun getMaxPlayers(): Int
fun setMaxPlayers(Int)
fun getMaxViewRadius(): Int
fun setMaxViewRadius(Int)
fun isLocalCompressionEnabled(): Boolean
fun setLocalCompressionEnabled(Boolean)
fun getDefaults(): Defaults
fun setDefaults(Defaults)
fun getConnectionTimeouts(): ConnectionTimeouts
fun setConnectionTimeouts(ConnectionTimeouts)
fun getRateLimitConfig(): RateLimitConfig
fun setRateLimitConfig(RateLimitConfig)
fun getModules(): Map<String, Module>
fun getModule(String): Module
fun setModules(Map<String, Module>)
```

### WorldConfig

**Pacote:** `com.hypixel.hytale.server.core.universe.world`

Configuração por mundo.

```kotlin
val worldConfig = world.worldConfig
```

## 🌍 Universo & Mundo

### Universe

**Pacote:** `com.hypixel.hytale.server.core.universe`

O Universo é o contêiner de nível superior para todos os mundos e jogadores. Estende JavaPlugin.

```kotlin
val universe = Universe.get()
val players: List<PlayerRef> = universe.players
val defaultWorld: World? = universe.defaultWorld
val worlds: Map<String, World> = universe.worlds
```

### Métodos Principais:

```kotlin
// Acesso singleton
fun get(): Universe

// Gerenciamento de jogadores
fun getPlayers(): List<PlayerRef>
fun getPlayer(uuid: UUID): PlayerRef?
fun getPlayer(username: String, matching: NameMatching): PlayerRef?
fun getPlayerByUsername(username: String, matching: NameMatching): PlayerRef?
fun getPlayerCount(): Int
fun addPlayer(...): CompletableFuture<PlayerRef>
fun removePlayer(PlayerRef)
fun resetPlayer(PlayerRef): CompletableFuture<PlayerRef>

// Gerenciamento de mundo
fun getWorlds(): Map<String, World>
fun getWorld(name: String): World?
fun getWorld(uuid: UUID): World?
fun getDefaultWorld(): World?
fun isWorldLoadable(name: String): Boolean
fun addWorld(name: String): CompletableFuture<World>
fun addWorld(name: String, template: String, generator: String): CompletableFuture<World>
fun makeWorld(name: String, path: Path, config: WorldConfig): CompletableFuture<World>
fun loadWorld(name: String): CompletableFuture<World>
fun removeWorld(name: String): Boolean

// Mensagens
fun sendMessage(Message)                    // Transmitir para todos os jogadores
fun broadcastPacket(Packet)                 // Transmitir pacote
fun broadcastPacket(vararg Packet)

// Outros
fun getPath(): Path                         // Caminho do diretório do universo
fun getPlayerStorage(): PlayerStorage
fun runBackup(): CompletableFuture<Void>
```

### World

**Pacote:** `com.hypixel.hytale.server.core.universe.world`

Um Mundo é uma dimensão/instância separada. Estende TickingThread e implementa Executor.

```kotlin
val world: World = universe.defaultWorld!!
world.execute { /* Executar na thread do mundo */ }
val entityStore: EntityStore = world.entityStore
val players: List<Player> = world.players
```

### Constantes:

- **DEFAULT:** `String` - Nome do mundo padrão
- **SAVE_INTERVAL:** `Float` - Intervalo de salvamento

### Métodos Principais:

```kotlin
// Execução de thread (OBRIGATÓRIO para acesso a componentes)
fun execute(Runnable)                       // Executar código na thread do mundo

// Informações básicas
fun getName(): String
fun isAlive(): Boolean
fun getLogger(): HytaleLogger
fun getTick(): Long                         // Número do tick atual
fun getWorldConfig(): WorldConfig
fun getDeathConfig(): DeathConfig
fun getDaytimeDurationSeconds(): Int
fun getNighttimeDurationSeconds(): Int

// Controle de pausa/tick
fun isPaused(): Boolean
fun setPaused(Boolean)
fun isTicking(): Boolean
fun setTicking(Boolean)
fun setTps(Int)

// Dilatação de tempo (câmera lenta/velocidade)
static fun setTimeDilation(Float, ComponentAccessor<EntityStore>)

// Jogadores
fun getPlayers(): List<Player>
fun getPlayerRefs(): Collection<PlayerRef>
fun getPlayerCount(): Int
fun addPlayer(PlayerRef): CompletableFuture<PlayerRef>
fun addPlayer(PlayerRef, Transform): CompletableFuture<PlayerRef>
fun trackPlayerRef(PlayerRef)
fun untrackPlayerRef(PlayerRef)

// Entidades
fun getEntity(uuid: UUID): Entity?
fun getEntityRef(uuid: UUID): Ref<EntityStore>?
fun <T: Entity> spawnEntity(T, Vector3d, Vector3f): T
fun <T: Entity> addEntity(T, Vector3d, Vector3f, AddReason): T

// Lojas e sistemas
fun getEntityStore(): EntityStore
fun getChunkStore(): ChunkStore
fun getChunkLighting(): ChunkLightingManager
fun getWorldMapManager(): WorldMapManager
fun getWorldPathConfig(): WorldPathConfig
fun getNotificationHandler(): WorldNotificationHandler
fun getEventRegistry(): EventRegistry

// Mensagens
fun sendMessage(Message)                    // Transmitir para o mundo

// Chunks
fun getChunkIfInMemory(long): WorldChunk?
fun getChunkIfLoaded(long): WorldChunk?
fun getChunkAsync(long): CompletableFuture<WorldChunk>
fun loadChunkIfInMemory(long): WorldChunk?

// Bússola
fun isCompassUpdating(): Boolean
fun setCompassUpdating(Boolean)
```

### EntityStore

**Pacote:** `com.hypixel.hytale.server.core.universe.world.storage`

```kotlin
val store: Store<EntityStore> = entityStore.store
val resource = store.getResource(ResourceType)
```

### Métodos Principais:

- `getStore(): Store<EntityStore>` - Obter a loja de componentes
- `getRefFromUUID(uuid: UUID): Ref?` - Obter referência de entidade por UUID
- `getWorld(): World` - Obter mundo pai

## 👥 Jogadores

### PlayerRef

**Pacote:** `com.hypixel.hytale.server.core.universe`

Referência a um jogador que persiste entre mundos. Implementa `Component<EntityStore>`, `IMessageReceiver`.

```kotlin
val player: PlayerRef = universe.players.first()
val uuid: UUID = player.uuid
val username: String = player.username
player.sendMessage(Message.raw("Olá!"))
```

### Métodos Principais:

```kotlin
// Identidade
fun getUuid(): UUID
fun getUsername(): String
fun getLanguage(): String
fun setLanguage(String)

// Componentes
fun getHolder(): Holder<EntityStore>?
fun <T: Component<EntityStore>> getComponent(ComponentType<EntityStore, T>): T?
fun getReference(): Ref<EntityStore>
fun isValid(): Boolean

// Posição
fun getTransform(): Transform
fun getWorldUuid(): UUID
fun getHeadRotation(): Vector3f
fun updatePosition(World, Transform, Vector3f)

// Mensagens
fun sendMessage(Message)

// Rede
fun getPacketHandler(): PacketHandler
fun getChunkTracker(): ChunkTracker
fun getHiddenPlayersManager(): HiddenPlayersManager
fun referToServer(host: String, port: Int)  // Transferir para outro servidor
fun referToServer(host: String, port: Int, data: ByteArray)

// Permissões (via hasPermission - herdado)
// Expulsão (via kick(Message) - se exposto)
```

### Estático:

- `getComponentType(): ComponentType<EntityStore, PlayerRef>`

### Player (Entidade)

**Pacote:** `com.hypixel.hytale.server.core.entity.entities`

A entidade jogadora real no mundo. Estende `LivingEntity`, implementa `CommandSender`, `PermissionHolder`.

```kotlin
val players: List<Player> = world.players
val player: Player = players.first()
```

### Constantes:

- **DEFAULT_VIEW_RADIUS_CHUNKS:** `Int`
- **RESPAWN_INVULNERABILITY_TIME_NANOS:** `Long`
- **MAX_TELEPORT_INVULNERABILITY_MILLIS:** `Long`

### Métodos Principais:

```kotlin
// Básico
fun getNetworkId(): Int
fun getPlayerConfigData(): PlayerConfigData
fun isFirstSpawn(): Boolean
fun setFirstSpawn(Boolean)
fun hasSpawnProtection(): Boolean

// Inventário
fun getInventory(): Inventory
fun setInventory(Inventory): Inventory
fun sendInventory()
fun getHotbarManager(): HotbarManager

// UI/Páginas
fun getWindowManager(): WindowManager
fun getPageManager(): PageManager
fun getHudManager(): HudManager
fun getWorldMapTracker(): WorldMapTracker

// Posição
fun moveTo(Ref<EntityStore>, x: Double, y: Double, z: Double, ComponentAccessor<EntityStore>)
fun addLocationChange(Ref<EntityStore>, x: Double, y: Double, z: Double, ComponentAccessor<EntityStore>)

// Estado
fun isOverrideBlockPlacementRestrictions(): Boolean
fun setOverrideBlockPlacementRestrictions(Ref<EntityStore>, Boolean, ComponentAccessor<EntityStore>)

// Permissões (interface CommandSender)
fun sendMessage(Message)
fun hasPermission(String): Boolean
fun hasPermission(String, default: Boolean): Boolean

// Ciclo de vida
fun remove(): Boolean
fun unloadFromWorld()
fun saveConfig(World, Holder<EntityStore>): CompletableFuture<Void>

// Ressurreição
static fun getRespawnPosition(Ref<EntityStore>, worldName: String, ComponentAccessor<EntityStore>): Transform
```

### Estático:

- `getComponentType(): ComponentType<EntityStore, Player>`

## 👾 Entidades

### Entity

**Pacote:** `com.hypixel.hytale.server.core.entity`

Classe base abstrata para todas as entidades. Implementa `Component<EntityStore>`.

### Constantes:

- **VERSION:** `Int` - Versão da entidade
- **UNASSIGNED_ID:** `Int` - ID de rede não atribuído

### Métodos Principais:

```kotlin
// Identidade
fun getUuid(): UUID
fun getNetworkId(): Int
fun getLegacyDisplayName(): String

// Posição/Transformação
fun getTransformComponent(): TransformComponent
fun setTransformComponent(TransformComponent)
fun moveTo(Ref<EntityStore>, x: Double, y: Double, z: Double, ComponentAccessor<EntityStore>)

// Mundo
fun getWorld(): World
fun loadIntoWorld(World)
fun unloadFromWorld()

// Ciclo de vida
fun remove(): Boolean
fun wasRemoved(): Boolean
fun markNeedsSave()

// Componentes
fun getReference(): Ref<EntityStore>
fun setReference(Ref<EntityStore>)
fun clearReference()
fun toHolder(): Holder<EntityStore>

// Colisão
fun isCollidable(): Boolean
fun isHiddenFromLivingEntity(Ref<EntityStore>, Ref<EntityStore>, ComponentAccessor<EntityStore>): Boolean
```

### LivingEntity

**Pacote:** `com.hypixel.hytale.server.core.entity`

Classe base abstrata para entidades com saúde/inventário. Estende `Entity`.

### Constantes:

- **DEFAULT_ITEM_THROW_SPEED:** `Int`

### Métodos Principais:

```kotlin
// Inventário
fun getInventory(): Inventory
fun setInventory(Inventory): Inventory
fun setInventory(Inventory, silent: Boolean): Inventory
fun setInventory(Inventory, silent: Boolean, overflow: List<ItemStack>): Inventory

// Estatísticas
fun getStatModifiersManager(): StatModifiersManager

// Durabilidade
fun canBreathe(Ref<EntityStore>, BlockMaterial, fluidLevel: Int, ComponentAccessor<EntityStore>): Boolean
fun canDecreaseItemStackDurability(Ref<EntityStore>, ComponentAccessor<EntityStore>): Boolean
fun canApplyItemStackPenalties(Ref<EntityStore>, ComponentAccessor<EntityStore>): Boolean
fun decreaseItemStackDurability(...): ItemStackSlotTransaction
fun updateItemStackDurability(...): ItemStackSlotTransaction

// Dano por queda
fun getCurrentFallDistance(): Double
fun setCurrentFallDistance(Double)

// Equipamento
fun invalidateEquipmentNetwork()
fun consumeEquipmentNetworkOutdated(): Boolean
```

### Tipos de Entidades Comuns

- **Player** - Entidade do jogador (veja Jogadores)
- **LivingEntity** - Base para entidades vivas
- **BlockEntity** - Entidades ligadas a blocos
- **ProjectileComponent** - Componente de comportamento de projétil

## 🧩 Componentes

### Sistema de Componentes (ECS)

Hytale usa uma arquitetura Entity-Component-System.

```kotlin
// Obter um componente de um jogador
val componentType = PlayerSomnolence.getComponentType()
val component = player.getComponent(componentType)

// Obter um recurso da loja mundial
val resourceType = WorldTimeResource.getResourceType()
val resource = store.getResource(resourceType)
```

### ComponentType

**Pacote:** `com.hypixel.hytale.component`

```kotlin
val type: ComponentType<ECS, T> = MeuComponente.getComponentType()
```

### Store

**Pacote:** `com.hypixel.hytale.component`

```kotlin
val store: Store<EntityStore> = entityStore.store
store.getResource(resourceType)
store.getComponent(ref, componentType)
```

### Métodos Principais:

- `getResource(ResourceType): Resource` - Obter um recurso mundial
- `getComponent(Ref, ComponentType): Component?` - Obter componente da entidade
- `addComponent(Ref, ComponentType): Component` - Adicionar componente à entidade
- `removeComponent(Ref, ComponentType)` - Remover componente

### Ref

Referência a uma entidade na loja.

### Holder

Mantém dados de componentes para uma entidade.
## 💬 Comandos

### CommandManager

**Pacote:** `com.hypixel.hytale.server.core.command.system`

```kotlin
val commandManager = CommandManager.get()
commandManager.handleCommand(sender, "time day")
```

### CommandSender

Interface para contexto de execução de comando.

```kotlin
val sender = object : CommandSender {
    override fun getDisplayName(): String = "MeuPlugin"
    override fun getUuid(): UUID = UUID(0, 0)
    override fun sendMessage(message: Message) { /* manipular saída */ }
    override fun hasPermission(permission: String): Boolean = true
    override fun hasPermission(permission: String, default: Boolean): Boolean = true
}
```

### Criando Comandos

**Pacote:** `com.hypixel.hytale.server.core.command`

```kotlin
class MeuComando : Command {
    override fun getName(): String = "meucomando"
    override fun execute(sender: CommandSender, args: Array<String>) {
        sender.sendMessage(Message.raw("Olá!"))
    }
}

// Registrar no plugin
commandRegistry.registerCommand(MeuComando())
```

## ⚡ Eventos

### EventRegistry

**Pacote:** `com.hypixel.hytale.event`

```kotlin
// Registro de evento básico
eventRegistry.register(PlayerConnectEvent::class.java) { event ->
    val player = event.playerRef
    logger.info("Jogador conectado: ${player.username}")
}

// Com prioridade
eventRegistry.register(EventPriority.HIGH, PlayerConnectEvent::class.java) { event ->
    // Manipular com alta prioridade
}

// Com chave (para eventos com chave)
eventRegistry.register(SomeKeyedEvent::class.java, "minhaChave") { event ->
    // Só dispara para eventos com esta chave
}

// Registro de evento assíncrono
eventRegistry.registerAsync(PlayerChatEvent::class.java) { future ->
    future.thenApply { event ->
        // Processar assincronamente
        event
    }
}

// Registro global (todas as chaves)
eventRegistry.registerGlobal(SomeKeyedEvent::class.java) { event ->
    // Dispara para todas as chaves
}
```

### Métodos do EventRegistry:

```kotlin
// Registro síncrono
fun <E: IBaseEvent<Void>> register(Class<E>, Consumer<E>): EventRegistration
fun <E: IBaseEvent<Void>> register(EventPriority, Class<E>, Consumer<E>): EventRegistration
fun <K, E: IBaseEvent<K>> register(Class<E>, key: K, Consumer<E>): EventRegistration
fun <K, E: IBaseEvent<K>> registerGlobal(Class<E>, Consumer<E>): EventRegistration

// Registro assíncrono
fun <E: IAsyncEvent<Void>> registerAsync(Class<E>, Function<CompletableFuture<E>, CompletableFuture<E>>): EventRegistration
fun <K, E: IAsyncEvent<K>> registerAsync(Class<E>, key: K, Function<...>): EventRegistration
fun <K, E: IAsyncEvent<K>> registerAsyncGlobal(Class<E>, Function<...>): EventRegistration
```

### Eventos Canceláveis

Muitos eventos implementam `ICancellable`:

```kotlin
eventRegistry.register(PlayerInteractEvent::class.java) { event ->
    if (shouldCancel) {
        event.setCancelled(true)
    }
}
```

### Eventos Comuns

#### Eventos do Jogador (`com.hypixel.hytale.server.core.event.events.player`):

| Evento | Cancelável | Propriedades da Chave |
|--------|-----------|----------------------|
| PlayerConnectEvent | Não | playerRef, player, world, holder |
| PlayerDisconnectEvent | Não | playerRef, disconnectReason |
| PlayerChatEvent | Sim (Async) | sender, targets, content, formatter |
| PlayerInteractEvent | Sim | player, actionType, itemInHand, targetBlock, targetEntity |
| PlayerCraftEvent | Não | player, craftedRecipe, quantity |
| PlayerDeathEvent | Não | player |
| PlayerRespawnEvent | Não | player |

**PlayerConnectEvent:**

```kotlin
eventRegistry.register(PlayerConnectEvent::class.java) { event ->
    val playerRef: PlayerRef = event.playerRef
    val player: Player = event.player
    val world: World = event.world
    event.setWorld(outroMundo)  // Mudar mundo de spawn
}
```

**PlayerChatEvent (Async):**

```kotlin
eventRegistry.registerAsync(PlayerChatEvent::class.java) { future ->
    future.thenApply { event ->
        event.setContent("[Modificado] " + event.content)
        event.setCancelled(false)
        event
    }
}
```

**PlayerInteractEvent:**

```kotlin
eventRegistry.register(PlayerInteractEvent::class.java) { event ->
    val actionType: InteractionType = event.actionType
    val itemInHand: ItemStack = event.itemInHand
    val targetBlock: Vector3i? = event.targetBlock
    val targetEntity: Entity? = event.targetEntity
    event.setCancelled(true)  // Cancelar a interação
}
```

#### Eventos ECS (`com.hypixel.hytale.server.core.event.events.ecs`):

| Evento | Cancelável | Propriedades da Chave |
|--------|-----------|----------------------|
| BreakBlockEvent | Sim | itemInHand, targetBlock, blockType |
| PlaceBlockEvent | Sim | itemInHand, targetBlock, rotation |
| DamageBlockEvent | Sim | itemInHand, targetBlock, blockType, currentDamage, damage |
| UseBlockEvent | Não | interactionType, context, targetBlock, blockType |
| DropItemEvent | Sim | - |
| InteractivelyPickupItemEvent | Sim | itemStack |
| CraftRecipeEvent | Sim | craftedRecipe, quantity |
| ChangeGameModeEvent | Sim | gameMode |
| SwitchActiveSlotEvent | Sim | previousSlot, newSlot, isServerRequest, isClientRequest |
| DiscoverZoneEvent | Não | discoveryInfo |

#### Eventos do Mundo (`com.hypixel.hytale.server.core.universe.world.events`):

- `AddWorldEvent` - Mundo adicionado ao universo
- `RemoveWorldEvent` - Mundo removido do universo
- `StartWorldEvent` - Mundo iniciado
- `AllWorldsLoadedEvent` - Todos os mundos terminaram de carregar
- `ChunkEvent` - Evento base de chunk
- `ChunkPreLoadProcessEvent` - Antes do chunk carregar

#### Eventos do Servidor (`com.hypixel.hytale.server.core.event.events`):

| Evento | Descrição |
|--------|-----------|
| BootEvent | Servidor está iniciando |
| ShutdownEvent | Servidor está desligando |
| PrepareUniverseEvent | Universo se preparando (pode modificar WorldConfigProvider) |

#### Eventos de Permissão (`com.hypixel.hytale.server.core.event.events.permissions`):

- `PlayerGroupEvent` - Jogador adicionado/removido do grupo
- `GroupPermissionChangeEvent` - Permissão do grupo modificada
- `PlayerPermissionChangeEvent` - Permissão do jogador modificada

## ⏰ Agendamento & Tarefas

### Usando HytaleServer.SCHEDULED_EXECUTOR

A maneira principal de agendar tarefas em segundo plano:

```kotlin
import com.hypixel.hytale.server.core.HytaleServer
import java.util.concurrent.TimeUnit

// Agendar uma tarefa única com atraso
HytaleServer.SCHEDULED_EXECUTOR.schedule({
    logger.info("Isso executa após 5 segundos")
}, 5, TimeUnit.SECONDS)

// Agendar uma tarefa repetida
val future = HytaleServer.SCHEDULED_EXECUTOR.scheduleAtFixedRate({
    logger.info("Isso executa a cada segundo")
}, 0, 1, TimeUnit.SECONDS)

// Cancelar a tarefa repetida mais tarde
future.cancel(false)
```

### TaskRegistry

**Pacote:** `com.hypixel.hytale.server.core.task`

Registrar tarefas com seu plugin para limpeza automática:

```kotlin
// No seu plugin
val taskRegistry = getTaskRegistry()

// Registrar uma tarefa CompletableFuture
val task: TaskRegistration = taskRegistry.registerTask(minhaCompletableFuture)

// Registrar uma tarefa ScheduledFuture
val task: TaskRegistration = taskRegistry.registerTask(minhaScheduledFuture)
```

### World.execute() para Segurança de Thread

**IMPORTANTE:** O acesso a componentes deve acontecer na thread do mundo:

```kotlin
val world = Universe.get().defaultWorld ?: return

// CORRETO: Acessar componentes na thread do mundo
world.execute {
    val store = world.entityStore.store
    val timeResource = store.getResource(WorldTimeResource.getResourceType())
    val hour = timeResource.currentHour
}

// Agendar verificações periódicas
HytaleServer.SCHEDULED_EXECUTOR.scheduleAtFixedRate({
    world.execute {
        // Seguro para acessar componentes aqui
        checkAlgo()
    }
}, 0, 1, TimeUnit.SECONDS)
```

## 🔐 Permissões

### PermissionsModule

**Pacote:** `com.hypixel.hytale.server.core.permissions`

```kotlin
// Verificar permissão no jogador
val hasPermission = player.hasPermission("meuPlugin.admin")
val hasPermissionWithDefault = player.hasPermission("meuPlugin.use", true)
```

### HytalePermissions

Constantes de permissão integradas.

### PermissionHolder

**Pacote:** `com.hypixel.hytale.server.core.permissions`

Interface para entidades que podem conter permissões.

### Comandos de Permissão

- `/op add <player>` - Adicionar operador
- `/op remove <player>` - Remover operador
- `/op self` - Operar você mesmo
- `/perm user <player>` - Gerenciar permissões do usuário
- `/perm group <group>` - Gerenciar permissões do grupo
- `/perm test <permission>` - Testar uma permissão

## 🕐 Sistema de Tempo

### WorldTimeResource

**Pacote:** `com.hypixel.hytale.server.core.modules.time`

```kotlin
val timeResourceType = WorldTimeResource.getResourceType()
val timeResource = store.getResource(timeResourceType)

val currentHour: Int = timeResource.currentHour  // 0-23
val gameTime: Instant = timeResource.gameTime
val dayProgress: Float = timeResource.dayProgress  // 0.0-1.0
val sunlightFactor: Double = timeResource.sunlightFactor
val moonPhase: Int = timeResource.moonPhase
```

### Métodos Principais:

- `getCurrentHour(): Int` - Hora atual (0-23)
- `getGameTime(): Instant` - Tempo completo do jogo
- `getGameDateTime(): LocalDateTime` - Data/hora do jogo
- `getDayProgress(): Float` - Progresso através do dia (0-1)
- `getSunlightFactor(): Double` - Nível de luz solar atual
- `getMoonPhase(): Int` - Fase da lua atual
- `setGameTime(Instant, World, Store)` - Definir tempo do jogo
- `setDayTime(Double, World, Store)` - Definir tempo do dia
- `isDayTimeWithinRange(Double, Double): Boolean` - Verificar intervalo de tempo

### Constantes:

- **NANOS_PER_DAY:** `Long`
- **SECONDS_PER_DAY:** `Int`
- **HOURS_PER_DAY:** `Int`
- **DAYS_PER_YEAR:** `Int`
- **DAYTIME_SECONDS:** `Int`
- **NIGHTTIME_SECONDS:** `Int`

## 🧱 Blocos & Itens

### BlockType

**Pacote:** `com.hypixel.hytale.server.core.asset.type.block`

Representa um tipo de bloco.

### ItemType

**Pacote:** `com.hypixel.hytale.server.core.asset.type.item`

Representa um tipo de item.

### ItemStack

Representa um item com quantidade e dados.
## 🎒 Inventário

### ItemStack

**Pacote:** `com.hypixel.hytale.server.core.inventory`

Representa uma pilha de itens com tipo, quantidade e dados.

```kotlin
// Criar pilhas de itens
val stack1 = ItemStack("id_item")
val stack2 = ItemStack("id_item", 64)
val stack3 = ItemStack("id_item", 64, metadata)

// Verificar propriedades
val isEmpty = stack.isEmpty()
val isValid = stack.isValid()
val isBroken = stack.isBroken()
val isUnbreakable = stack.isUnbreakable()
```

### Constantes:

- **EMPTY:** `ItemStack` - Singleton de pilha de item vazia
- **EMPTY_ARRAY:** `ItemStack[]` - Array vazio

### Métodos Principais:

```kotlin
fun getItemId(): String
fun getQuantity(): Int
fun getMetadata(): BsonDocument
fun getDurability(): Double
fun getMaxDurability(): Double
fun isEmpty(): Boolean
fun isValid(): Boolean
fun isBroken(): Boolean
fun isUnbreakable(): Boolean
fun getBlockKey(): String?
fun getItem(): Item?
fun withDurability(Double): ItemStack
fun getOverrideDroppedItemAnimation(): Boolean
fun setOverrideDroppedItemAnimation(Boolean)
```

### Inventory

**Pacote:** `com.hypixel.hytale.server.core.inventory`

Inventário do jogador com múltiplas seções.

### IDs de Seção:

- **HOTBAR_SECTION_ID:** `Int` - Seção da barra de acesso rápido
- **STORAGE_SECTION_ID:** `Int` - Armazenamento principal
- **ARMOR_SECTION_ID:** `Int` - Slots de armadura
- **UTILITY_SECTION_ID:** `Int` - Slots de utilidade
- **TOOLS_SECTION_ID:** `Int` - Seção de ferramentas
- **BACKPACK_SECTION_ID:** `Int` - Mochila

### Capacidades Padrão:

- **DEFAULT_HOTBAR_CAPACITY:** `Short`
- **DEFAULT_UTILITY_CAPACITY:** `Short`
- **DEFAULT_TOOLS_CAPACITY:** `Short`
- **DEFAULT_ARMOR_CAPACITY:** `Short`
- **DEFAULT_STORAGE_ROWS:** `Short`
- **DEFAULT_STORAGE_COLUMNS:** `Short`
- **DEFAULT_STORAGE_CAPACITY:** `Short`

### Constantes:

- **INACTIVE_SLOT_INDEX:** `Byte` - Marcador de slot inativo

### Métodos Principais:

```kotlin
fun markChanged()
fun unregister()
fun moveItem(fromSection: Int, fromSlot: Int, toSection: Int, toSlot: Int, quantity: Int)
fun smartMoveItem(section: Int, slot: Int, quantity: Int, SmartMoveType)
fun takeAll(sectionId: Int): ListTransaction<...>
fun putAll(sectionId: Int): ListTransaction<...>
fun quickStack(sectionId: Int): ListTransaction<...>
```

### ItemContainer

**Pacote:** `com.hypixel.hytale.server.core.inventory.container`

Interface para contêineres de itens (inventários, cofres, etc.)

### Métodos Principais:

- `getSize(): Int` - Tamanho do contêiner
- `getItem(slot: Int): ItemStack?` - Obter item no slot
- `setItem(slot: Int, item: ItemStack?)` - Definir item no slot
- `addItem(item: ItemStack): Boolean` - Adicionar item ao contêiner
- `removeItem(item: ItemStack): Boolean` - Remover item
- `clear()` - Limpar todos os itens

### Tipos de Contêiner

- **SimpleItemContainer** - Implementação básica de contêiner
- **CombinedItemContainer** - Múltiplos contêineres combinados
- **DelegateItemContainer** - Contêiner delegador
- **EmptyItemContainer** - Singleton de contêiner vazio/nulo

### Filtros de Slot

**Pacote:** `com.hypixel.hytale.server.core.inventory.container.filter`

- **SlotFilter** - Interface base do filtro de slot
- **TagFilter** - Filtro por tags de item
- **ArmorSlotAddFilter** - Restrições de slot de armadura
- **ResourceFilter** - Filtro baseado em recurso
- **NoDuplicateFilter** - Prevenir duplicatas

## 💬 Mensagens

### Message

**Pacote:** `com.hypixel.hytale.server.core`

```kotlin
// Texto simples
val msg = Message.raw("Olá, mundo!")

// Com formatação
val styled = Message.raw("Importante!")
    .color("vermelho")
    .bold(true)
    .italic(false)
    .monospace(true)

// Com parâmetros (para localização)
val parameterized = Message.raw("Bem-vindo, {name}!")
    .param("name", "Player123")
    .param("count", 42)
    .param("enabled", true)

// Com link
val linked = Message.raw("Clique aqui")
    .link("https://exemplo.com")

// Inserir outra mensagem
val combined = Message.raw("Prefixo: ").insert(outraMensagem)

// Enviar para jogador
player.sendMessage(msg)

// Transmitir para o mundo
world.sendMessage(msg)

// Transmitir para universo (todos os jogadores)
Universe.get().sendMessage(msg)
```

### Métodos Principais:

```kotlin
// Criação
static fun raw(String): Message
fun Message(FormattedMessage)

// Parâmetros (para strings localizadas)
fun param(key: String, value: String): Message
fun param(key: String, value: Boolean): Message
fun param(key: String, value: Double): Message
fun param(key: String, value: Int): Message
fun param(key: String, value: Long): Message
fun param(key: String, value: Float): Message
fun param(key: String, value: Message): Message

// Formatação
fun bold(Boolean): Message
fun italic(Boolean): Message
fun monospace(Boolean): Message
fun color(String): Message          // Cor por nome
fun color(java.awt.Color): Message  // Cor por RGB

// Links & inserção
fun link(String): Message           // Adicionar URL clicável
fun insert(Message): Message        // Inserir outra mensagem
```

## 🎯 Interações

### Sistema de Interação

**Pacote:** `com.hypixel.hytale.server.core.modules.interaction`

Hytale usa um sistema de interação para lidar com ações do jogador em blocos, entidades e itens.

### Tipos de Interação

#### Interações Sem Alvo (nenhum alvo necessário):

- **SendMessageInteraction** - Enviar uma mensagem
- **RemoveEntityInteraction** - Remover uma entidade
- **ApplyEffectInteraction** - Aplicar um efeito
- **ConditionInteraction** - Lógica condicional
- **SerialInteraction** - Executar interações em sequência
- **ParallelInteraction** - Executar interações em paralelo
- **RepeatInteraction** - Repetir uma interação
- **SelectInteraction** - Selecionar entre opções

#### Interações do Cliente (lado do cliente):

- **ChangeBlockInteraction** - Mudar um bloco
- **DestroyBlockInteraction** - Destruir um bloco
- **PlaceBlockInteraction** - Colocar um bloco
- **UseEntityInteraction** - Usar uma entidade
- **WieldingInteraction** - Relacionado a empunhadura

#### Tipos de Seletor (`interaction.config.selector`):

- **AOECircleSelector** - Círculo de área de efeito
- **AOECylinderSelector** - Cilindro de área de efeito
- **RaycastSelector** - Seleção por raio
- **HorizontalSelector** - Seleção horizontal
- **StabSelector** - Seleção de espadada/empurrão

## 📦 Módulos Integrados

### Sistema de Sono

**Pacote:** `com.hypixel.hytale.builtin.beds.sleep`

#### PlayerSomnolence (Componente)

```kotlin
val somnolenceType = PlayerSomnolence.getComponentType()
val somnolence = player.getComponent(somnolenceType)
val sleepState: PlayerSleep? = somnolence?.getSleepState()
```

#### PlayerSleep (Estados)

```kotlin
// Estados de sono
PlayerSleep.FullyAwake    // Não na cama
PlayerSleep.NoddingOff    // Entrando na cama
PlayerSleep.Slumber       // Completamente dormindo
PlayerSleep.MorningWakeUp // Acordando
```

### Sistema de Clima

**Pacote:** `com.hypixel.hytale.server.core.modules.weather`

### Sistema de Dano

**Pacote:** `com.hypixel.hytale.server.core.modules.entity.damage`

### Sistema de Desova

**Pacote:** `com.hypixel.hytale.server.core.modules.spawning`

### Portais

**Pacote:** `com.hypixel.hytale.builtin.portals`

### NPCs

**Pacote:** `com.hypixel.hytale.builtin.npcs`

### Agricultura

**Pacote:** `com.hypixel.hytale.builtin.adventure.farming`

### Combate

**Pacote:** `com.hypixel.hytale.builtin.combat`

### Crafting

**Pacote:** `com.hypixel.hytale.builtin.crafting`

Sistema de receita e crafting.

### Montarias

**Pacote:** `com.hypixel.hytale.builtin.mounts`

Sistema de montarias e cavalgar.

### Sistema de Fluidos

**Pacote:** `com.hypixel.hytale.builtin.fluid`

Mecânicas de água, lava e outros fluidos.

### Física de Blocos

**Pacote:** `com.hypixel.hytale.builtin.blockphysics`

Blocos caindo, simulação de física.

### Itens Depiouíveis

**Pacote:** `com.hypixel.hytale.builtin.deployables`

Itens/estruturas colocáveis.

### Teleporte

**Pacote:** `com.hypixel.hytale.builtin.teleport`

Sistema de teleportação.

### Parkour

**Pacote:** `com.hypixel.hytale.builtin.parkour`

Mecânicas de movimento parkour.

### Escalada

**Pacote:** `com.hypixel.hytale.builtin.mantling`

Mecânicas de escalada/escalada.

### Deslize de Agachamento

**Pacote:** `com.hypixel.hytale.builtin.crouchslide`

Movimento de deslize.

### Rolamento de Segurança

**Pacote:** `com.hypixel.hytale.builtin.safetyroll`

Redução de dano por queda através de rolamento.

### Geração de Mundo

**Pacote:** `com.hypixel.hytale.builtin.worldgen`
**Pacote:** `com.hypixel.hytale.builtin.hytalegenerator`

Geração procedural de mundo.

### Instâncias

**Pacote:** `com.hypixel.hytale.builtin.instances`

Masmorras/áreas instanciadas.

### Desova de Blocos

**Pacote:** `com.hypixel.hytale.builtin.blockspawner`

Desovas de entidades baseadas em blocos.

### Tick de Bloco

**Pacote:** `com.hypixel.hytale.builtin.blocktick`

Sistema de tick de atualização de bloco.

### Descoberta de Terras

**Pacote:** `com.hypixel.hytale.builtin.landiscovery`

Sistema de descoberta de área/zona.

### Editor de NPC

**Pacote:** `com.hypixel.hytale.builtin.npceditor`

Ferramentas de criação e edição de NPC.

### Editor de Ativos

**Pacote:** `com.hypixel.hytale.builtin.asseteditor`

Sistema de edição de ativos em jogo.

### Ferramentas do Construtor

**Pacote:** `com.hypixel.hytale.builtin.buildertools`

Ferramentas criativas de construção.

### Macro de Comando

**Pacote:** `com.hypixel.hytale.builtin.commandmacro`

Sistema de macro de comando.

### Conjunto de Tags

**Pacote:** `com.hypixel.hytale.builtin.tagset`

Sistema de marcação de entidades/blocos.

### Ambientação

**Pacote:** `com.hypixel.hytale.builtin.ambience`

Ambientação ambiental (sons, partículas).
## 🔢 Utilitários de Matemática

### Vector3d (Precisão dupla)

**Pacote:** `com.hypixel.hytale.math.vector`

```kotlin
val pos = Vector3d(x, y, z)
val length = pos.length()
val normalized = pos.normalize()
val added = pos.add(other)
```

### Vector3f (Precisão flutuante)

```kotlin
val rotation = Vector3f(pitch, yaw, roll)
```

### Vector3i (Inteiro)

```kotlin
val blockPos = Vector3i(x, y, z)
```

### Transform

```kotlin
val transform = Transform(position, rotation, scale)
```

### Classes de Matemática Adicionais

**Pacote:** `com.hypixel.hytale.math`

- **Axis** - Enumeração de eixo (X, Y, Z)
- **Mat4f** - Matriz flutuante 4x4
- **Quatf** - Quaternião (rotação)
- **Vec2f** - Vetor flutuante 2D
- **Vec4f** - Vetor flutuante 4D
- **Range** - Intervalo numérico

### Subpacotes:

- **math.block** - Utilitários de posição de bloco
- **math.hitdetection** - Matemática de detecção de impacto
- **math.raycast** - Utilitários de raycast
- **math.shape** - Definições de forma (caixas, esferas)
- **math.random** - Utilitários aleatórios
- **math.range** - Utilitários de intervalo

## 🌐 Protocolo de Rede

### Pacotes

**Pacote:** `com.hypixel.hytale.protocol.packets`

Categorias comuns de pacotes:

- **packets.player** - Pacotes relacionados ao jogador
- **packets.world** - Atualizações de mundo (incluindo UpdateTime, UpdateTimeSettings)
- **packets.entity** - Atualizações de entidades
- **packets.block** - Mudanças de blocos
- **packets.inventory** - Operações de inventário
- **packets.setup** - Configuração de conexão (incluindo SetTimeDilation)
- **packets.interface_** - Pacotes de UI/interface
- **packets.asseteditor** - Pacotes do editor de ativos

## 🚫 Controle de Acesso

### Sistema de Banimento

**Pacote:** `com.hypixel.hytale.server.core.modules.accesscontrol`

```kotlin
// Comandos integrados
// /ban <player> [reason]
// /unban <player>
```

### Tipos de Banimento:

- **InfiniteBan** - Banimento permanente
- **TimedBan** - Banimento temporário

### Lista Branca

```kotlin
// Comandos integrados
// /whitelist enable
// /whitelist disable
// /whitelist add <player>
// /whitelist remove <player>
// /whitelist list
// /whitelist clear
// /whitelist status
```

## 💡 Melhores Práticas

### Segurança de Thread

Sempre acesse componentes na thread do mundo:

```kotlin
world.execute {
    // Seguro para acessar componentes aqui
    val component = player.getComponent(type)
}
```

### Padrão de Acesso a Recursos

```kotlin
val world = Universe.get().defaultWorld ?: return
val store = world.entityStore.store
val resource = store.getResource(resourceType)
```

### Registro de Evento

```kotlin
override fun start() {
    eventRegistry.register(PlayerConnectEvent::class.java) { event ->
        // Manipular evento
    }
}
```

### Execução de Comando

```kotlin
fun executeAsConsole(command: String) {
    val sender = object : CommandSender {
        override fun getDisplayName() = "MeuPlugin"
        override fun getUuid() = UUID(0, 0)
        override fun sendMessage(msg: Message) { }
        override fun hasPermission(p: String) = true
        override fun hasPermission(p: String, d: Boolean) = true
    }
    CommandManager.get().handleCommand(sender, command)
}
```

## 📋 Comandos Integrados

### Comandos de Tempo

```
/time <day|night|noon|midnight|sunrise|sunset>  - Definir hora do dia
/time set <hour>                                 - Definir hora específica (0-23)
/time query                                      - Consultar tempo atual
```

### Comandos de Modo de Jogo

```
/gamemode <survival|creative|spectator|adventure> [player]  - Definir modo de jogo
/gm <s|c|sp|a> [player]                                     - Atalho
```

### Comandos de Teleporte

```
/tp <player> <target>               - Teleportar jogador para alvo
/tp <player> <x> <y> <z>           - Teleportar para coordenadas
/tphere <player>                    - Teleportar jogador para você
```

### Gerenciamento de Jogadores

```
/kick <player> [reason]             - Expulsar um jogador
/ban <player> [reason]              - Banir um jogador
/unban <player>                     - Desbanir um jogador
/op add <player>                    - Tornar jogador operador
/op remove <player>                 - Remover status de operador
/op self                            - Operar você mesmo (se permitido)
```

### Comandos da Lista Branca

```
/whitelist enable                   - Ativar lista branca
/whitelist disable                  - Desativar lista branca
/whitelist add <player>             - Adicionar jogador à lista branca
/whitelist remove <player>          - Remover da lista branca
/whitelist list                     - Listar jogadores na lista branca
/whitelist clear                    - Limpar lista branca
/whitelist status                   - Mostrar status da lista branca
```

### Comandos de Permissão

```
/perm user <player> add <permission>     - Adicionar permissão ao usuário
/perm user <player> remove <permission>  - Remover permissão
/perm group <group> add <permission>     - Adicionar permissão ao grupo
/perm group <group> remove <permission>  - Remover do grupo
/perm test <permission>                  - Testar se você tem permissão
```

### Comandos de Mundo

```
/world list                         - Listar todos os mundos
/world tp <world>                   - Teleportar para o mundo
/world create <name>                - Criar novo mundo
/world remove <name>                - Remover mundo
```

### Comandos de Item

```
/give <player> <item> [quantity]    - Dar itens ao jogador
/clear <player> [item]              - Limpar inventário
```

### Comandos de Entidade

```
/summon <entity> [x] [y] [z]        - Desova entidade
/kill <entity|@e|@a|@p>             - Matar entidades
```

### Comandos de Clima

```
/weather clear                      - Limpar clima
/weather rain                       - Fazer chover
/weather storm                      - Iniciar tempestade
```

### Comandos do Servidor

```
/stop                               - Parar o servidor
/save-all                           - Salvar todos os mundos
/reload                             - Recarregar plugins
```

## 🗺️ Sistema de Aventura

### Quests

**Pacote:** `com.hypixel.hytale.builtin.adventure.quests`

Sistema de quest para criar conteúdo narrativo.

### Diálogos

**Pacote:** `com.hypixel.hytale.builtin.adventure.dialogues`

Sistema de diálogo NPC.

### Agricultura

**Pacote:** `com.hypixel.hytale.builtin.adventure.farming`

Mecânicas de crescimento de colheitas e agricultura.

### Objetivos

**Pacote:** `com.hypixel.hytale.builtin.adventure.objectives`

Objetivos de quest e rastreamento.

## 🎨 Sistema de UI

### Páginas

**Pacote:** `com.hypixel.hytale.server.core.entity.entities.player.pages`

Páginas de UI personalizadas para jogadores.

```kotlin
val pageManager = player.getPageManager()
// Usar para mostrar páginas de UI personalizadas aos jogadores
```

### Janelas

**Pacote:** `com.hypixel.hytale.server.core.entity.entities.player.windows`

Gerenciamento de janelas para contêineres de UI.

```kotlin
val windowManager = player.getWindowManager()
// Gerenciar janelas de inventário, UIs de crafting, etc.
```

### HUD

**Pacote:** `com.hypixel.hytale.server.core.entity.entities.player.hud`

Gerenciamento de HUD para elementos de UI personalizados.

```kotlin
val hudManager = player.getHudManager()
// Adicionar elementos HUD personalizados
```

### Construtor de UI

**Pacote:** `com.hypixel.hytale.server.core.ui.builder`

- **UICommandBuilder** - Construir comandos de UI
- **UIEventBuilder** - Construir manipuladores de eventos de UI

## 🔐 Codecs & Serialização

**Pacote:** `com.hypixel.hytale.codec`

Hytale usa um sistema de codec para serialização/desserialização.

### BuilderCodec

```kotlin
// Definir um codec para sua classe de configuração
companion object {
    val CODEC: BuilderCodec<MinhaConfig> = BuilderCodec.builder(::MinhaConfig)
        .field("name", MinhaConfig::name, Codec.STRING)
        .field("count", MinhaConfig::count, Codec.INT)
        .build()
}
```

### Codecs Comuns

- **Codec.STRING** - Codec de string
- **Codec.INT** - Codec de inteiro
- **Codec.LONG** - Codec de long
- **Codec.FLOAT** - Codec de float
- **Codec.DOUBLE** - Codec de double
- **Codec.BOOLEAN** - Codec de booleano
- **Codec.UUID** - Codec de UUID

## 📚 Índice Completo de Pacotes

### Pacotes Principais

| Pacote | Descrição |
|--------|-----------|
| com.hypixel.hytale.server.core | Classes principais do servidor |
| com.hypixel.hytale.server.core.universe | Universo, Mundo, PlayerRef |
| com.hypixel.hytale.server.core.entity | Sistema de entidades |
| com.hypixel.hytale.server.core.command | Sistema de comandos |
| com.hypixel.hytale.server.core.event | Sistema de eventos |
| com.hypixel.hytale.server.core.modules | Módulos do servidor |
| com.hypixel.hytale.server.core.plugin | API de Plugins |
| com.hypixel.hytale.server.core.inventory | Sistema de inventário |
| com.hypixel.hytale.server.core.permissions | Permissões |
| com.hypixel.hytale.server.core.task | Agendamento de tarefas |

### Sistema de Componentes

| Pacote | Descrição |
|--------|-----------|
| com.hypixel.hytale.component | Sistema de componentes ECS |
| com.hypixel.hytale.component.system | Sistemas ECS |

### Módulos Integrados

| Pacote | Descrição |
|--------|-----------|
| com.hypixel.hytale.builtin.beds | Sono & ressurreição |
| com.hypixel.hytale.builtin.combat | Sistema de combate |
| com.hypixel.hytale.builtin.crafting | Sistema de crafting |
| com.hypixel.hytale.builtin.npcs | Sistema de NPC |
| com.hypixel.hytale.builtin.portals | Sistema de portais |
| com.hypixel.hytale.builtin.teleport | Teleportação |
| com.hypixel.hytale.builtin.mounts | Sistema de montarias |
| com.hypixel.hytale.builtin.fluid | Mecânicas de fluidos |
| com.hypixel.hytale.builtin.blockphysics | Física de blocos |
| com.hypixel.hytale.builtin.worldgen | Geração de mundo |
| com.hypixel.hytale.builtin.instances | Áreas instanciadas |
| com.hypixel.hytale.builtin.adventure | Conteúdo de aventura |

### Utilitários

| Pacote | Descrição |
|--------|-----------|
| com.hypixel.hytale.math | Utilitários de matemática |
| com.hypixel.hytale.math.vector | Vetores (Vector3d, Vector3f, Vector3i) |
| com.hypixel.hytale.protocol | Protocolo de rede |
| com.hypixel.hytale.codec | Codecs de serialização |
| com.hypixel.hytale.event | Framework de eventos |
| com.hypixel.hytale.logger | Logging |

---


# RabbitMQ Learning Notes

## 1. Introduction to Message-Based Systems

### What is a Message-Based System?
- A message broker sits between services instead of direct RPC (Remote Procedure Call) communication
- Services communicate by sending messages through the broker rather than calling each other directly

### Advantages of Message-Based Systems
- Sender doesn't need to know receiver's location
- Multiple receivers can receive the same message without sender changes
- Messages can be queued if processing is slow
- If receiving service is down, messages won't be lost
- Services can subscribe to messages dynamically
- Decouples system components for flexibility

### Disadvantages
- Communication is asynchronous - no immediate response
- Message broker becomes a critical component (can be mitigated with clustering)
- Potential increase in network traffic

### Why RabbitMQ?
- Mature and well-supported system
- Supports multiple messaging protocols (AMQP 0-9-1, STOMP, MQTT, RabbitMQ Streams, AMQP 1.0)
- Client libraries for most programming languages
- Includes management UI for configuration and monitoring
- Tracing capabilities for debugging
- Plugin support for extending functionality
- Free and open source with optional commercial support
- Enterprise-grade features: clustering, high availability queues, streaming

---

## 2. Overview of RabbitMQ Architecture

### AMQ Model Components
1. **Publisher (Producer)**: Application that sends messages
2. **Exchange**: Receives messages from publisher and routes them to queues
3. **Routing Key**: Optional key sent with message to help route it
4. **Bindings**: Rules that determine which queue receives a message
5. **Queue**: Holds messages until consumed
6. **Consumer**: Receiving application that subscribes to queue
7. **Message Acknowledgement**: Consumer confirms message receipt, broker deletes it from queue

### Message Flow
Publisher → Exchange → Queues (via Bindings) → Consumer → Acknowledgement

### Configuration Options
- **Durable**: Exchange/Queue survives broker restart (messages don't persist unless configured)
- **Transient**: Deleted when broker restarts
- **Auto-delete**: Automatically removed when last consumer disconnects
- **Persistence**: Requires explicit configuration; by default messages kept in memory and lost on restart

---

## 3. Exchange Types

### 1. Direct Exchange
- Routes messages to queues with **matching routing key**
- Example: Message with routing key `customer.purchase` only goes to queues bound with `customer.purchase`
- Best for: Simple scenarios without many exchanges/bindings

### 2. Fanout Exchange
- Routes message copies to **all bound queues**
- Routing key is ignored
- Use cases: Global notifications, leaderboard updates, configuration change notifications

### 3. Topic Exchange
- Routes based on **patterns in routing key**
- Pattern matching symbols:
  - `#` = matches zero or more words
  - `*` = matches exactly one word
- Example: Message `customer.purchase.canceled` matches binding pattern `customer.purchase.#`
- Best for: Dynamic routing keys and selective message delivery at scale

### 4. Headers Exchange
- Ignores routing key, matches based on **message headers**
- Binding arguments:
  - `x-match = all`: All headers must match
  - `x-match = any`: At least one header must match
- Best for: Special filtering requirements

### Load Balancing
- RabbitMQ load balances between consumers, not queues
- Multiple consumers on same queue receive messages sequentially

### Choosing Exchange Type
- **Fanout**: Messages to all consumers
- **Direct**: Simple scenarios
- **Topic**: Scaling systems with categorization/filtering needed
- **Headers**: Special filtering mechanisms required

---

## 4. RabbitMQ Installation

### Supported Platforms
- Linux, Windows, Mac
- Cloud platforms (CloudAMQP recommended for managed RabbitMQ service)
- Docker, Kubernetes, Chef, Puppet

### Installation Methods

#### Windows (using Chocolatey) install chocolatey if its not present
```bash
choco install rabbitmq -y
```

#### Mac (using Homebrew)
```bash
brew install rabbitmq
```

#### Linux
Follow RabbitMQ website instructions based on distribution

### Verify Installation
- Open browser and navigate to `http://localhost:15672`
- Should see RabbitMQ Management UI login screen

### Mac Installation Output
- Installed: RabbitMQ 4.3.0
- Management UI: http://localhost:15672
- Start service: `brew services start rabbitmq`
- Alternative run: `CONF_ENV_FILE="/opt/homebrew/etc/rabbitmq/rabbitmq-env.conf" /opt/homebrew/opt/rabbitmq/sbin/rabbitmq-server`
- Dependencies installed: openssl@3, m4, libtool, unixodbc, libpng, wxwidgets@3.2, erlang


Full output for my reference:
```bash
Last login: Sun May 17 15:34:41 on ttys000
neeharika@Neeharika-MacBook-Air ~ % brew install rabbitmq
==> Auto-updating Homebrew...
Adjust how often this is run with `$HOMEBREW_AUTO_UPDATE_SECS` or disable with
`$HOMEBREW_NO_AUTO_UPDATE=1`. Hide these hints with `$HOMEBREW_NO_ENV_HINTS=1` (see `man brew`).
==> Auto-updated Homebrew!
Updated 2 taps (homebrew/core and homebrew/cask).
==> New Formulae
arf: Modern R console with syntax highlighting and fuzzy search
backplane-cli: CLI for interacting with the OpenShift Backplane API
cargo-insta: Snapshot testing CLI for Rust
committed: Nitpicking commit history since beabf39
crit: Your feedback loop with the agent: review plans and code locally
cutadapt: Removes adapter sequences from sequencing reads
dexter-lsp: Elixir LSP optimized for large codebases
fallow: Codebase intelligence for TypeScript and JavaScript
freesasa: Solvent Accessible Surface Area calculations
gascity: Orchestration-builder SDK for multi-agent coding workflows
ginkgo: High-performance numerical linear algebra software package
go-hass-agent: Native Home Assistant agent for desktop/laptop devices
hermes-agent: Self-improving AI agent that creates skills from experience
hexapoda: Colorful modal hex editor
iqtree3: Phylogenetics by maximum likelihood
lavinmq: Message broker implementing the AMQP 0-9-1 and MQTT protocols
mado: Fast Markdown linter written in Rust
marmot: Open-source data catalog exposing metadata to AI agents
nettle@3: Low-level cryptographic library
opendoor: CLI for web reconnaissance, directory discovery, and exposure assessment
osdctl: CLI tool for managed OpenShift clusters
paml: Phylogenetic analyses of DNA or protein sequences using maximum likelihood
phpantom-lsp: Fast PHP language server written in Rust
plutosvg: Tiny SVG rendering library in C
skm: Simple and powerful SSH keys manager
smlnj: Compiler and programming system for Standard ML
sol2: C++ <-> Lua API wrapper with advanced features and top notch performance
stellar-xdr: Stellar command-line tool for encoding/decoding XDR for the Stellar network
tinyice: Modern, all-in-one Icecast-compatible audio/video streaming server
vcfanno: Annotate a VCF with other VCFs/BEDs/tabixed files
vtzero: Minimalist vector tile decoder and encoder in C++
zapp: Flash ZSA keyboards from your terminal

You have 8 outdated formulae installed.

==> Fetching downloads for: rabbitmq
✔︎ Bottle Manifest rabbitmq (4.3.0)                   Downloaded   19.6KB/ 19.6KB
✔︎ Bottle Manifest openssl@3 (3.6.2)                  Downloaded   12.0KB/ 12.0KB
✔︎ Bottle Manifest ca-certificates (2026-05-14)       Downloaded    1.7KB/  1.7KB
✔︎ Bottle Manifest m4 (1.4.21)                        Downloaded    9.5KB/  9.5KB
✔︎ Bottle Manifest libtool (2.5.4)                    Downloaded   13.8KB/ 13.8KB
✔︎ Bottle Manifest unixodbc (2.3.14)                  Downloaded   10.2KB/ 10.2KB
✔︎ Bottle Manifest libpng (1.6.58)                    Downloaded    8.6KB/  8.6KB
✔︎ Bottle ca-certificates (2026-05-14)                Downloaded  112.1KB/112.1KB
✔︎ Bottle Manifest wxwidgets@3.2 (3.2.10)             Downloaded   41.3KB/ 41.3KB
✔︎ Bottle Manifest erlang (28.5)                      Downloaded   52.1KB/ 52.1KB
✔︎ Bottle m4 (1.4.21)                                 Downloaded  282.7KB/282.7KB
✔︎ Bottle libtool (2.5.4)                             Downloaded    1.1MB/  1.1MB
✔︎ Bottle unixodbc (2.3.14)                           Downloaded  593.8KB/593.8KB
✔︎ Bottle libpng (1.6.58)                             Downloaded  459.8KB/459.8KB
✔︎ Bottle wxwidgets@3.2 (3.2.10)                      Downloaded    8.6MB/  8.6MB
✔︎ Bottle openssl@3 (3.6.2)                           Downloaded   10.9MB/ 10.9MB
✔︎ Bottle rabbitmq (4.3.0)                            Downloaded   25.6MB/ 25.6MB
✔︎ Bottle erlang (28.5)                               Downloaded   88.9MB/ 88.9MB
==> Installing dependencies for rabbitmq: openssl@3, m4, libtool, unixodbc, libpng, wxwidgets@3.2 and erlang
==> Installing rabbitmq dependency: openssl@3
==> Pouring openssl@3--3.6.2.arm64_tahoe.bottle.tar.gz
🍺  /opt/homebrew/Cellar/openssl@3/3.6.2: 7,627 files, 37.6MB
==> Installing rabbitmq dependency: m4
==> Pouring m4--1.4.21.arm64_tahoe.bottle.tar.gz
🍺  /opt/homebrew/Cellar/m4/1.4.21: 14 files, 817.0KB
==> Installing rabbitmq dependency: libtool
==> Pouring libtool--2.5.4.arm64_tahoe.bottle.tar.gz
🍺  /opt/homebrew/Cellar/libtool/2.5.4: 76 files, 4.1MB
==> Installing rabbitmq dependency: unixodbc
==> Pouring unixodbc--2.3.14.arm64_tahoe.bottle.tar.gz
🍺  /opt/homebrew/Cellar/unixodbc/2.3.14: 48 files, 2.4MB
==> Installing rabbitmq dependency: libpng
==> Pouring libpng--1.6.58.arm64_tahoe.bottle.tar.gz
🍺  /opt/homebrew/Cellar/libpng/1.6.58: 28 files, 1.4MB
==> Installing rabbitmq dependency: wxwidgets@3.2
==> Pouring wxwidgets@3.2--3.2.10.arm64_tahoe.bottle.tar.gz
🍺  /opt/homebrew/Cellar/wxwidgets@3.2/3.2.10: 859 files, 28.7MB
==> Installing rabbitmq dependency: erlang
==> Pouring erlang--28.5.arm64_tahoe.bottle.tar.gz
🍺  /opt/homebrew/Cellar/erlang/28.5: 7,334 files, 244.3MB
==> Installing rabbitmq
==> Pouring rabbitmq--4.3.0.all.bottle.tar.gz
==> Caveats
Management UI: http://localhost:15672
Homebrew-specific docs: https://rabbitmq.com/install-homebrew.html

To start rabbitmq now and restart at login:
  brew services start rabbitmq
Or, if you don't want/need a background service you can just run:
  CONF_ENV_FILE="/opt/homebrew/etc/rabbitmq/rabbitmq-env.conf" /opt/homebrew/opt/rabbitmq/sbin/rabbitmq-server
==> Summary
🍺  /opt/homebrew/Cellar/rabbitmq/4.3.0: 1,655 files, 32.7MB
==> Running `brew cleanup rabbitmq`...
Disable this behaviour by setting `HOMEBREW_NO_INSTALL_CLEANUP=1`.
Hide these hints with `HOMEBREW_NO_ENV_HINTS=1` (see `man brew`).
==> Caveats
==> rabbitmq
Management UI: http://localhost:15672
Homebrew-specific docs: https://rabbitmq.com/install-homebrew.html

To start rabbitmq now and restart at login:
  brew services start rabbitmq
Or, if you don't want/need a background service you can just run:
  CONF_ENV_FILE="/opt/homebrew/etc/rabbitmq/rabbitmq-env.conf" /opt/homebrew/opt/rabbitmq/sbin/rabbitmq-server
neeharika@Neeharika-MacBook-Air ~ % 
```
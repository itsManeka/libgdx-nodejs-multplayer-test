# 🎮 libGDX Node.js Multiplayer Game

Um jogo multiplayer em tempo real desenvolvido com libGDX (Java) e Node.js, utilizando Socket.IO para comunicação entre clientes e servidor.

## 📋 Sobre o Projeto

Este é um projeto de demonstração que implementa um jogo multiplayer simples onde vários jogadores podem se conectar ao servidor e ver uns aos outros em tempo real. Os jogadores controlam naves espaciais que se movem horizontalmente pela tela.

### ✨ Funcionalidades

- ✅ Conexão multiplayer em tempo real via WebSockets (Socket.IO)
- ✅ Sincronização de posição dos jogadores
- ✅ Detecção de novos jogadores conectando
- ✅ Remoção automática de jogadores desconectados
- ✅ Controle por teclado (setas esquerda/direita)
- ✅ Suporte para múltiplas plataformas (Desktop, Android, iOS)

## 🛠️ Tecnologias Utilizadas

### Backend
- **Node.js** - Runtime JavaScript
- **Express** - Framework web
- **Socket.IO** - Comunicação em tempo real

### Frontend/Cliente
- **libGDX** - Framework de desenvolvimento de jogos em Java
- **Socket.IO Client** - Cliente WebSocket
- **Gradle** - Gerenciamento de dependências e build

## 📦 Pré-requisitos

- **Node.js** (v12 ou superior)
- **Java Development Kit (JDK)** (v8 ou superior)
- **Gradle** (incluído via wrapper)

## 🚀 Como Executar

### 1. Servidor Node.js

```bash
# Navegue até a pasta do servidor
cd server

# Instale as dependências
npm install

# Inicie o servidor
node index.js
```

O servidor estará rodando na porta **8080**.

### 2. Cliente libGDX

#### Desktop

```bash
# Na raiz do projeto
./gradlew desktop:run
```

#### Android

```bash
# Conecte um dispositivo Android ou inicie um emulador
./gradlew android:installDebug android:run
```

#### iOS

```bash
./gradlew ios:launchIPhoneSimulator
```

## 📁 Estrutura do Projeto

```
.
├── server/                 # Servidor Node.js
│   ├── index.js           # Lógica do servidor Socket.IO
│   └── package.json       # Dependências do servidor
│
├── core/                  # Código core do jogo (compartilhado)
│   └── src/
│       └── com/multplayergame/
│           ├── game/
│           │   └── Multplayer.java    # Classe principal do jogo
│           └── sprite/
│               └── PlayerShip.java    # Classe da nave do jogador
│
├── desktop/               # Launcher para Desktop
├── android/               # Projeto Android
├── ios/                   # Projeto iOS
└── build.gradle          # Configuração de build principal
```

## 🎮 Como Jogar

1. Inicie o servidor Node.js
2. Lance o cliente do jogo (Desktop, Android ou iOS)
3. Use as **setas do teclado** (←/→) ou toque na tela (mobile) para mover sua nave
4. Abra múltiplas instâncias do cliente para ver o multiplayer em ação!

## 🔧 Configuração do Servidor

Por padrão, o cliente está configurado para se conectar a:

```java
socket = IO.socket("https://server-multiplayer-test.herokuapp.com/");
```

Para usar um servidor local, altere a URL em `Multplayer.java` (linha 144):

```java
socket = IO.socket("http://localhost:8080");
```

## 🐛 Problemas Conhecidos

- A sincronização de posição poderia ser melhorada com interpolação
- Não há sistema de salas ou matchmaking

## 👤 Autor

**Emanuel Dias**

## 🤝 Contribuindo

Contribuições, issues e feature requests são bem-vindos!

---

⭐ Se este projeto te ajudou, considere dar uma estrela!

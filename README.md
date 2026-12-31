# 📱 Projeto Lista de Contatos

Aplicação mobile de gerenciamento de contatos desenvolvida com **React Native, Expo e TypeScript**. O projeto permite cadastrar, visualizar, editar e remover contatos, além de realizar simulações de chamadas telefônicas diretamente pela aplicação.

Desenvolvido como atividade avaliativa (AVP1) da disciplina de **Desenvolvimento para Dispositivos Móveis**.

Disponível para navegadores em dispositivos móveis e desktop.

## ✨ Funcionalidades

### 👥 Gerenciamento de contatos

- Listagem dos contatos cadastrados pelo usuário.
- Cadastro de novos contatos com nome e número de telefone.
- Possibilidade de adicionar uma foto de perfil ao contato.
- Edição das informações dos contatos existentes.
- Remoção de contatos cadastrados.
- Identificação visual dos contatos por meio de fotos ou iniciais do nome.
- Validação para impedir o cadastro de contatos com nomes ou números de telefone duplicados.

### 🔎 Pesquisa e filtros

- Pesquisa de contatos por meio de um campo de busca.
- Filtro para organizar os contatos pelos mais recentes.
- Filtro para organizar os contatos pelos mais antigos.
- Opção para remover os filtros e retornar à listagem original.

### 📞 Simulação de chamadas

- Possibilidade de iniciar uma ligação simulada para um contato.
- Exibição das informações do contato durante a chamada.
- Exibição de um temporizador para acompanhar a duração da chamada.
- Encerramento da chamada por meio de um botão específico.
- Representação visual dos estados da chamada.

### 💾 Armazenamento local

- Utilização do AsyncStorage para armazenar os contatos no dispositivo.
- Persistência dos dados entre diferentes execuções da aplicação.
- Gerenciamento dos registros localmente, sem necessidade de um backend ou banco de dados externo.

## 🖼️ Demonstração da aplicação

### 📋 Lista de contatos

Tela principal da aplicação, responsável por apresentar os contatos cadastrados, seus respectivos nomes, números de telefone e imagens de perfil.

Também disponibiliza acesso à pesquisa, aos filtros e às opções de gerenciamento de cada contato.

### 🔍 Filtros de contatos

Permite organizar a listagem de acordo com a ordem de cadastro dos contatos.

### ➕ Cadastro de contato

Tela destinada ao cadastro de novos contatos, permitindo informar o nome, o número de telefone e, opcionalmente, selecionar uma foto de perfil.

### ✏️ Edição e remoção

Menu de opções disponibilizado individualmente para cada contato, permitindo editar suas informações ou removê-lo da lista.

### 📲 Chamada em andamento

Interface apresentada durante a simulação de uma ligação, exibindo o nome, a foto ou inicial do contato, seu número de telefone e o tempo decorrido da chamada.

### ☎️ Chamada encerrada

Representação visual da chamada após seu encerramento, indicando o estado final da simulação.

## 🛠️ Tecnologias utilizadas

### 📦 Principais tecnologias

| Tecnologia | Finalidade |
|---|---|
| React Native | Desenvolvimento da interface mobile. |
| Expo SDK 54 | Ambiente e ferramentas para desenvolvimento e execução da aplicação. |
| TypeScript | Tipagem estática e maior segurança no desenvolvimento. |
| Expo Router | Gerenciamento da navegação e das rotas. |
| React 19 | Construção da interface por componentes. |

### 🧰 Bibliotecas e dependências

| Biblioteca | Finalidade |
| ---: | :--- |
| @react-native-async-storage/async-storage | Armazenamento persistente dos contatos. |
| @expo/vector-icons | Utilização de ícones na interface. |
| expo-image-picker | Seleção de imagens para os contatos. |
| expo-image | Exibição e gerenciamento de imagens. |
| expo-av | Recursos de áudio e vídeo. |
| expo-linear-gradient | Aplicação de gradientes. |
| expo-font | Carregamento de fontes personalizadas. |
| expo-haptics | Recursos de interação tátil. |
| react-native-reanimated | Animações e interações visuais. |
| react-native-gesture-handler | Gerenciamento de gestos. |
| react-native-safe-area-context | Tratamento das áreas seguras da tela. |
| react-native-screens | Otimização das telas de navegação. |
| react-native-svg | Renderização de elementos SVG. |
| react-native-web | Compatibilidade com navegadores. |
| ESLint | Análise estática e padronização do código. |

## 📋 Pré-requisitos

Antes de executar o projeto, certifique-se de possuir:

- [Node.js](https://nodejs.org/) instalado.
- npm (gerenciador de pacotes incluído na instalação do Node.js).
- [Expo Go](https://expo.dev/go) instalado no dispositivo móvel, caso queira executar a aplicação em um celular.
- Emulador Android ou simulador iOS, caso prefira executar a aplicação em um ambiente virtual.

**Observação:** utilize uma versão do Expo Go compatível com o Expo SDK 54.

## 🚀 Como executar o projeto

### 1. Clonar o repositório

```bash
git clone https://github.com/Leony76/projeto-lista-de-contatos
```

### 2. Acessar a pasta do projeto

```bash
cd projeto-lista-de-contatos
```

### 3. Instalar as dependências

```bash
npm install
```

### 4. Iniciar a aplicação

```bash
npm start
```

Após a inicialização, o Expo apresentará um QR Code no terminal ou na interface do Expo Dev Tools.

Para executar no celular, abra o Expo Go e escaneie o QR Code apresentado.

### 📱 Executando em diferentes plataformas

Também é possível iniciar a aplicação diretamente na plataforma desejada:

**Android:**

```bash
npm run android
```

**iOS:**

```bash
npm run ios
```

**Web:**

```bash
npm run web
```

> A execução no simulador iOS requer um ambiente compatível com as ferramentas de desenvolvimento da Apple. A versão Web utiliza o React Native Web.

## 🐳 Docker

Este projeto não possui configuração Docker, pois consiste exclusivamente em uma aplicação frontend desenvolvida com React Native e Expo.

Como não existem serviços independentes, como backend ou banco de dados externo, não há necessidade de utilizar containers para executar a aplicação.

A instalação das dependências pelo npm e a execução por meio do Expo CLI são suficientes.

## 🧹 Scripts disponíveis

Os seguintes comandos estão definidos no `package.json`:

| Comando | Descrição |
|---|---|
| `npm start` | Inicia o servidor de desenvolvimento do Expo. |
| `npm run android` | Inicia a aplicação no Android. |
| `npm run ios` | Inicia a aplicação no iOS. |
| `npm run web` | Inicia a aplicação no navegador. |
| `npm run lint` | Executa a análise estática do código com ESLint. |
| `npm run reset-project` | Executa o script de redefinição da estrutura inicial do projeto. |

## 📂 Estrutura do projeto

A aplicação utiliza Expo Router para organizar suas rotas e componentes.

Uma organização sugerida para os arquivos é:

```text
projeto-lista-de-contatos/
│
├── app/                    # Rotas e telas da aplicação
│
├── components/             # Componentes reutilizáveis
│
├── services/               # Serviços e operações de armazenamento
│
├── constants/              # Constantes e configurações
│
├── hooks/                  # Hooks personalizados
│
├── assets/                 # Imagens, fontes e outros recursos
│
├── docs/
│   └── images/             # Capturas de tela para o README
│
├── scripts/                # Scripts auxiliares
│
├── app.json                # Configurações do Expo
├── package.json            # Dependências e scripts
├── tsconfig.json           # Configurações do TypeScript
└── README.md               # Documentação do projeto
```

*Observação: a estrutura acima é uma referência de organização. Os diretórios devem corresponder à estrutura efetivamente utilizada no repositório.*

## 🎓 Objetivo acadêmico

O projeto foi desenvolvido com o objetivo de aplicar conhecimentos relacionados ao desenvolvimento de aplicações para dispositivos móveis, utilizando React Native e Expo.

A atividade contempla conceitos como:

- Desenvolvimento de interfaces mobile.
- Componentização e reutilização de código.
- Gerenciamento de estados.
- Navegação entre telas.
- Manipulação de dados.
- Operações de CRUD (Create, Read, Update e Delete).
- Armazenamento persistente local.
- Interação com recursos do dispositivo.

---

**Projeto desenvolvido para fins acadêmicos — AVP1 | Desenvolvimento para Dispositivos Móveis.**

## 👨‍💻 Autor

### Leony Leandro Barros

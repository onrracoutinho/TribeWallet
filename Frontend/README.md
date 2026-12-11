# 📱 README - TribeWallet Mobile

## 🚀 Pré-requisitos

Antes de começar, instale:

-   **Node.js** (versão 22.13.0 ou superior — exigido pelo projeto)
    
-   **npm** (vem junto com o Node)
    
-   **Git** para clonar o repositório
    
-   **Android Studio** com o **Android SDK** (para emulador ou build nativo)
    
-   Aplicativo **Expo Go** no celular (Android) — opcional, para testar sem build nativo
    
-   Um dispositivo/emulador **Android** para executar o app
    
-   A **API do TribeWallet rodando localmente** (veja o `Backend/README.md`) — o app consome a API em `http://localhost:5049`
    

Este projeto é **Expo SDK 58** com **React Native 0.88.1** e **React 19.3.1**.

## 📂 Clonando o projeto

Este projeto faz parte de um monorepo — o app mobile está na pasta `Frontend/`. Clone o repositório completo:

```bash
git clone https://github.com/onrracoutinho/TribeWallet.git
cd TribeWallet/Frontend
```

ou, caso prefira via SSH:

```bash
git clone git@github.com:onrracoutinho/TribeWallet.git
cd TribeWallet/Frontend
```

## ⚙️ Configuração do ambiente

1.  Instale as dependências:
    
    bash
    
    ```
    npm install
    
    ```
    
2.  Crie o arquivo de configuração da API. Ele é **obrigatório** e não é versionado (está no `.gitignore`):
    
    bash
    
    ```
    # crie o arquivo Frontend/src/config/environment.ts
    ```
    
    Com este conteúdo:
    
    ts
    
    ```
    export const environment = {
      apiUrl: 'http://localhost:5049',
      requestTimeoutMs: 15000,
    };
    ```
    
3.  Ajuste a `apiUrl` conforme onde a API está rodando:
    
    -   **Emulador Android**: use `http://10.0.2.2:5049` (o `10.0.2.2` é o `localhost` da sua máquina visto de dentro do emulador)
        
    -   **Celular físico via Expo Go**: use o IP da sua máquina na rede local, ex.: `http://192.168.0.15:5049`
        
    -   **API remota**: use a URL pública da API
        
4.  No celular físico, o app **não acessa a rede local** sem permissão. O Makefile resolve isso:
    
    bash
    
    ```
    make permissao
    
    ```
    

> ⚠️ Sem o arquivo `src/config/environment.ts` o projeto **não compila** — o `apiClient` importa `environment.apiUrl` em todos os requests.

> 🔎 O app depende 100% da API: não há modo offline. Suba o backend antes de testar (instruções em `Backend/README.md`).

## ▶️ Executando o app

### No celular físico com Expo Go (caminho mais rápido)

bash

```
npm start

```

-   O terminal mostra um **QR Code** — aponte a câmera do celular (Android) para ele, ou abra o Expo Go e escaneie
    
-   O app carrega no Expo Go e conecta na API configurada no passo 3
    

### No emulador Android

Em um terminal, suba o emulador Pixel 9a:

bash

```
make device pixel9a

```

Em outro terminal, instale e rode:

bash

```
make mobile-run

```

Ou, se preferir os comandos npm diretamente:

bash

```
npm run android

```

-   `npm run android` usa `expo run:android` e gera um **dev client** nativo — necessário quando algum módulo nativo não está disponível no Expo Go
    
-   O build completo leva alguns minutos na primeira vez (Gradle baixa dependências)
    

### Deep links (convites)

O app registra o scheme `tribewallet://`. Um convite de grupo abre direto na tela do grupo:

```
tribewallet://convite/{token}

```

Se o usuário não estiver logado, o token é guardado e o convite é retomado após o login.

## 🧪 Testando

A suíte de testes usa **Jest 30** + **Testing Library** e cobre services (contra um mock do backend), stores, componentes, telas, formatação/datas, i18n e um fluxo completo de integração.

bash

```
make test

```

ou diretamente:

bash

```
npx jest

```

Para verificar os tipos do TypeScript:

bash

```
npm run typecheck

```

## 🛠️ Build Android

-   O projeto usa **Gradle 9.4.1** via wrapper (`android/gradlew`), com **Hermes** e a **nova arquitetura** do React Native ativadas
    
-   Para gerar um APK de debug localmente:
    
    bash
    
    ```
    cd android
    ./gradlew assembleDebug
    
    ```
    
-   Para gerar o bundle de release (AAB):
    
    bash
    
    ```
    cd android
    ./gradlew bundleRelease
    
    ```
    

> ⚠️ O build de release atual assina com a **keystore de debug** (padrão do template). Antes de publicar na Play Store, gere sua própria keystore e configure o `signingConfig` em `android/app/build.gradle`.

## 📌 Dicas

-   Se o Metro cachear estado antigo, limpe o cache:
    
    bash
    
    ```
    npx expo start --clear
    
    ```
    
-   Se o emulador não acessar a API, confirme o `adb reverse` ou use `10.0.2.2` na `apiUrl`
    
-   Para reinstalar tudo do zero:
    
    bash
    
    ```
    rm -rf node_modules
    npm install
    
    ```
    
-   Confira a versão do Expo que está rodando no terminal do `npm start` — o app foi feito para o **SDK 58**
    

---

## 📖 Como funciona o código

### Estrutura de pastas

-   `src/features/` — 9 features com telas, componentes, services, tipos e validações: **auth**, **grupos**, **compromissos**, **pagamentos**, **relatorios**, **dashboard**, **usuario**, **notificacoes**, **configuracoes**
    
-   `src/components/` — UI kit próprio: **Button**, **Input**, **Card**, **Modal**, **Pill**, **List**, **Loading**, **EmptyState**, **MoneyValue**, **SideMenu**, **BiometricLock** e outros
    
-   `src/navigation/` — **AppNavigator** (app logado), **AuthNavigator** (login/cadastro/recuperar senha), **TabBar** customizada e os tipos de rotas
    
-   `src/services/` — **apiClient** (`fetch` + timeout + JWT + tratamento de erro), interceptores e storage
    
-   `src/config/` — **api.ts** (endpoints tipados) e **theme.ts** (tokens Restyle)
    
-   `src/theme/` — tema **Restyle** com tokens de cor, espaçamento, tipografia e breakpoints, em modo claro e escuro
    
-   `src/locales/` — traduções **pt-BR**, **en-US** e **es-ES** via **i18next** (25 namespaces por idioma)
    
-   `src/contexts/AppContext.tsx` — fachada de domínio: queries e mutations do TanStack Query em um lugar só
    

### Navegação

-   **AuthNavigator**: stack nativo com `Login`, `Cadastro` e `ForgotPassword` (animação `fade`)
    
-   **AppNavigator**: stack nativo com a `Main` (tabs) e as telas modais `presentation: 'transparentModal'`: `NewGroup`, `EditGroup`, `NewCommitment`, `CommitmentDetail`, `GroupDetail`, `NewPayment`, `Profile`, `EditProfile`, `History`, `Support`, `Settings`
    
-   **Tabs ativas** (4): `Home` (dashboard), `Groups`, `Commitments` e `Reports`
    
-   **SideMenu**: menu lateral próprio (não usa Drawer) com ações para Perfil, Histórico, Suporte, Configurações, Alertas e Logout
    
-   **ConviteLinkHandler**: escuta `tribewallet://convite/{token}` em qualquer tela
    

### Estado

-   **Server State** com **TanStack Query**: cache de 60s, retry 2, refetch ao focar a janela, invalidação por mutation
    
-   **Client State** com **3 stores Zustand**, todas persistidas no **AsyncStorage**:
    
    -   `useAuthStore` (chave `user.auth`) — token, usuário logado, login/logout
        
    -   `useUserStore` (chave `user.profile`) — perfil e estatísticas
        
    -   `usePreferencesStore` (chave `user.preferences`) — tema (claro/escuro/sistema), moeda (BRL/USD/EUR), biometria, ocultar valores, idioma
        
-   **AppContext** centraliza as chamadas de API das features (grupos, compromissos, pagamentos, notificações, dashboard)
    

### API Client

-   Cliente `fetch` próprio em `src/services/api/apiClient.ts` — sem axios
    
-   **Timeout** com `AbortController` (configurável via `environment.requestTimeoutMs`; uploads usam 120s)
    
-   **JWT** injetado em toda request autenticada via interceptor; 401 dispara logout automático
    
-   **Erros mapeados**: ASP.NET ProblemDetails (com `errors`), texto puro, e mensagens amigáveis para 401/404/415/500
    
-   **Endpoints tipados** em `src/config/api.ts` (`as const`) — um único lugar para mudar rota
    
-   Métodos disponíveis: `get`, `post`, `put`, `patch`, `delete`, `postForm`, `putForm` (upload) e `downloadPdf` (relatórios)
    

### UI e i18n

-   **Restyle**: tema em tokens (`colors`, `spacing`, `textVariants`), claro/escuro, componentes `Box`, `Text`, `PressableBox`
    
-   **Acessibilidade**: `accessibilityLabel`, `accessibilityRole` e `accessibilityState` nos componentes base
    
-   **i18n**: `src/i18n.ts` com detecção pelo dispositivo (`expo-localization`), fallback `pt-BR` e hook `useTranslation` com `changeLanguage`
    
-   **Formulários**: React Hook Form + Zod (schema de pagamentos) e validação por feature
    

## 🔑 Fluxo de uma requisição

### Tela → Service

tsx

```
const { data, isLoading } = useDashboard();

```

-   A tela consome hooks do **AppContext**, que encapsulam as queries/mutations
    
-   Enquanto carrega, mostra `Loading`; se falhar, mostra o estado de erro
    

### Service → apiClient

ts

```
const grupos = await apiClient.get<GrupoResponse[]>(endpoints.grupos.byUsuario);

```

-   O Service conhece os **endpoints tipados** e devolve os tipos de `src/types/ApiResponse.ts`
    
-   O `apiClient` monta a URL (`environment.apiUrl` + rota), injeta o JWT e aplica o timeout
    
### apiClient → API

ts

```
// falha de conexão
throw new ApiError(
  'Não foi possível conectar ao servidor. Verifique se a API está rodando: ' + environment.apiUrl,
  0,
);

```

-   Sem rede/API fora do ar, o erro vem com `status 0` e mensagem pronta para exibir na tela
    

## ✅ Resumindo

-   O app é **Expo SDK 58** com arquitetura **feature-first** (9 features, componentes próprios, tema Restyle)
    
-   Para rodar: `npm install` → criar `src/config/environment.ts` com a `apiUrl` → `npm start` (Expo Go) ou `npm run android` (dev client)
    
-   A **API precisa estar rodando** — o app não tem modo offline
    
-   Estado dividido entre **TanStack Query** (servidor) e **3 stores Zustand persistidas** (cliente)
    
-   Testes com `make test`, tipos com `npm run typecheck`
    
-   Tudo versionado em um **monorepo**: `Backend/` (.NET 8) + `Frontend/` (Expo)
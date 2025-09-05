# Wabiowa Boho — Frontend Sobriedade estética, engenharia escalável

> Repositório **inicial** para um produto Frontend moderno em Angular, com qualidade, performance, segurança e DX (Developer Experience) desde o dia 1 — sem informações confidenciais.

![Status](https://img.shields.io/badge/status-active-success) ![Angular](https://img.shields.io/badge/Angular-frontend-DD0031) ![TypeScript](https://img.shields.io/badge/TypeScript-5.x-3178C6) ![CI](https://img.shields.io/badge/CI-pipeline-blue) ![License](https://img.shields.io/badge/license-MIT-green)

---

## Sumário
- [Visão Geral](#visão-geral)
- [Stack Técnica](#stack-técnica)
- [Requisitos](#requisitos)
- [Primeiros Passos](#primeiros-passos)
- [Scripts NPM](#scripts-npm)
- [Estrutura de Pastas](#estrutura-de-pastas)
- [Arquitetura & Padrões](#arquitetura--padrões)
- [Qualidade (Lint, Testes, A11y)](#qualidade-lint-testes-a11y)
- [Performance Web](#performance-web)
- [Segurança & Privacidade](#segurança--privacidade)
- [CI/CD (Exemplos)](#cicd-exemplos)
- [Versionamento & Releases](#versionamento--releases)
- [Documentação & ADRs](#documentação--adrs)
- [Contribuição](#contribuição)
- [Licença](#licença)

---

## Visão Geral
Este repositório contém um **esqueleto de projeto Angular** pronto para escalar. O foco é:
- **Arquitetura limpa**, componentização e separação de camadas.
- **Qualidade** (testes unitários/integrados, lint, formatação).
- **Acessibilidade** (WCAG), **Performance Web** (Core Web Vitals) e **Segurança** no front.
- **DX**: scripts consistentes, padrões de commits e automações.

> **Importante**: não adicione nomes, códigos ou documentos de projetos **confidenciais** aqui. Use variáveis de ambiente e mantenha segredos fora do repositório.

---

## Stack Técnica
- **Angular** 16+ (compatível com versões superiores)
- **TypeScript** 5+
- **RxJS** 7+
- **Jest** (testes unitários) + **@testing-library/angular**
- **Playwright** (E2E, opcional)
- **ESLint** + **Prettier**
- **Commitlint** + **Husky** (commits padronizados)
- **PNPM** (recomendado) ou **NPM**

> Ajuste versões conforme sua realidade. Este boilerplate não depende de bibliotecas internas/privadas de terceiros.

---

## Requisitos
- **Node.js LTS** (>= 20.x) — sug.: use `.nvmrc` com a versão do time
- **PNPM** (>= 9) ou **NPM**
- **Git**

Opcional:
- **Axe DevTools** (auditorias de acessibilidade)
- **Lighthouse** (Core Web Vitals)
- **Sentry** / ferramenta de observabilidade

---

## Primeiros Passos
1) **Instalação**  
```bash
pnpm install
# ou
npm install
```

2) **Variáveis de Ambiente**  
Crie um arquivo `.env` na raiz baseado no exemplo abaixo (ou use `.env.local` ignorado pelo Git):

```dotenv
# .env.example
APP_NAME="<PROJECT_NAME>"
APP_ENV="development"
API_BASE_URL="https://api.example.com"
FEATURE_FLAGS=""
LOG_LEVEL="info"        # trace|debug|info|warn|error
SENTRY_DSN=""
```

> Não versione segredos. Garanta que `.env*` sensíveis estejam no `.gitignore`.

3) **Executar em desenvolvimento**  
```bash
pnpm start
# abre em http://localhost:4200
```

4) **Build de produção**  
```bash
pnpm build
```

---

## Scripts NPM
```jsonc
{
  "scripts": {
    "start": "ng serve",
    "build": "ng build --configuration production",
    "test": "jest --passWithNoTests",
    "test:watch": "jest --watch",
    "lint": "eslint . --max-warnings=0",
    "format": "prettier --write .",
    "typecheck": "tsc --noEmit",
    "e2e": "playwright test",
    "preview": "npx http-server dist -p 4201"
  }
}
```

> Dica: combine `lint`, `typecheck` e `test` em um script `ci` para sua pipeline.

---

## Estrutura de Pastas
```
.
├─ src/
│  ├─ app/
│  │  ├─ core/               # serviços, interceptors, guards, tokens DI
│  │  ├─ shared/             # componentes/pipe/directivas reutilizáveis
│  │  ├─ features/           # módulos de features (lazy-loaded)
│  │  ├─ state/              # camada de estado (RxJS services/store)
│  │  └─ app.config.ts
│  ├─ assets/
│  ├─ environments/          # environment.ts / environment.prod.ts
│  └─ index.html
├─ e2e/                      # testes Playwright (opcional)
├─ .husky/                   # hooks de commit
├─ .vscode/                  # configs editor (opcional)
└─ ...
```

---

## Arquitetura & Padrões
- **Módulos por feature** (lazy-loading) e **shared/core** bem definidos.
- **Estado reativo com RxJS** (services como fonte de verdade; evitar overengineering).
- **HTTP** via `HttpClient` + **Interceptors** (auth, logging, retry, cache, error mapping).
- **Tratamento de erro** centralizado (ex.: serviço de Dialog/Notification padrão).
- **Roteamento** com Guards/Resolvers quando necessário.
- **i18n**: preparar app para múltiplos idiomas (ex.: `@angular/localize`).
- **A11y**: semântica, roles/aria, foco gerenciado, navegação por teclado.
- **Estilo**: tokens básicos (cores, tipografia, espaçamentos) e utilitários CSS.
- **Observabilidade**: logger unificado e integração futura com Sentry/afins.
- **ADRs** para decisões arquiteturais relevantes (pasta `docs/adr`).

---

## Qualidade (Lint, Testes, A11y)
**Lint & Formatação**
```bash
pnpm lint
pnpm format
pnpm typecheck
```

**Testes Unitários (Jest)**
- Utilize Testing Library para testes orientados ao usuário.
- Cubra lógica crítica (serviços, pipes, guards, componentes complexos).

**E2E (Playwright)**
- Crie cenários críticos (login, fluxo principal, erros).

**Acessibilidade**
- Rodar Axe/Lighthouse nas telas-chave.
- Definir critérios mínimos (sem issues severas).

---

## Performance Web
- **Core Web Vitals**: monitore LCP, INP e CLS.
- **Code-splitting** por rota/feature; `trackBy` em *ngFor; OnPush quando fizer sentido.
- **Preload/Prefetch** para rotas e assets críticos.
- **HTTP caching** com ETags/Cache-Control (coordenação com o backend).
- **Budget** de bundle no `angular.json` e check no CI.

---

## Segurança & Privacidade
- **Nunca** commitar segredos/tokens. Use `.env`/Secret Manager do provedor.
- Proteja contra **XSS** (sanitização, `DomSanitizer` com parcimônia), **CSRF** (quando aplicável) e **CSP** (modo report-Only no início).
- **Headers**: `X-Content-Type-Options`, `Referrer-Policy`, `Permissions-Policy` via gateway/CDN.
- Políticas de **privacidade** e **coleta de dados** claras no app.
- **Confidencialidade**: não referenciar nomes internos/privados neste repositório.

---

## CI/CD (Exemplos)
> Ajuste para seu provedor. Abaixo **exemplos genéricos**.

**GitHub Actions** (`.github/workflows/ci.yml`):
```yaml
name: CI
on:
  pull_request:
  push:
    branches: [ main ]
jobs:
  build-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: 'pnpm'
      - name: Install
        run: corepack enable && pnpm install --frozen-lockfile
      - name: Typecheck
        run: pnpm typecheck
      - name: Lint
        run: pnpm lint
      - name: Test
        run: pnpm test -- --ci --coverage
      - name: Build
        run: pnpm build
```

**Azure DevOps** (`azure-pipelines.yml`):
```yaml
trigger:
  branches:
    include:
      - main

pool:
  vmImage: 'ubuntu-latest'

steps:
  - task: NodeTool@0
    inputs:
      versionSpec: '20.x'
  - script: |
      corepack enable
      pnpm install --frozen-lockfile
    displayName: Install
  - script: pnpm typecheck
    displayName: Typecheck
  - script: pnpm lint
    displayName: Lint
  - script: pnpm test -- --ci --coverage
    displayName: Test
  - script: pnpm build
    displayName: Build
```

---

## Versionamento & Releases
- **Conventional Commits** (`feat:`, `fix:`, `chore:`, `docs:`…)  
- **SemVer**: MAJOR.MINOR.PATCH
- Use **Changesets** ou **standard-version** para gerar CHANGELOG automaticamente.

---

## Documentação & ADRs
- Pasta `docs/` para guias internos (ex.: *Guia de Estado, Guia de A11y, Guia de Performance*).
- Pasta `docs/adr/` para **Architecture Decision Records**. Template sugerido:
```
# ADR-000: Título
Data: YYYY-MM-DD
Contexto
Decisão
Alternativas Consideradas
Consequências
Métricas de Sucesso
```

---

## Contribuição
1. Crie uma branch a partir de `main` (`feat/nome-da-feature`).
2. Commits seguindo **Conventional Commits**.
3. Abra PR com descrição, evidências (prints, métricas) e checklist (lint, testes, a11y).
4. Ao aprovar, **Squash & Merge** (ou a política do time).

---

## Licença
Este projeto está licenciado sob a **MIT License** — veja `LICENSE` para detalhes.

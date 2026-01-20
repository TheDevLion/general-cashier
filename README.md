# Cashier Operator

Simple cashier app for small stores. Register products, add items to a sale, and track sales history, all stored locally in the browser. Bilingual UI (English and Portuguese).

## Product specification
- **Goal:** Provide a lightweight cashier workflow for small shops without backend setup.
- **Target users:** Small store owners or anyone needing a basic POS-like flow.
- **Key flows:** Manage products, create sales with quantities, review completed sales.
- **Data storage:** Local-only (browser storage), no sync across devices.
- **Languages:** English (default) and Portuguese (pt-BR).

## Technical specification
- **Frontend:** Angular SPA with Angular Material UI.
- **State/data:** Local browser storage (no server, no API).
- **Deployment:** GitHub Pages (static build).

## Main features
- Product catalog with prices.
- Cashier view to create sales with item quantities.
- Sales history with basic management.
- Reset action to clear all local data.

## Tech stack and versions
From `package.json`:
- Angular: 15.1.x (`@angular/core`, `@angular/router`, `@angular/forms`, `@angular/common`)
- Angular Material: 15.2.9 (`@angular/material`, `@angular/cdk`)
- RxJS: 7.8.x (`rxjs`)
- TypeScript: 4.9.4
- Zone.js: 0.12.x
- Node.js: 18.10.0 (from README)

## Run locally
```bash
npm install
npm start
```
Local URL: `http://localhost:4200`

## Build
```bash
npm run build
```
Output goes to `dist/`.


---

# Operador de Caixa

Aplicativo simples de caixa para pequenos comercios. Cadastre produtos, adicione itens a uma venda e acompanhe o historico de vendas, tudo armazenado localmente no navegador. Interface bilingue (Ingles e Portugues).

## Especificacao do produto
- **Objetivo:** Oferecer um fluxo de caixa leve, sem backend.
- **Publico-alvo:** Pequenos comerciantes e usuarios que precisam de um POS basico.
- **Fluxos principais:** Gerenciar produtos, criar vendas com quantidades, revisar vendas.
- **Armazenamento:** Local (browser), sem sincronizacao entre dispositivos.
- **Idiomas:** Ingles (padrao) e Portugues (pt-BR).

## Especificacao tecnica
- **Frontend:** Angular SPA com UI em Angular Material.
- **Estado/dados:** Armazenamento local no navegador (sem API).
- **Deploy:** GitHub Pages (build estatico).

## Funcionalidades principais
- Catalogo de produtos com precos.
- Tela de caixa para criar vendas com quantidades.
- Historico de vendas com gerenciamento basico.
- Acao de reset para limpar os dados locais.

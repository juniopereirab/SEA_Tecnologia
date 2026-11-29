[English](README.md) · **Português**

# SEA Tecnologia

**Uma tela de gestão de funcionários (CRUD) em React + TypeScript, feita a partir de um protótipo no Figma, com uma API mock em json-server.**

![Status: concluído](https://img.shields.io/badge/status-conclu%C3%ADdo-16a34a)
![Desafio: processo seletivo SEA Tecnologia (2023)](https://img.shields.io/badge/desafio-processo%20seletivo%20SEA%20Tecnologia%20%C2%B7%202023-2563eb)
![React + TypeScript](https://img.shields.io/badge/React%20%2B%20TypeScript-3178c6)

![Página de funcionários](./images/main.png)

## Objetivo

Este foi um desafio técnico do **processo seletivo da SEA Tecnologia** (maio de 2023). A tarefa era construir a página de funcionários a partir de um [protótipo no Figma](https://www.figma.com/file/gGePjuPTHdH7pISofjrzxB/Desafio-React?type=design&node-id=8-8&t=FX1K5qxoaUjWtxu8-0): listar os funcionários de várias empresas e permitir criar, editar e excluir, com o formulário validado no cliente.

As outras páginas da barra lateral (Home, Histórico, Notificações, Organização, Perfil) existem só para mostrar a navegação funcionando. Elas não têm conteúdo.

## O que faz

- Lista as empresas vindas da API e permite alternar entre elas. Cada empresa mostra sua descrição e seus funcionários.
- **Cria, edita e exclui funcionários.** O formulário tem nome, sexo, CPF, RG, data de nascimento, cargo, um switch de ativo/inativo, um arquivo de documento e uma lista de atividades.
- Cada atividade pode listar os EPIs usados nela e mostra o número do CA de cada equipamento.
- O botão **"Ver apenas ativos"** filtra a lista para mostrar só os funcionários ativos.
- Um switch marca a etapa da empresa como concluída (**"A etapa está concluída"**), o que adiciona o selo "Concluído" na empresa.

## Arquitetura

```
App React (CRA, porta 3000)
  ├── pages/Workers    tela principal: empresas, lista, formulário, modal de exclusão
  ├── components/      inputs do formulário, cards, barra lateral
  └── store/           slice do Redux Toolkit + async thunks (axios), redux-persist
        │
        ▼  REACT_APP_API (.env)
json-server  api/db.json  (porta 8000)
  companies · workers · roles · activities · equipments · activitiesWorkers
```

Ao carregar, o app busca cada coleção uma vez e faz as junções no slice do Redux: funcionários por empresa, nome do cargo pelo `roleId` e as atividades de cada funcionário com seus equipamentos.

## O que aprendi

- **Redux Toolkit** com `createSlice` e `createAsyncThunk`, tratando `pending`/`fulfilled`/`rejected` em todas as requisições.
- Modelar relações numa API mock sem joins: uma coleção de ligação (`activitiesWorkers`) entre funcionários e atividades, montada no cliente.
- **Formik + Yup** num formulário grande com campos aninhados e dinâmicos (atividades, cada uma com sua lista de equipamentos), além de máscaras para CPF e RG.
- Criar componentes próprios em cima do **Ant Design** (modal, switch, date picker) e estilizá-los com **SCSS** para seguir o design do Figma.

## Olhando para trás

- O `updateCompany` envia `PUT /companies/:id` só com `isRegistrationDone`. No json-server, o `PUT` substitui o registro inteiro, então isso apaga o nome e a descrição da empresa no `db.json`. A interface esconde o problema porque o reducer mescla a resposta com o estado antigo. O certo seria um `PATCH`.
- A lista inteira de empresas é salva com **redux-persist**, e o `App` só busca os dados quando a lista está vazia. Depois do primeiro carregamento o app nunca mais busca de novo, então mudanças feitas fora do navegador não aparecem.
- O documento enviado é salvo como uma URL `blob:` gerada por `URL.createObjectURL`, que deixa de funcionar quando a página recarrega. Além disso, excluir um funcionário deixa para trás os registros dele em `activitiesWorkers`.

## Stack

React 18 · TypeScript · Redux Toolkit · redux-persist · Formik · Yup · Ant Design · SCSS · axios · dayjs · react-input-mask · json-server

## Rodando localmente

A URL da API vem do `.env` versionado (`REACT_APP_API=http://localhost:8000`). Suba a API mock primeiro, na raiz do projeto:

```bash
npm install -g json-server
json-server api/db.json -p 8000
```

Se escolher outra porta, atualize o `.env`. Depois rode o app:

```bash
npm install
npm start     # http://localhost:3000
```

A última atualização foi feita com Node v22.12.0 e npm 10.9.0.

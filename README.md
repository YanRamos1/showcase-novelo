# 🐑 Novelo — assistente de desktop com voz e automações

Projeto pessoal: um **app de desktop (Windows)** que concentra, em uma interface só, as
ferramentas de IA e automações que uso no dia a dia. Este repositório é uma **vitrine**
(descrição, arquitetura e aprendizados); o código-fonte é privado.

<p align="center"><img src="docs/mascote.jpg" alt="Estados do mascote do Novelo: ocioso, pensando, trabalhando, concluído, alerta, dormindo, erro e observando" width="640"/></p>

## Para quem

Quem trabalha o dia todo com vários agentes de IA e automações no Windows e quer um só lugar
para conversar com eles, acompanhar o que estão fazendo e aprovar ações sensíveis, sem ficar
alternando entre terminais e janelas.

## O que ele faz

- **Chat unificado** com vários agentes de IA (CLIs e modelos locais) em uma única janela.
- **Planos de tarefa em linguagem natural**: descrevo o objetivo, o app monta um plano
  passo a passo, mostra o estado de cada etapa e pede aprovação nas ações sensíveis.
- **Aprovações centralizadas**: pedidos de permissão dos agentes (ler/escrever arquivo, rodar
  comando) chegam em um só lugar, com regras de aprovação automática configuráveis.
- **Voz**: ditado e resposta falada.
- **Casa e mídia**: controle de TV e música, integração com mensagens e agenda.
- Mostra o **consumo das cotas** dos planos de IA para não ser pego de surpresa.

## Telas

| Ilha recolhida |
|---|
| <img src="docs/prints/ilha-recolhida.png" alt="Ilha recolhida do Novelo com o mascote, data e hora e indicadores de estado" width="272"/> |

## Arquitetura

```mermaid
flowchart TB
  UI[Interface web<br/>TypeScript + Vite] <-->|comandos / eventos| CORE[Núcleo em Rust<br/>Tauri 2]
  CORE --> CHAT[Chat e loop de agentes]
  CORE --> PLAN[Motor de planos]
  CORE --> APR[Aprovações e permissões]
  CORE --> INT[Integrações<br/>mensagens, agenda, TV, voz]
  AG[CLIs dos agentes<br/>por hooks] -->|pipe local| HOOK[Relay de hooks<br/>fail-open]
  HOOK --> CORE
```

## Stack

Rust · Tauri 2 · TypeScript · Vite · i18n em vários idiomas · testes automatizados
(Rust e TypeScript) · CI.

## Decisões que valem contar

- **Fail-open nos hooks**: se o relay do app falhar, o agente **nunca fica travado**; a ferramenta
  que observa não pode ser a que derruba quem ela observa.
- **Segredos fora do disco** e fora de log: chaves só em memória, no momento do uso.
- **Envio para terceiros só com aprovação explícita**, com teto e intervalo entre envios.
- **Tudo com teste**: mais de mil testes unitários cobrindo o núcleo e a interface.

## O que aprendi

- Integrar ferramentas de terceiros que mudam rápido pede **contratos pequenos** e testes de contrato.
- Uma interface de aprovações boa é o que torna agentes autônomos **usáveis de verdade**.
- Limites de linha de comando, codificação de texto e permissões no Windows geram bugs
  surpreendentes; vale ter testes específicos para eles.

> 🔒 Este repositório não contém código, configurações, credenciais nem dados pessoais.

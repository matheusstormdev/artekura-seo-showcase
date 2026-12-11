# Artekura SEO

Painel de SEO com IA para uma loja Shopify. Reúne os produtos da loja, as palavras-chave, os dados do Google Search Console e do Google Analytics e tarefas automáticas de otimização num só lugar.

> Repositório de apresentação. O código-fonte é privado.

## Problema

Otimizar o SEO de uma loja virtual exige cruzar o catálogo de produtos, o desempenho nas buscas e problemas técnicos do site. Feito manualmente, isso é lento. A plataforma centraliza esses dados e usa IA para sugerir e gerar melhorias.

## Escopo modelado

O modelo de dados e os módulos do sistema cobrem:

- Produtos sincronizados da loja Shopify.
- Palavras-chave, clusters de palavras-chave e vínculo entre produto e palavra-chave.
- Posts de blog.
- Problemas técnicos de SEO.
- Análise de concorrentes.
- Marcação estruturada (Schema.org).
- Métricas diárias e relatórios.
- Tarefas de SEO executadas em segundo plano por um worker agendado.

## Arquitetura

```
Monorepo Turborepo
├── apps/web        Painel Next.js (NextAuth, gráficos)
├── apps/worker     Worker agendado (BullMQ + cron)
└── packages/
    ├── database    Prisma + PostgreSQL
    ├── ai          Integração com OpenAI
    ├── integrations Shopify, Google Search Console, Google Analytics
    └── seo-core    Análise de páginas e sitemaps
```

## Tecnologias

| Área | Tecnologias |
|---|---|
| Linguagem | TypeScript |
| Monorepo | Turborepo, npm workspaces |
| Frontend | Next.js, React, Tailwind CSS, Radix UI, Recharts |
| Autenticação | NextAuth |
| Backend / jobs | Node.js, BullMQ, Redis, node-cron |
| Banco de dados | PostgreSQL, Prisma |
| IA | OpenAI API |
| Integrações | Shopify Admin API, Google Search Console API, Google Analytics Data API |
| Infra | Docker Compose |

## Telas

Capturas da demonstração local, com loja e dados fictícios.

<img src="assets/produtos.png" alt="Produtos SEO" width="100%">

<img src="assets/palavras-chave.png" alt="Palavras-chave" width="100%">

<img src="assets/blog.png" alt="Blog" width="100%">

| SEO técnico | Concorrentes |
|---|---|
| <img src="assets/seo-tecnico.png" alt="SEO técnico"> | <img src="assets/concorrentes.png" alt="Concorrentes"> |

## Minha participação

Desenvolvimento completo do projeto: programação do backend, frontend, integrações e implantação.

## Créditos

- **Matheus**: desenvolvimento e programação
- **Thalles**: sócio

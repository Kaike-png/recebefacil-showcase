<div align="center">

<img src="assets/logo.png" alt="RecebeFácil" width="280" />

# RecebeFácil

**SaaS de controle de cobranças e lembretes automáticos por WhatsApp para autônomos e pequenos prestadores de serviço.**

[![Acessar a aplicação](https://img.shields.io/badge/🌐_Acessar_a_aplicação-meurecebefacil.com-2e7d32?style=for-the-badge)](https://meurecebefacil.com)

[.NET 10](https://dotnet.microsoft.com/) · Blazor Web App · PostgreSQL · Stripe · OpenAI · WhatsApp (Meta Cloud API & Evolution)

</div>

> 🔒 **Sobre este repositório:** é uma **vitrine** do projeto (produto em produção e de código privado).
> Aqui descrevo o que ele faz, a stack e as decisões de arquitetura. Para ver o código ou uma demo guiada,
> **fale comigo** — terei prazer em mostrar.

---

## 📸 Telas

|  |  |
| --- | --- |
| **Painel** — totais a receber, vencido e recebido no mês | **Cobranças** — lista com status (pendente, atrasado, pago) |
| [![Painel](assets/screenshots/dashboard.png)](assets/screenshots/dashboard.png) | [![Cobranças](assets/screenshots/cobrancas.png)](assets/screenshots/cobrancas.png) |
| **Clientes** | **Lembretes automáticos** |
| [![Clientes](assets/screenshots/clientes.png)](assets/screenshots/clientes.png) | [![Lembretes](assets/screenshots/lembretes.png)](assets/screenshots/lembretes.png) |
| **WhatsApp por provedor** (Meta / Evolution) | **Planos & assinatura** |
| [![WhatsApp](assets/screenshots/whatsapp.png)](assets/screenshots/whatsapp.png) | [![Planos](assets/screenshots/planos.png)](assets/screenshots/planos.png) |
| **Recebimento via Pix** | |
| [![Configurações Pix](assets/screenshots/configuracoes-pix.png)](assets/screenshots/configuracoes-pix.png) | |

---

## 🎯 O problema

Autônomos e pequenos prestadores perdem dinheiro com cobranças esquecidas e ficam constrangidos de
cobrar manualmente. O **RecebeFácil** centraliza clientes e cobranças, gera as mensagens prontas (e com
IA), envia **lembretes automáticos pelo WhatsApp** no momento certo e acompanha o **status de entrega** —
tudo com recebimento via **Pix**.

## ✨ Principais funcionalidades

- **Gestão de cobranças** — descrição, valor, vencimento e status (Pendente, Pago, Atrasado, Cancelado);
  o status "Atrasado" é derivado automaticamente do vencimento.
- **Dashboard** — total a receber, total vencido, recebido no mês e lista de pendências.
- **Mensagens com IA (OpenAI)** — gera a cobrança em tons diferentes (amigável, formal, urgente, curto e
  direto) a partir dos dados reais; o texto fica editável antes de enviar.
- **WhatsApp por provedor (por plano)** — **Evolution API** (não-oficial, self-hosted, conexão por QR e
  texto livre) ou **Meta Cloud API** (oficial, via templates aprovados). A escolha fica em `/whatsapp`.
- **Lembretes automáticos** — agendador em background dispara os templates no momento certo (X dias antes,
  no dia, ou Y dias após o atraso), no horário configurado. Envio **idempotente**.
- **Status de entrega em tempo real** — aceito → enviado → entregue → lido (ou falhou), atualizado por
  **webhook**. Lembretes que falharam podem ser **reenviados manualmente**.
- **Recebimento via Pix** — cada cobrança gera o **copia-e-cola** e o **QR Code** (BR Code estático no
  padrão Bacen), podendo ir embutido nas mensagens.
- **Planos e pagamentos (Stripe)** — Grátis, Intermediário e Pro, com limites por plano; assinatura via
  Checkout, gerenciamento pelo Customer Portal e ativação por **webhook + reconciliação no retorno** (o
  plano nunca fica dessincronizado do pagamento).
- **Contas & multi-tenancy** — ASP.NET Core Identity, login com **Google (OAuth)**, recuperação de senha
  por e-mail; cada usuário só enxerga os próprios dados.
- **Onboarding** — checklist de ativação (chave Pix, primeiro cliente/cobrança, WhatsApp conectado) que
  some sozinho quando tudo está pronto.
- **Privacidade & LGPD** — Termos e Política públicos, aceite registrado no cadastro e **exclusão de
  conta** que apaga os dados e cancela a assinatura na Stripe.

## 🧱 Stack

| Camada | Tecnologias |
| --- | --- |
| **Backend / UI** | [.NET 10](https://dotnet.microsoft.com/), Blazor Web App (InteractiveServer), [MudBlazor](https://mudblazor.com/) |
| **Dados** | [EF Core 10](https://learn.microsoft.com/ef/core/) + Npgsql · **PostgreSQL** |
| **Auth** | ASP.NET Core Identity · Google OAuth |
| **Pagamentos** | [Stripe](https://stripe.com/) (Checkout, Customer Portal, Webhooks) |
| **IA** | [OpenAI](https://openai.com/) (geração de mensagens) |
| **WhatsApp** | Meta Cloud API (templates) · Evolution API (QR / texto livre) |
| **Infra / Obs.** | Docker · Render · VPS + Caddy · [Sentry](https://sentry.io/) · [xUnit](https://xunit.net/) |

## 🏗️ Decisões de arquitetura

- **Regras de negócio puras e testadas** — a lógica sensível (quando disparar cada lembrete e o cálculo/
  teto do valor) foi extraída para classes puras, cobertas por testes unitários (xUnit). Sem dependência
  de banco ou framework para testar o que mais importa.
- **Pagamento como fonte de verdade** — o plano do usuário é reconciliado pela API da Stripe no retorno do
  Checkout **e** continuamente por webhook, então nunca diverge do pagamento real.
- **Envio idempotente** — cada par cobrança+template é enviado uma única vez, mesmo com reprocessamento do
  agendador.
- **WhatsApp multi-provedor** — abstração que permite trocar entre canal oficial (Meta, com templates) e
  não-oficial (Evolution, texto livre) por plano, sem reescrever a lógica de cobrança.
- **Configuração 100% por ambiente** — nenhum segredo no repositório; tudo via variáveis de ambiente /
  user-secrets, com o app subindo em modo degradado quando uma integração não está configurada.

## 🚀 Acesse

👉 **[meurecebefacil.com](https://meurecebefacil.com)** — crie uma conta gratuita e teste.

## 📬 Contato

Quer ver o código, a arquitetura em detalhe ou uma demo guiada? Fico à disposição.

- 💼 [LinkedIn](https://www.linkedin.com/) <!-- coloque seu link -->
- ✉️ inteligencia@lbros.com.br

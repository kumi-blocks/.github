# Kumi

A Kumi é uma plataforma de produtos financeiros modulares. Cada produto resolve um problema
específico (ledger, eventos, auditoria), é contratado separadamente e roda sobre uma plataforma comum
que cuida de identidade, tenants, licenças e console.

## Objetivo

Dar a empresas que constroem produtos financeiros as peças de infraestrutura que todas precisam e
que ninguém quer reconstruir: um ledger de partidas dobradas confiável, entrega de eventos e
webhooks, trilha de auditoria verificável e identidade com segurança de nível financeiro. Tudo
multi-tenant, com isolamento por tenant e APIs documentadas a partir do próprio código.

## Produtos

Cada produto é vendido separadamente. Contrata-se só o que se usa.

| Produto | O que faz |
|---|---|
| **Kura** | Ledger de partidas dobradas: contas, saldos, transações, bloqueios, tarifas e fechamento diário |
| **Nagare** | Eventos e webhooks: assinatura, entrega com retentativas e segurança de saída |
| **Kiroku** | Trilha de auditoria imutável e verificável, com exportação e retenção legal |

## Plataforma

Os produtos rodam sobre serviços de plataforma que vêm junto com qualquer contratação:

| Serviço | O que faz |
|---|---|
| **Kagi** | Identidade: login, MFA, SSO com o provedor da empresa, perfis e permissões, tokens com DPoP |
| **Kanri** | Tenants, planos e licenças |
| **Mado** | Console web para administrar a organização e operar os produtos |

## BYOC: na nuvem do cliente

A Kumi pode rodar na nossa nuvem ou inteira na nuvem do cliente (Bring Your Own Cloud). A infra é
declarada em Helm e GitOps e sobe do zero de forma reproduzível, sem passos manuais além da
credencial do cluster. Os dados e a telemetria ficam no ambiente de quem opera.

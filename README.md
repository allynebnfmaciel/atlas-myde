# Avaliação Técnica – Desenvolvedor de Chatbot (Blip)

## 📌 Visão Geral

Projeto desenvolvido para o desafio da Myde – AtlasX Logística Integrada.

Arquitetura modular com 8 bots independentes e reutilizáveis.

## 🧩 Bots Implementados

1. router.bot
2. welcome.bot
3. document-validation.bot
4. main.bot
5. ai-registration.bot
6. validation-cascade.bot
7. human-handoff.bot
8. finalization.bot

## 🔄 Fluxo Resumido

Usuário → Boas‑vindas → Validação CPF/CNPJ → Consulta API →

- Se encontrado → sucesso
- Se não encontrado → IA coleta → Cadastro → confirmação

## 🔌 Integração API

Endpoint:
POST https://2zcwa01sbi.execute-api.us-east-1.amazonaws.com/default/nova_carteira_dev

Headers:
Authorization: Bearer {{access_token}}
x-api-key: {{client_id}}
Content-Type: application/json

### Buscar cliente (CPF)

{
"operation": "buscar",
"id": "{{cpf}}",
"id_tipo": "cpf",
"format": "upper"
}

### Criar cliente

{
"operation": "criar",
"id": "{{cpf}}",
"id_tipo": "cpf",
"nome": "{{nome}}",
"unidade": "{{unidade}}",
"regiao": "{{regiao}}",
"acesso": "{{acesso}}"
}

## 🧪 Como importar na Blip

1. Criar conta na Blip
2. Criar bot vazio
3. Importar JSON do projeto
4. Configurar variáveis de ambiente
5. Publicar

---

Desenvolvido por Allyne Beatriz Nascimento Ferreira Maciel

# Cenários de Teste

## 1. CPF válido com cliente encontrado
Estado inicial: usuário no welcome  
Entrada: CPF válido existente  
Esperado: cliente identificado  
Próximo: main.bot → sucesso

## 2. CNPJ válido com cliente encontrado
Estado inicial: welcome  
Entrada: CNPJ válido existente  
Esperado: sucesso  
Próximo: confirmação

## 3. Documento inválido
Entrada: CPF inválido  
Esperado: mensagem de erro  
Próximo: solicitar novamente

## 4. Cliente não encontrado
Entrada: CPF válido inexistente  
Esperado: direcionar para IA  
Próximo: ai-registration.bot

## 5. Cadastro sucesso
Entrada: dados completos  
Esperado: cadastro realizado  
Próximo: confirmação

## 6. Cadastro falha
Esperado: cascata de validação  
Próximo: human-handoff.bot

## 7. Erro API consulta
Esperado: fallback + retry

## 8. Erro API cadastro
Esperado: fallback

## 9. Entrada inválida em decisões
Esperado: fallback global

## 10. Fluxo completo até finalização
Esperado: finalization.bot

## 11. Fluxo até atendimento humano
Esperado: human-handoff.bot

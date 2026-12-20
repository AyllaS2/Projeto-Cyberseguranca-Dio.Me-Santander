# Caso 01 — Análise de Vulnerabilidade

## 1. Cenário

Uma aplicação web fictícia apresenta um formulário de login que não possui proteção adequada contra tentativas repetidas de autenticação.

## 2. Vulnerabilidade identificada

Ausência de limitação de tentativas de login (Rate Limiting).

## 3. Possíveis impactos

- Tentativas automatizadas de acesso indevido.
- Aumento do risco de comprometimento de contas.
- Sobrecarga dos mecanismos de autenticação.

## 4. Severidade estimada

**Média**

A classificação é preliminar e depende de fatores como autenticação multifator, monitoramento e mecanismos adicionais de proteção.

## 5. Recomendações de mitigação

- Implementar limitação de tentativas de autenticação.
- Adotar autenticação multifator (MFA).
- Monitorar tentativas suspeitas.
- Implementar mecanismos de proteção contra automação abusiva.

## 6. Validação da correção

Em ambiente de testes autorizado, verificar se a aplicação aplica os limites configurados e registra corretamente as tentativas de autenticação.

## 7. Conclusão

A implementação de controles adicionais no processo de autenticação reduz os riscos de acesso indevido e fortalece a segurança da aplicação.

# ⚙️ Campos Customizados e Validation Rules

## Campos Criados no Objeto Lead
- **Orçamento Estimado** — tipo Moeda (16,2)
- **Prioridade do Lead** — Lista de opções (Alta, Média, Baixa)

## Regras de Validação
### 1. Email_ou_Telefone_Obrigatorio
- **Fórmula:** `AND(ISBLANK(Email), ISBLANK(Phone))`
- **Mensagem:** É obrigatório informar pelo menos um Email ou Telefone

### 2. Orcamento_Deve_Ser_Positivo  
- **Fórmula:** `AND(NOT(ISBLANK(Or_amento_Estimado__c)), Or_amento_Estimado__c <= 0)`
- **Mensagem:** O Orçamento Estimado deve ser maior que zero

## Impacto de Negócio
Garante integridade dos dados — zero lead perdido por falta de contato.

## Screenshots
![Regras de Validação](images/validation-rules.png)
![Erro em ação]https://github.com/Upsetjojos2/VALIDATION-RULES.md/blob/main/Captura%20de%20tela%202026-04-30%20205156.png)

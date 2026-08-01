# Matriz de Casos de Teste — Sistema de Gestão Financeira

**Projeto:** Sistema de Gestão Financeira
**Disciplina:** Introdução à Programação I — UFAPE (2026.1)
**Responsável (QA/Testes):** Pessoa 5
**Versão:** 1.0
**Última atualização:** 01/08/2026

---

## 1. Introdução

Este documento define os casos de teste que cobrem as funções internas do sistema e os endpoints da API REST, incluindo cenários de sucesso (caminho feliz) e cenários de erro/exceção (dados inválidos, ausentes ou fora de regra de negócio).

**Convenção de nomenclatura:** `CT-<MÓDULO>-<NÚMERO>`

**Legenda de Prioridade:** 🔴 Alta | 🟡 Média | 🟢 Baixa

**Legenda de Tipo:** ✅ Sucesso | ❌ Erro/Exceção

---

## 2. Módulo: Movimentações (cadastrar_movimentacao / POST /movimentacoes)

| ID | Cenário | Pré-condição | Dados de Entrada | Resultado Esperado | Tipo | Prioridade |
|---|---|---|---|---|---|---|
| CT-MOV-001 | Cadastro válido de despesa | Categoria existente cadastrada | `{descricao: "Supermercado", valor: 250.00, tipo: "despesa", data: "2026-07-15", categoria_id: 3}` | Status 201; registro criado; retorna `id` gerado | ✅ | 🔴 |
| CT-MOV-002 | Cadastro válido de receita | Categoria existente cadastrada | `{descricao: "Salário", valor: 3000.00, tipo: "receita", data: "2026-07-05", categoria_id: 1}` | Status 201; registro criado | ✅ | 🔴 |
| CT-MOV-003 | Valor negativo | Categoria existente | `{descricao: "Teste", valor: -50.00, tipo: "despesa", ...}` | Status 400; mensagem "valor deve ser positivo"; nenhum registro criado | ❌ | 🔴 |
| CT-MOV-004 | Valor igual a zero | Categoria existente | `{valor: 0, ...}` | Status 400; mensagem de valor inválido | ❌ | 🟡 |
| CT-MOV-005 | Campo "descricao" vazio | Categoria existente | `{descricao: "", valor: 100, ...}` | Status 400; mensagem "descrição obrigatória" | ❌ | 🔴 |
| CT-MOV-006 | Campo "descricao" ausente (nulo) | — | JSON sem o campo `descricao` | Status 400; erro de campo obrigatório faltando | ❌ | 🔴 |
| CT-MOV-007 | Tipo inválido (não é "receita"/"despesa") | — | `{tipo: "gasto_estranho", ...}` | Status 400; mensagem "tipo inválido" | ❌ | 🟡 |
| CT-MOV-008 | Data em formato inválido | — | `{data: "15/07/2026", ...}` (formato incorreto) | Status 400; mensagem de formato de data inválido | ❌ | 🟡 |
| CT-MOV-009 | Data futura (regra de negócio, se aplicável) | — | `{data: "2030-01-01", ...}` | Definir regra: aceitar ou rejeitar; documentar comportamento esperado | ❌/✅ | 🟢 |
| CT-MOV-010 | categoria_id inexistente | Nenhuma categoria com esse ID | `{categoria_id: 9999, ...}` | Status 404 ou 400; mensagem "categoria não encontrada" | ❌ | 🔴 |
| CT-MOV-011 | categoria_id nulo/ausente | — | JSON sem `categoria_id` | Status 400; erro de campo obrigatório | ❌ | 🔴 |
| CT-MOV-012 | Valor com casas decimais excessivas ou string | — | `{valor: "cem reais"}` | Status 400; erro de tipo de dado inválido | ❌ | 🟡 |
| CT-MOV-013 | Campo "observacao" opcional ausente | Categoria existente | JSON sem `observacao` | Status 201; registro criado com `observacao = null` | ✅ | 🟢 |
| CT-MOV-014 | Injeção de caracteres especiais/SQL na descrição | — | `{descricao: "'; DROP TABLE movimentacoes;--"}` | Status 201 (dado tratado como string literal, sem executar SQL); sistema não corrompido | ❌ (segurança) | 🔴 |

---

## 3. Módulo: Listagem (listar_movimentacoes / GET /movimentacoes)

| ID | Cenário | Pré-condição | Entrada | Resultado Esperado | Tipo | Prioridade |
|---|---|---|---|---|---|---|
| CT-LIST-001 | Listar todas as movimentações existentes | Existem registros cadastrados | `GET /movimentacoes` | Status 200; array com todas as movimentações | ✅ | 🔴 |
| CT-LIST-002 | Listar quando não há nenhuma movimentação | Tabela vazia | `GET /movimentacoes` | Status 200; array vazio `[]` (não erro) | ✅ | 🟡 |
| CT-LIST-003 | Buscar movimentação por ID existente | Registro com id=5 existe | `GET /movimentacoes/5` | Status 200; objeto correspondente ao id | ✅ | 🔴 |
| CT-LIST-004 | Buscar movimentação por ID inexistente | id=9999 não existe | `GET /movimentacoes/9999` | Status 404; mensagem "movimentação não encontrada" | ❌ | 🔴 |
| CT-LIST-005 | Buscar movimentação com ID inválido (não numérico) | — | `GET /movimentacoes/abc` | Status 400; erro de parâmetro inválido | ❌ | 🟡 |
| CT-LIST-006 | Filtrar por mês e ano válidos com resultados | Existem registros em 07/2026 | `GET /movimentacoes?mes=7&ano=2026` | Status 200; apenas registros do período | ✅ | 🔴 |
| CT-LIST-007 | Filtrar por mês/ano sem resultados | Nenhum registro no período | `GET /movimentacoes?mes=1&ano=2020` | Status 200; array vazio `[]` | ✅ | 🟡 |
| CT-LIST-008 | Mês inválido (fora de 1–12) | — | `GET /movimentacoes?mes=15&ano=2026` | Status 400; mensagem "mês inválido" | ❌ | 🟡 |
| CT-LIST-009 | Ano em formato inválido | — | `GET /movimentacoes?mes=7&ano=abcd` | Status 400; erro de parâmetro inválido | ❌ | 🟡 |
| CT-LIST-010 | Apenas "mes" informado, sem "ano" | — | `GET /movimentacoes?mes=7` | Definir comportamento: erro 400 ou assumir ano atual (documentar decisão) | ❌/✅ | 🟢 |

---

## 4. Módulo: Edição (editar_movimentacao / PUT /movimentacoes/{id})

| ID | Cenário | Pré-condição | Entrada | Resultado Esperado | Tipo | Prioridade |
|---|---|---|---|---|---|---|
| CT-EDIT-001 | Editar movimentação existente com dados válidos | Registro id=3 existe | `PUT /movimentacoes/3` com novo valor e descrição válidos | Status 200; dados atualizados no banco | ✅ | 🔴 |
| CT-EDIT-002 | Editar movimentação com ID inexistente | id=9999 não existe | `PUT /movimentacoes/9999` | Status 404; mensagem "registro não encontrado" | ❌ | 🔴 |
| CT-EDIT-003 | Editar com valor negativo | Registro existe | `{valor: -20}` | Status 400; alteração não aplicada | ❌ | 🔴 |
| CT-EDIT-004 | Editar com descrição vazia | Registro existe | `{descricao: ""}` | Status 400; alteração não aplicada | ❌ | 🔴 |
| CT-EDIT-005 | Editar apenas um campo (atualização parcial) | Registro existe | `{observacao: "pago com atraso"}` | Status 200; apenas o campo enviado é alterado, demais mantidos | ✅ | 🟡 |
| CT-EDIT-006 | Editar categoria_id para uma categoria inexistente | Registro existe | `{categoria_id: 9999}` | Status 400/404; alteração não aplicada | ❌ | 🔴 |
| CT-EDIT-007 | Corpo da requisição vazio | Registro existe | `PUT /movimentacoes/3` com `{}` | Status 400; mensagem "nenhum dado para atualizar" | ❌ | 🟢 |

---

## 5. Módulo: Exclusão (excluir_movimentacao / DELETE /movimentacoes/{id})

| ID | Cenário | Pré-condição | Entrada | Resultado Esperado | Tipo | Prioridade |
|---|---|---|---|---|---|---|
| CT-DEL-001 | Excluir movimentação existente | Registro id=4 existe | `DELETE /movimentacoes/4` | Status 200/204; registro removido do banco | ✅ | 🔴 |
| CT-DEL-002 | Excluir movimentação com ID inexistente | id=9999 não existe | `DELETE /movimentacoes/9999` | Status 404; mensagem "registro não encontrado" | ❌ | 🔴 |
| CT-DEL-003 | Excluir com ID inválido (não numérico) | — | `DELETE /movimentacoes/abc` | Status 400; erro de parâmetro | ❌ | 🟡 |
| CT-DEL-004 | Excluir a mesma movimentação duas vezes seguidas | Registro id=4 já excluído no passo anterior | `DELETE /movimentacoes/4` (2ª chamada) | Status 404 na segunda tentativa (idempotência verificada) | ❌ | 🟡 |
| CT-DEL-005 | Confirmar que saldo é recalculado após exclusão | Existe saldo prévio calculado | Excluir movimentação e chamar `GET /resumo` | Saldo atualizado refletindo a remoção | ✅ | 🔴 |

---

## 6. Módulo: Saldo e Resumo (calcular_saldo / GET /resumo)

| ID | Cenário | Pré-condição | Entrada | Resultado Esperado | Tipo | Prioridade |
|---|---|---|---|---|---|---|
| CT-SALDO-001 | Calcular saldo com receitas e despesas cadastradas | Existem receitas e despesas | `GET /resumo` | Status 200; saldo = soma(receitas) − soma(despesas), valores corretos | ✅ | 🔴 |
| CT-SALDO-002 | Calcular saldo sem nenhuma movimentação | Tabela vazia | `GET /resumo` | Status 200; saldo = 0.00; total_receitas = 0; total_despesas = 0 | ✅ | 🟡 |
| CT-SALDO-003 | Calcular saldo apenas com receitas | Só existem receitas | `GET /resumo` | Saldo = soma das receitas; despesas = 0 | ✅ | 🟡 |
| CT-SALDO-004 | Calcular saldo apenas com despesas | Só existem despesas | `GET /resumo` | Saldo negativo correto; receitas = 0 | ✅ | 🟡 |
| CT-SALDO-005 | Precisão de casas decimais | Valores com centavos (ex: 10.35 + 5.65) | `GET /resumo` | Soma exata, sem erro de arredondamento de ponto flutuante | ✅ | 🔴 |
| CT-SALDO-006 | Saldo consistente após edição de movimentação | Alterar valor de uma movimentação existente | `PUT` seguido de `GET /resumo` | Saldo recalculado corretamente após a edição | ✅ | 🔴 |

---

## 7. Módulo: Categorias (GET /categorias)

| ID | Cenário | Pré-condição | Entrada | Resultado Esperado | Tipo | Prioridade |
|---|---|---|---|---|---|---|
| CT-CAT-001 | Listar todas as categorias cadastradas | Categorias existem | `GET /categorias` | Status 200; array com todas as categorias (id, nome, tipo) | ✅ | 🔴 |
| CT-CAT-002 | Listar categorias quando não há nenhuma | Tabela vazia | `GET /categorias` | Status 200; array vazio `[]` | ✅ | 🟢 |
| CT-CAT-003 | Verificar que campo "tipo" só aceita valores esperados | Categoria com tipo="receita" ou "despesa" | `GET /categorias` | Retorno contém apenas tipos válidos ("receita"/"despesa") | ✅ | 🟡 |

---

## 8. Testes de Regressão (Integração entre módulos)

| ID | Cenário | Objetivo |
|---|---|---|
| CT-REG-001 | Cadastrar → Listar → Editar → Excluir → Listar novamente | Garantir que o ciclo completo de vida do dado funciona sem inconsistência |
| CT-REG-002 | Cadastrar múltiplas movimentações e conferir soma no `/resumo` | Garantir integridade entre módulo de cadastro e módulo de cálculo |
| CT-REG-003 | Excluir uma categoria que possui movimentações associadas | Definir e validar a regra de integridade referencial (bloquear exclusão ou tratar em cascata) |

---

## 9. Como usar esta matriz

1. Cada linha deve ser convertida em um teste executável (manual ou automatizado, ex: `pytest`, `unittest`, Postman/Insomnia para as rotas).
2. Ao executar, preencher colunas adicionais de **Status** (Passou/Falhou) e **Evidência** (print ou log).
3. Bugs encontrados devem virar *issues* no GitHub, referenciando o ID do caso de teste (ex: `Bug relacionado a CT-MOV-003`).
4. Esta matriz deve evoluir junto com o sistema — revisar a cada nova funcionalidade entregue pelos colegas.

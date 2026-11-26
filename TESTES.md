# TECHFLOW CORE
## Plano de Testes Funcionais – TESTES.md

**Projeto:** TechFlow Core  
**Unidade Curricular:** Desenvolvimento de Sistemas I – Python CLI  
**Instituição:** SENAI  
**Versão:** Beta  
**Responsável:** Daniel Santos

### 1. Objetivo

Verificar o funcionamento do TechFlow Core, garantindo que as principais funcionalidades estejam operando corretamente e que entradas inválidas sejam tratadas sem interromper inesperadamente o programa.

### 2. Matriz de testes funcionais

| ID | Cenário | Entrada esperada | Resultado esperado |
|---|---|---|---|
| CT01 | Cadastrar demanda | Título, solicitante, prioridade e CEP válidos | Demanda cadastrada |
| CT02 | Listar demandas | Solicitar listagem | Exibir demandas cadastradas |
| CT03 | Consultar demanda | Informar ID existente | Exibir dados da demanda |
| CT04 | Atualizar demanda | Informar ID e novos dados válidos | Dados atualizados |
| CT05 | Excluir demanda | Informar ID existente | Demanda removida |
| CT06 | Prioridade inválida | Informar prioridade inexistente | Exibir mensagem de validação |
| CT07 | CEP inválido | Informar CEP incorreto | Tratar erro sem interromper o programa |
| CT08 | Valor estimado | Informar valor em reais | Registrar valor corretamente |
| CT09 | Conversão cambial | Solicitar conversão de BRL para USD | Exibir conversão ou mensagem de falha da API |
| CT10 | Filtro por prioridade | Selecionar uma prioridade existente | Exibir somente demandas correspondentes |
| CT11 | ID inexistente | Consultar ID não cadastrado | Informar que a demanda não foi encontrada |
| CT12 | Entrada vazia | Deixar campo obrigatório vazio | Solicitar preenchimento válido |

### 3. Registro dos resultados

Os resultados reais deverão ser preenchidos após a execução de cada cenário.

| ID | Resultado obtido | Status |
|---|---|---|
| CT01 a CT12 | A preencher após execução | Pendente |

### 4. Correção de falhas

As falhas identificadas durante os testes deverão ser corrigidas e os respectivos cenários executados novamente.

### 5. Critério de aprovação

A versão Beta será considerada aprovada quando todos os cenários forem executados e os resultados reais corresponderem aos resultados esperados.

### 6. Code Freeze

Após a aprovação de todos os testes, será declarado o congelamento do código (Code Freeze).

**Declaração:** O código da versão Beta será congelado após a conclusão dos testes funcionais, correção das falhas identificadas e confirmação de que todos os cenários foram aprovados.

**Versão:** Beta – TechFlow Core.
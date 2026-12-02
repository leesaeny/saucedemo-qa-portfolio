# Manutenção de dependências e investigação de falha no Cypress

**Data:** 01/12/2026  
**Projeto:** SauceDemo QA Portfolio  
**Pull Request:** [#12](https://github.com/leesaeny/saucedemo-qa-portfolio/pull/12)  
**Situação:** Correção aplicada e validada

## 1. Contexto

Durante a manutenção das dependências do projeto, uma auditoria de segurança identificou vulnerabilidades em dois pacotes transitivos utilizados pelo Cypress.

A atualização dessas dependências foi realizada sem modificar o código dos testes automatizados.

Durante a validação, foi identificada uma falha na execução conjunta das suítes no Chrome 158, exigindo uma investigação adicional.

## 2. Vulnerabilidades identificadas

| Dependência | Versão anterior | Versão corrigida |
|---|---|---|
| cross-spawn | 7.0.6 | 7.1.2 |
| ws | 7.5.13 | 7.5.14 |

A auditoria inicial identificou duas vulnerabilidades nas dependências transitivas. Após a correção, o comando `npm audit` retornou zero vulnerabilidades.

## 3. Falha observada

Durante a execução conjunta das suítes automatizadas no Chrome 158, o Cypress interrompia a execução com a mensagem:

`* is not a valid URL`

A falha impedia a conclusão da execução conjunta. A suíte de catálogo foi aprovada isoladamente, e a inversão da ordem entre catálogo e carrinho demonstrou que a interrupção também ocorria quando outra suíte era executada em segundo lugar.

## 4. Investigação

Foram realizados experimentos para identificar as condições associadas à falha.

| Experimento | Resultado observado |
|---|---|
| Execução isolada da suíte de catálogo | Aprovada |
| Execução conjunta no Chrome 158 com Cypress 16.2.1 | Interrompida |
| Execução conjunta no Electron | Aprovada |
| Reprodução com dependências anteriores à correção de segurança | Falha reproduzida |
| Inversão da ordem entre catálogo e carrinho | Falha reproduzida na transição |
| Execução conjunta após atualização para Cypress 16.5.0 | Aprovada |

Para comparar as dependências originais e atualizadas, foi utilizado um ambiente temporário criado com Git worktree a partir da branch main.

A reprodução da falha nas duas condições demonstrou que a correção das vulnerabilidades não era condição necessária para sua ocorrência.

Os experimentos indicaram associação entre a falha, a versão anterior do Cypress e a execução conjunta no Chrome 158. A causa interna exata não foi determinada.

## 5. Correção aplicada

O Cypress foi atualizado da versão 16.2.1 para 16.5.0.

A versão foi fixada no `package.json` e o script de instalação da versão utilizada recebeu autorização específica por meio de `allowScripts`.

A correção não exigiu modificações nos casos de teste.

## 6. Validação

Após a atualização, a execução conjunta foi aprovada localmente e no GitHub Actions.

| Indicador | Resultado |
|---|---|
| Cypress | 16.5.0 |
| Chrome no CI | 158 |
| Suítes | 4 |
| Casos automatizados | 24 |
| Aprovados | 24 |
| Reprovados | 0 |
| Vulnerabilidades no npm audit | 0 |

A validação após o merge confirmou o funcionamento na branch main.

## 7. Evidências

- [PR #12: manutenção de dependências](https://github.com/leesaeny/saucedemo-qa-portfolio/pull/12)
- [Execução com falha no GitHub Actions](https://github.com/leesaeny/saucedemo-qa-portfolio/actions/runs/46771563001)
- [Execução aprovada após atualização](https://github.com/leesaeny/saucedemo-qa-portfolio/actions/runs/46774139804)
- [Execução aprovada após merge na main](https://github.com/leesaeny/saucedemo-qa-portfolio/actions/runs/46775043490)

## 8. Conclusão

A manutenção corrigiu as vulnerabilidades identificadas e restabeleceu a execução conjunta dos testes automatizados no Chrome 158.

O processo incluiu auditoria de segurança, reprodução de falha, comparação entre ambientes, avaliação da ordem de execução, atualização de dependências e validação em integração contínua.

Os resultados confirmam a eficácia da correção nas condições verificadas. Não demonstram a causa interna exata da falha nem garantem ausência de problemas em outros ambientes.
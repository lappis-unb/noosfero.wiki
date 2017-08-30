# Índice

[1. Unstable cherry-picks](#1-unstable-cherry-picks)

>[1.1 Cherry-picks pendentes](#11-cherry-picks-pendentes)

>[1.2 Cherry-picks realizados](#12-cherry-picks-realizados)

# 1. Unstable cherry-picks

Esta página organiza os commits que ainda não foram integrados no core do Noosfero, mas são necessários para a versão do portal em produção.
Todos estes commits serão jogados na branch `unstable-1.5`, que por enquanto será empacotada.

Quando todos os commits necessários forem integrados no core, deverão ser jogados na branch `stable-portal-1.5`, que passará a ser empacotada no lugar da `unstable-1.5`.

## 1.1 Cherry-picks pendentes

Os commits que ainda não foram jogados na branch `unstable-1.5` devem ter as respectivas issues marcadas com a label `cherry-pick`. Todas estas issues estarão agrupadas no [board](https://gitlab.com/unb-gama/noosfero/board).

## 1.2 Cherry-picks realizados

Os seguintes commits já foram jogados na branch `unstable-1.5`.
Assim que integradas no core do Noosfero, deverão ser jogadas na branch `stable-portal-1.5`.

* Replicar carousel da Home do protótipo para o tema: https://gitlab.com/unb-gama/noosfero/issues/114
  * Commit: 6b634c4065cc179888950041403bf7235bcbefc6
  * MR: https://gitlab.com/noosfero/noosfero/merge_requests/1027
* Sempre exibir campos moderados na Task: https://gitlab.com/unb-gama/noosfero/issues/123
  * Commit: 906e0d6ff2b5bc43e0982119efec54f451665982 e e28233aa5a1f1e187cc86eeee714ed85f3dac054
  * MR: https://gitlab.com/noosfero/noosfero/merge_requests/1021
* Adicionar motivo de cadastro na notificação de novo usuário: https://gitlab.com/unb-gama/noosfero/issues/120
  * Commit: https://gitlab.com/matias310396/noosfero/commit/5f8dae5fc91e4a19a1a569f2b064c68b1b9fd160
  * MR: https://gitlab.com/matias310396/noosfero/commit/5f8dae5fc91e4a19a1a569f2b064c68b1b9fd160

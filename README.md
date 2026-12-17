# 🔐 Gerenciador de senhas

**Gestão de riscos** · Desenvolvimento em fase intermediária · 4 desenvolvedores e 1 tester

> 🟠 **Prazo em risco.** A verificação de senhas vazadas depende de um serviço instável. Com a equipe já sobrecarregada, a decisão mais urgente é definir quais mudanças no cadastro precisam entrar nesta entrega.
>
> [Ver decisões pendentes no relatório de andamento →](comunicacao/status-stakeholders.md#decisões-pendentes)

## O projeto

O aplicativo permite criar uma conta, fazer login e guardar senhas em um cofre criptografado. Também inclui um gerador de senhas fortes, alertas de senhas fracas ou repetidas e uma consulta a um serviço externo para verificar se uma senha apareceu em vazamentos.

## Objetivo do exercício

Identificar o que pode comprometer a entrega e o uso do aplicativo, avaliar a probabilidade e o impacto de cada risco e propor ações com responsáveis. O relatório reúne as decisões que dependem dos stakeholders.

## Prioridades

| Prioridade | Riscos | Ação proposta |
| :--- | :--- | :--- |
| 🔴 **Imediata** | **R01** Atraso na integração · **R06** Prazos não cumpridos | Reservar tempo para estabilizar a integração e rever a carga de trabalho. |
| 🟠 **Alta** | **R02** Falha na consulta confundida com resultado seguro · **R04** Validação incorreta · **R07** Falhas no acesso à conta ou ao cofre | Testar as mensagens de erro, as regras de cadastro e o acesso ao cofre antes da liberação. |
| 🟡 **Média** | **R03** Retrabalho no cadastro · **R05** Ausência de alertas | Confirmar as regras antes dos ajustes e conferir os alertas no novo fluxo. |

## Guia do repositório

| Documento | O que consultar |
| :--- | :--- |
| [riscos/identificacao.md](riscos/identificacao.md) | Os sete riscos e as situações em que podem ocorrer. |
| [riscos/analise.md](riscos/analise.md) | A matriz de probabilidade e impacto e a ordem de prioridade. |
| [riscos/respostas.md](riscos/respostas.md) | As estratégias, as tarefas e os responsáveis propostos. |
| [comunicacao/status-stakeholders.md](comunicacao/status-stakeholders.md) | O andamento do projeto e as decisões sobre cadastro e prazo. |

Os mesmos códigos, de **R01** a **R07**, permitem acompanhar cada risco em todos os documentos.

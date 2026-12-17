# 🔐 Análise de riscos

**Gerenciador de senhas** · Etapa 2 de 5 · [Identificação dos riscos](identificacao.md)

> **R01 e R06 exigem atenção imediata.** A integração é essencial para a entrega, e a equipe já tem dificuldade para cumprir os prazos.

## Avaliação dos riscos

As classificações são estimativas com base no cenário atual. A probabilidade indica a chance de o risco ocorrer. O impacto indica a gravidade das consequências para a entrega ou para os usuários.

| ID | Risco | Probabilidade | Impacto | Consequência | Fatores que aumentam a chance |
| :--- | :--- | :---: | :---: | :--- | :--- |
| **R01** | Atraso na integração | Alta | Alto | A entrega pode ficar bloqueada até que a verificação de senhas vazadas funcione. | Instabilidade atual, mudanças recentes no serviço e documentação pouco clara da API. |
| **R02** | Falha na consulta confundida com resultado seguro | Média | Alto | O usuário pode continuar usando uma senha vazada por acreditar que a consulta foi concluída. | Instabilidade do serviço e possível uso da mesma mensagem para falha e consulta sem vazamentos encontrados. |
| **R03** | Retrabalho no cadastro | Média | Médio | Refazer telas e testes pode atrasar a conclusão do cadastro. | Mudanças pedidas durante o desenvolvimento e possível início dos ajustes antes da confirmação das regras. |
| **R04** | Validação incorreta | Média | Alto | O aplicativo pode impedir o cadastro de uma senha válida ou aceitar uma que descumpra as regras. | Novas validações e possíveis diferenças na interpretação dos critérios pela equipe. |
| **R05** | Ausência de alertas | Média | Médio | O usuário pode salvar uma senha fraca ou repetida sem perceber o problema. | A mudança no fluxo pode fazer com que o aplicativo salve a senha antes de exibir o alerta. |
| **R06** | Prazos não cumpridos | Alta | Alto | Várias funcionalidades podem ficar incompletas e atrasar a entrega do aplicativo. | Sobrecarga atual e disputa de tempo entre a integração, o novo cadastro e as tarefas em andamento. |
| **R07** | Falhas em funções essenciais | Média | Alto | O usuário pode ficar sem acesso à conta ou às senhas do cofre. | Há apenas um tester. Se várias mudanças chegarem juntas, pode faltar tempo para testar novamente o login e o cofre. |

## Matriz de probabilidade e impacto

As linhas mostram a probabilidade e as colunas mostram o impacto. Cada célula reúne os riscos com a mesma classificação.

| Probabilidade ↓ / Impacto → | Baixo | Médio | Alto |
| :--- | :---: | :---: | :---: |
| **Alta** | — | — | 🔴 R01, R06 |
| **Média** | — | 🟡 R03, R05 | 🟠 R02, R04, R07 |
| **Baixa** | — | — | — |

## Priorização

1. 🔴 **Prioridade imediata — R01 e R06.** Tratar os dois em conjunto, pois a equipe precisa de tempo para estabilizar a integração sem comprometer as demais entregas.
2. 🟠 **Prioridade alta — R02, R04 e R07.** Verificar esses riscos antes da liberação, pois podem induzir o usuário ao erro, comprometer o cadastro ou impedir o acesso ao cofre.
3. 🟡 **Prioridade média — R03 e R05.** Acompanhar durante a revisão do cadastro, pois os efeitos previstos se concentram nesse fluxo.

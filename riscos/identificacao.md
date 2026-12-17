# 🔐 Identificação de riscos

**Gerenciador de senhas** · Etapa 1 de 5 · Desenvolvimento em andamento

> A equipe tem quatro desenvolvedores e um tester. A integração com o serviço de verificação de senhas vazadas é essencial para a entrega e já apresenta instabilidade.

## Integração e entrega

| ID | O que pode acontecer | Em que situação |
| :--- | :--- | :--- |
| **R01** | A integração pode atrasar a entrega do aplicativo. | A documentação da API é pouco clara e as mudanças recentes no serviço podem exigir novos ajustes. |
| **R02** | O usuário pode interpretar uma falha na consulta como sinal de que a senha é segura. | Isso pode ocorrer se o aplicativo exibir a mesma mensagem quando o serviço falhar e quando a consulta não encontrar vazamentos. |

## Cadastro de senhas

| ID | O que pode acontecer | Em que situação |
| :--- | :--- | :--- |
| **R03** | A equipe pode ter de refazer parte do cadastro de senhas. | O retrabalho pode surgir se a implementação começar antes de os stakeholders confirmarem as novas regras. |
| **R04** | O cadastro pode recusar senhas válidas ou aceitar senhas fora das regras. | Isso pode ocorrer se a equipe interpretar de formas diferentes os critérios de aceitação de uma senha. |
| **R05** | O usuário pode ficar sem o alerta de senha fraca ou repetida. | No novo fluxo, o aplicativo pode salvar a senha antes de verificar sua força e se ela já está em uso. |

## Capacidade da equipe e qualidade

| ID | O que pode acontecer | Em que situação |
| :--- | :--- | :--- |
| **R06** | A equipe pode perder os prazos das funcionalidades em andamento. | Com a equipe já sobrecarregada, os ajustes na integração e no cadastro podem consumir o tempo previsto para outras tarefas. |
| **R07** | Falhas em funções essenciais podem chegar aos usuários. | Se várias mudanças chegarem juntas ao único tester, pode faltar tempo para conferir se o login e o acesso ao cofre continuam funcionando. |

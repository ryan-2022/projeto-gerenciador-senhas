# 🔐 Gerenciador de senhas · Relatório de andamento

> 🟠 **Prazo em risco.** Recomendamos priorizar a verificação de senhas vazadas e limitar as mudanças no cadastro às que forem essenciais para esta entrega.

## Situação atual

O aplicativo está em fase intermediária de desenvolvimento. Após mudanças recentes, o serviço externo de verificação de senhas vazadas está instável. As novas regras solicitadas para o cadastro de senhas aumentam a carga de trabalho de uma equipe já sobrecarregada.

## Principais riscos

| Área | O que pode acontecer |
| :--- | :--- |
| **Entrega** · R01, R06 | A instabilidade do serviço e a sobrecarga da equipe podem atrasar a entrega. |
| **Verificação** · R02 | O usuário pode entender que a senha é segura quando, na verdade, a consulta falhou. |
| **Cadastro** · R03, R04, R05 | As mudanças podem exigir retrabalho, fazer o aplicativo recusar senhas válidas ou impedir a exibição dos alertas de senha fraca ou repetida. |
| **Acesso** · R07 | Se faltar tempo para testes, falhas que impedem o acesso à conta ou ao cofre podem passar despercebidas. |

## Ações em andamento

A equipe segue desenvolvendo as funcionalidades pendentes. Já identificamos e priorizamos os sete riscos e preparamos um [plano de respostas](../riscos/respostas.md).

## Próximos passos propostos

- Confirmar as mudanças com o fornecedor, corrigir a integração e testar o aviso exibido quando a consulta falha.
- Rever a carga de trabalho e reservar tempo para testar o cadastro, os alertas e o acesso à conta e ao cofre.

## Decisões pendentes

1. **Cadastro** — Quais mudanças são indispensáveis agora e quais podem ficar para a próxima versão?
2. **Regras** — Quais critérios o aplicativo deve usar para aceitar ou recusar uma senha?
3. **Prazo** — Se o trabalho não couber no prazo atual, vocês preferem adiar mudanças opcionais ou rever a data de entrega?

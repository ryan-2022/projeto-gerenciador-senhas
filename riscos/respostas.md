# 🔐 Plano de respostas aos riscos

**Gerenciador de senhas** · Etapa 3 de 5 · [Análise e priorização](analise.md)

> As ações abaixo são propostas. As caixas servem para acompanhar a execução.

## 🔴 Prioridade imediata

### R01 · Atraso na integração

**Estratégia** — Mitigar. A integração é essencial para a entrega. Identificar as mudanças no serviço ajuda a corrigir as falhas mais cedo.

**Responsável** — Desenvolvedor da integração [a definir].

- [ ] Reproduzir as falhas e registrar o que mudou nas respostas do serviço.
- [ ] Confirmar com o fornecedor os pontos que a documentação não esclarece.
- [ ] Ajustar a integração e testar consultas com e sem vazamento, além de simular a indisponibilidade do serviço.

### R06 · Prazos não cumpridos

**Estratégia** — Mitigar. Reduzir o número de tarefas simultâneas libera tempo para a integração e os testes.

**Responsável** — Gerente do projeto [a definir].

- [ ] Revisar com a equipe o trabalho restante e reservar tempo para corrigir a integração e testar as funções essenciais.
- [ ] Pedir aos stakeholders que indiquem quais mudanças no cadastro são indispensáveis para a entrega.
- [ ] Se o trabalho ainda exceder a capacidade da equipe, apresentar opções de redução de escopo ou revisão do prazo para decisão dos stakeholders.

## 🟠 Prioridade alta

### R02 · Falha na consulta confundida com resultado seguro

**Estratégia** — Evitar. Uma mensagem específica para falhas impede que o aplicativo apresente uma consulta incompleta como concluída.

**Responsável** — Desenvolvedor da integração [a definir].

- [ ] Exibir “Não foi possível verificar esta senha. Tente novamente.” quando a consulta falhar.
- [ ] Simular falhas e confirmar que “Nenhum vazamento encontrado” só aparece após uma consulta concluída sem ocorrências.

### R04 · Validação incorreta

**Estratégia** — Mitigar. Exemplos aprovados pelos stakeholders ajudam a equipe a interpretar as regras da mesma forma.

**Responsável** — Desenvolvedor do cadastro [a definir].

- [ ] Confirmar com os stakeholders as regras e os exemplos de senhas fictícias que devem ser aceitas ou recusadas.
- [ ] Transformar os exemplos em testes e corrigir as divergências antes da liberação.

### R07 · Falhas em funções essenciais

**Estratégia** — Mitigar. Dividir as verificações entre desenvolvedores e tester reduz o acúmulo de testes no fim da entrega.

**Responsável** — Tester, com apoio dos desenvolvedores.

- [ ] Pedir a cada desenvolvedor que teste suas alterações antes de enviá-las ao tester.
- [ ] Verificar o login, a abertura do cofre e a consulta de senhas salvas após as alterações.
- [ ] Se uma falha impedir o acesso à conta ou ao cofre, suspender a liberação até corrigir o problema e repetir os testes.

## 🟡 Prioridade média

### R03 · Retrabalho no cadastro

**Estratégia** — Mitigar. Confirmar as regras com os stakeholders antes de alterar o cadastro reduz a chance de a equipe ter de refazer telas e testes por diferenças de interpretação.

**Responsável** — Desenvolvedor do cadastro [a definir].

- [ ] Registrar as regras solicitadas e confirmar quais devem entrar nesta entrega.
- [ ] Antes de iniciar os ajustes previstos em R04, validar com os stakeholders exemplos de senhas fictícias que o cadastro deve aceitar ou recusar.

### R05 · Ausência de alertas

**Estratégia** — Mitigar. Testes de regressão ajudam a detectar se uma mudança no cadastro passou a permitir que o usuário salve uma senha fraca ou repetida sem receber o aviso.

**Responsável** — Tester.

- [ ] Testar separadamente uma senha fictícia fraca e uma senha fictícia já cadastrada. Em cada caso, conferir se o aviso correspondente aparece antes de salvar.
- [ ] Repetir o teste com uma senha forte e inédita para conferir se o aplicativo evita alertas indevidos.

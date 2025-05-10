# Product Backlog

## Histórias de Usuário
| Identificador | Descrição | Prioridade |
|--|--|--|
| HU01 | Como gestor de produtos químicos, eu quero cadastrar uma nova ficha de informações de segurança, para disponibilizar as informações de um novo produto aos funcionários. | 1 |
| HU02 | Como funcionário de chão de fábrica, eu quero consultar as informações de segurança dos produtos químicos, para reagir com prontidão em casos de emergência, e entender as orientações de manuseio, armazenamento, utilização, etc. | 1 |
| HU03 | Como gestor de produtos químicos, eu quero me cadastrar no sistema como Gestor, para adicionar novas fichas de segurança e produtos. | 2 |
| HU04 | Como funcionário de chão de fábrica, eu quero me cadastrar no sistema como Funcionário, para realizar consultas à informação de segurança dos produtos químicos. | 2 |
| HU05 | Como funcionário de chão de fábrica, eu quero poder buscar informações inserindo o nome do produto, para tornar a busca mais rápida e direta. | 3 |
| HU06 | Como funcionário de chão de fábrica, eu quero poder visualizar os produtos químicos ordenados por ordem alfabética, para facilitar a busca do produto desejado em caso eu não lembre exatamente o nome da substância. | 4 |

##  Critérios de Aceitação (Gherkin)
| História | Dado | Quando | Então |
|--|--|--|--|
| HU01 | Que o Gestor esteja logado | O Gestor clicar em "Adicionar Nova FISPQ" | O sistema iniciará o formulário de adição de nova ficha |
| HU02 | Que o funcionário esteja logado | O funcionário abrir a Home page e selecionar uma substância | O sistema exibirá as informações de segurança da substância selecionada |
| HU03 | Que o Gestor deseja se cadastrar | O Gestor clicar em "Cadastrar Novo Gestor" | O sistema iniciará o formulário de cadastro de um novo gestor |
| HU04 | Que o funcionário deseja se cadastrar | O funcionário clicar em "Cadastrar Novo funcionário" | O sistema iniciará o formulário de cadastro de um novo funcionário |
| HU05 | Que o funcionário esteja logado | O funcionário insere o nome da substância na barra de pesquisa | O sistema exibirá as substâncias encontradas com este nome, se houver  |
| HU06 | Que o funcionário esteja logado | O funcionário abrir a home page | O sistema exibirá as substâncias ordenadas por ordem alfabética  |

# Estimativas

## Estimativa baseada em ponto por UC
### UC01: Cadastrar-se
| Tipo de interação | Descrição | Valor | 
|--|--|--|
| Média | Comunicação com Banco de Dados via rede | 2 |
| Complexa | Interface para Funcionário e Gestor | 3 |
|  |  | Total = 5 |

| Regras de Negócio | Descrição | Valor | 
|--|--|--|
| Simples | RN01 - Somente usuários cadastrados como Gestores possuem permissão de inserir novas FISPQ's | 1 |
|  |  | Total = 1 |

| Entidades | Descrição | Valor | 
|--|--|--|
| Média | Funcionário e Gestor | 2 |
|  |  | Total = 2 |

| Tipo de manipulação de dados | Descrição | Valor | 
|--|--|--|
| Média | Criar Funcionário/Gestor | 2 |
|  |  | Total = 2 |

### Total = 10 pontos

---

### UC02: Identificar-se
| Tipo de interação | Descrição | Valor | 
|--|--|--|
| Média | Comunicação com Banco de Dados via rede | 2 |
| Complexa | Interface para Funcionário e Gestor | 3 |
|  |  | Total = 5 |

| Regras de Negócio | Descrição | Valor | 
|--|--|--|
| Simples | RN03 - Para consultar informações de segurança, o usuário deve estar logado no sistema | 1 |
|  |  | Total = 1 |

| Entidades | Descrição | Valor | 
|--|--|--|
| Média | Funcionário e Gestor | 2 |
|  |  | Total = 2 |

| Tipo de manipulação de dados | Descrição | Valor | 
|--|--|--|
| Simples | Identificar Funcionário/Gestor | 1 |
|  |  | Total = 1 |

### Total = 9 pontos

---

### UC03: Visualizar lista de produtos químicos
| Tipo de interação | Descrição | Valor | 
|--|--|--|
| Média | Comunicação com Banco de Dados via rede | 2 |
| Complexa | Interface para Funcionário e Gestor | 3 |
|  |  | Total = 5 |

| Regras de Negócio | Descrição | Valor | 
|--|--|--|
| Simples | RN03 - Para consultar informações de segurança, o usuário deve estar logado no sistema | 1 |
|  |  | Total = 1 |

| Entidades | Descrição | Valor | 
|--|--|--|
| Média | Funcionário, Gestor e FISPQ | 2 |
|  |  | Total = 2 |

| Tipo de manipulação de dados | Descrição | Valor | 
|--|--|--|
| Simples | Ler FISPQ's do Banco de Dados | 1 |
|  |  | Total = 1 |

### Total = 9 pontos

---

### UC04: Buscar por nome de produto químico
| Tipo de interação | Descrição | Valor | 
|--|--|--|
| Média | Comunicação com Banco de Dados via rede | 2 |
| Complexa | Interface para Funcionário e Gestor | 3 |
|  |  | Total = 5 |

| Regras de Negócio | Descrição | Valor | 
|--|--|--|
| Simples | RN03 - Para consultar informações de segurança, o usuário deve estar logado no sistema | 1 |
|  |  | Total = 1 |

| Entidades | Descrição | Valor | 
|--|--|--|
| Média | Funcionário, Gestor e FISPQ  | 2 |
|  |  | Total = 2 |

| Tipo de manipulação de dados | Descrição | Valor | 
|--|--|--|
| Simples | Recuperar FISPQ do Banco de Dados | 1 |
|  |  | Total = 1 |

### Total = 9 pontos

---

### UC05: Selecionar categoria de informação desejada
| Tipo de interação | Descrição | Valor | 
|--|--|--|
| Média | Comunicação com Banco de Dados via rede | 2 |
| Complexa | Interface para Funcionário e Gestor | 3 |
|  |  | Total = 5 |

| Regras de Negócio | Descrição | Valor | 
|--|--|--|
| Simples | RN03 - Para consultar informações de segurança, o usuário deve estar logado no sistema | 1 |
|  |  | Total = 1 |

| Entidades | Descrição | Valor | 
|--|--|--|
| Média | Funcionário, Gestor e FISPQ | 2 |
|  |  | Total = 2 |

| Tipo de manipulação de dados | Descrição | Valor | 
|--|--|--|
| Simples | Recuperar categoria de informação do Banco de Dados | 1 |
|  |  | Total = 1 |

### Total = 9 pontos

---

### UC06: Selecionar subcategoria de informação desejada
| Tipo de interação | Descrição | Valor | 
|--|--|--|
| Média | Comunicação com Banco de Dados via rede | 2 |
| Complexa | Interface para Funcionário e Gestor | 3 |
|  |  | Total = 5 |

| Regras de Negócio | Descrição | Valor | 
|--|--|--|
| Simples | RN03 - Para consultar informações de segurança, o usuário deve estar logado no sistema | 1 |
|  |  | Total = 1 |

| Entidades | Descrição | Valor | 
|--|--|--|
| Média | Funcionário, Gestor e FISPQ | 2 |
|  |  | Total = 2 |

| Tipo de manipulação de dados | Descrição | Valor | 
|--|--|--|
| Simples | Recuperar subcategoria de informação do Banco de Dados | 1 |
|  |  | Total = 1 |

### Total = 9 pontos

---

### UC07: Cadastrar nova FISPQ
| Tipo de interação | Descrição | Valor | 
|--|--|--|
| Média | Comunicação com Banco de Dados via rede | 2 |
| Complexa | Interface para o Gestor | 3 |
|  |  | Total = 5 |

| Regras de Negócio | Descrição | Valor | 
|--|--|--|
| Média | RN01 - Somente usuários cadastrados como Gestores possuem permissão de inserir novas FISPQ's<br>RN02 - O sistema só deve aceitar FISPQ's correspondentes com a norma vigente | 2 |
|  |  | Total = 2 |

| Entidades | Descrição | Valor | 
|--|--|--|
| Média| Gestor e FISPQ | 2 |
|  |  | Total = 2 |

| Tipo de manipulação de dados | Descrição | Valor | 
|--|--|--|
| Complexa | Inserir e/ou atualizar nova FISPQ | 3 |
|  |  | Total = 3 |

### Total = 12 pontos

---

### Estimativas baseadas em PUC

#### PNAs (Pontos Não Ajustados)
#### Coeficiente = 1
#### PA (Pontos Ajustados) = PNA x C
#### DA (Dimensões do Ambiente) = 18
#### PUC = (PA x DA) / 36

| Casos de uso | Tipo de interação | Regas de negócio | Entidades | Tipos de manipulação | Total de PNAs | Coeficiente | PA | DA | PUC |
|--|--|--|--|--|--|--|--|--|--|
| UC01: Cadastrar-se | Média e Complexa | Simples | Média | Média | 10 | 1 | 10 | 18 | 5 |
| UC02: Identificar-se | Média e Complexa | Simples | Média | Simples | 9 | 1 | 9 | 18 | 4,5 |
| UC03: Visualizar lista de produtos químicos | Média e Complexa | Simples | Média | Simples | 9 | 1 | 9 | 18 | 4,5 |
| UC04: Buscar por nome de produto químico | Média e Complexa | Simples | Simples | Simples | 9 | 1 | 9 | 18 | 4,5 |
| UC05: Selecionar categoria de informação desejada | Média e Complexa | Simples | Média | Simples | 9 | 1 | 9 | 18 | 4,5 |
| UC06: Selecionar subcategoria de informação desejada | Média e Complexa | Simples | Média | Simples | 9 | 1 | 9 | 18 | 4,5 |
| UC07: Cadastrar nova FISPQ | Média e Complexa | Média | Média | Complexa | 12 | 1 | 12 | 18 | 6 |
| Total PUC |  |  |  |  | |  |  |  | 33,5 |

## Estimativa de Prazo
### A produtividade média da empresa é de 20 horas/PUC
### Total de PUCs: 33,5
#### (20% a mais de horas pelos riscos)
### Total de horas utilizadas: (33,5 x 20) x 1,2 = 804h
### Total de dias de desenvolvimento: (804 / 4) / 8 = 25,125 dias (arrendado para 25 dias, ou seja, 800h)
#### - Equipe de 4 pessoas
#### - Jornada de 8 horas diárias
---
### Reunião de Kickoff: 1 dia = 8h x 4p = 32h
### Reunião de Planejamento: 2 dia = 16h x 4p = 64h 
---
### Total de dias utilizados: (25 + 1 + 2) = 28 dias, ou seja, 896h

## Estimativa de Custo
### Valor Hora de trabalho: R$70,00 
### Custo total: 896 x 70 = R$62.720,00

# Riscos

## Lista de Riscos

| Identificador | Descrição | Fonte |
|--|--|--|
| RISK01 | Desmotivação/Desfalque da equipe | Pessoa - Equipe |
| RISK02 | Empresa optar pelo método tradicional que já usam | Pessoa - Equipe |
| RISK03 | Não aceitação do sistema por parte dos funcionários | Pessoa - Cliente |
| RISK04 | Alteração da Norma das FISPQs pelo órgão regulamentador | Pessoa - Mercado |
| RISK05 | Alteração no modelo / formato de armazenamento das FISPQs | Pessoa - Mercado |
| RISK05 | Custos elevados dos serviços Cloud | Projeto - Orçamento |
| RISK06 | Ausência de especialistas de Produtos Químicos na empresa | Projeto - Processo |
| RISK07 | Tarefas complexas demais para desenvolvimento durante os laboratórios | Projeto - Cronograma |
| RISK08 | Falta de infraestrutura para disponibilizar o software | Tecnologia - Hardware |
| RISK10 | Funcionário ou Gestor não se adaptar ao sistema | Tecnologia - Experiência com a tecnologia |

## Lista de riscos priorizados

| Identificador | Riscos | Probabilidade | Impacto | Importância |
|---------------|--------|---------------|---------|-------------|
| RISK05        | Alteração no modelo/formato de armazenamento das FISPQs | Média | Alto | **Alta** |
| RISK09        | Falta de infraestrutura para disponibilizar o software | Média | Alto | **Alta** |
| RISK03        | Não aceitação do sistema por parte dos funcionários | Baixa | Alto | **Média** |
| RISK06        | Custos elevados dos serviços Cloud | Média | Médio | **Média** |
| RISK01        | Desmotivação/Desfalque da equipe | Baixa | Alto | **Média** |
| RISK07        | Ausência de especialistas de Produtos Químicos na empresa | Baixa | Alto | **Média** |
| RISK10        | Funcionário ou Gestor não se adaptar ao sistema | Baixa | Médio | **Baixa** |
| RISK08        | Tarefas complexas demais para desenvolvimento durante os laboratórios | Baixa | Médio | **Baixa** |
| RISK04        | Alteração da Norma das FISPQs pelo órgão regulamentador | Baixa | Médio | **Baixa** |
| RISK02        | Empresa optar pelo método tradicional que já usam | Baixa | Médio | **Baixa** |

## Plano de Mitigação de Riscos

| Identificador | Descrição do Risco | Ação de mitigação (probabilidade) | Ação de mitigação (impacto) |
|---------------|--------------------|-----------------------------------|------------------------------|
| RISK05 | Alteração no modelo/formato de armazenamento das FISPQs | Monitoramento constante das práticas do setor e possíveis mudanças regulatórias | Projeto modular e flexível para facilitar adaptação a novos formatos |
| RISK09 | Falta de infraestrutura para disponibilizar o software | Verificação antecipada dos requisitos técnicos junto ao cliente | Utilizar infraestrutura em nuvem escalável e de baixo custo inicial |
| RISK03 | Não aceitação do sistema por parte dos funcionários | Engajamento desde o início com treinamentos e coleta de feedback | Interface amigável e suporte contínuo no uso da solução |
| RISK06 | Custos elevados dos serviços Cloud | Planejamento de recursos e uso de ferramentas de monitoramento de custos | Otimização da infraestrutura e uso de serviços sob demanda |
| RISK01 | Desmotivação/Desfalque da equipe | Bons benefícios, reconhecimento e incentivo | Sempre realizar a documentação adequada do desenvolvimento e tracking do desempenho |
| RISK07 | Ausência de especialistas de Produtos Químicos na empresa | Consultoria externa e capacitação da equipe | Criar uma base de conhecimento acessível sobre o tema |
| RISK10 | Funcionário ou Gestor não se adaptar ao sistema | Treinamentos e manuais de uso prático | Interface simples, com suporte técnico e canais de ajuda rápida |
| RISK08 | Tarefas complexas demais para desenvolvimento durante os laboratórios | Divisão antecipada das tarefas por complexidade e definição de prioridades | Adaptação dos requisitos para o escopo viável dentro do cronograma |
| RISK04 | Alteração da Norma das FISPQs pelo órgão regulamentador | Acompanhamento de atualizações legais e relacionamento com órgãos reguladores | Arquitetura de sistema preparada para mudanças frequentes |
| RISK02 | Empresa optar pelo método tradicional que já usam | Apresentação de cases de sucesso e testes comparativos | Suporte e onboarding facilitado para transição gradual |

## Plano de Contingência de Riscos

| Identificador | Descrição do Risco | Ação de Contingência |
|---------------|--------------------|-----------------------|
| RISK05 | Alteração no modelo/formato de armazenamento das FISPQs | Desenvolver um adaptador de compatibilidade para os novos formatos e manter equipe técnica pronta para mudanças emergenciais |
| RISK09 | Falta de infraestrutura para disponibilizar o software | Migrar rapidamente para uma infraestrutura terceirizada (ex: cloud pública) ou replanejar a entrega com foco em disponibilidade mínima viável |
| RISK03 | Não aceitação do sistema por parte dos funcionários | Coletar feedback e promover mudanças na interface |
| RISK06 | Custos elevados dos serviços Cloud | Migrar para outro provedor mais econômico ou limitar recursos não essenciais temporariamente |
| RISK01 | Desmotivação/Desfalque da equipe | Substituir membros da equipe e redistribuir tarefas emergenciais até estabilização; reavaliar prazos |
| RISK07 | Ausência de especialistas de Produtos Químicos na empresa | Buscar parceiros técnicos ou consultorias externas especializadas para apoiar nos pontos críticos |
| RISK10 | Funcionário ou Gestor não se adaptar ao sistema | Acompanhar individualmente os casos críticos e considerar a substituição da função ou reforço técnico assistido |
| RISK08 | Tarefas complexas demais para desenvolvimento durante os laboratórios | Repriorizar funcionalidades e postergar itens mais complexos para ciclos futuros; realocar esforços em entregas viáveis |
| RISK04 | Alteração da Norma das FISPQs pelo órgão regulamentador | Adaptação do sistema de categorização para corresponder com a nova norma |
| RISK02 | Empresa optar pelo método tradicional que já usam | Encerrar a proposta e redirecionar os esforços para novos clientes com maior aderência à inovação |

# Cronograma
![cronograma](https://media.discordapp.net/attachments/1289594653204811941/1370582454636773528/cronograma.png?ex=682005e1&is=681eb461&hm=bc3230d0366f53527378da3f15ac2a1135c01aa86f7cc79b321f734846d1031b&=&format=webp&quality=lossless&width=1768&height=471)

# Quadro Kanban
![kanban](https://media.discordapp.net/attachments/1289594653204811941/1370582455525965924/kanban.png?ex=682005e1&is=681eb461&hm=735440a60cfe1af59cc1d193df23225505c34600f6c96926acd5c599dbf539e2&=&format=webp&quality=lossless)

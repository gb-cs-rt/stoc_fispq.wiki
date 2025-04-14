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
|--|--|--|--|--|
| RISK01 | Desmotivação/Desfalque da equipe | Baixa | Alto | Média |
| RISK02 | Empresa optar pelo método tradicional que já usam | Baixa | Médio | Média |
| RISK03 | Não se adequar a como o mercado está funcionando | Baixa | Médio | Baixa |
| RISK04 | Custos elevados | Alta | Alto | Alta |
| RISK05 | Ausência de especialistas de Produtos Químicos na empresa | Baixa | Alto | Média |
| RISK06 | Processo de desenvolvimento demorado | Média | Médio | Média |
| RISK07 | Indisponibilidade de componentes | Média | Alto | Média |
| RISK08 | Empresa não disponibilizar acessibilidade para o software | Baixa | Médio | Baixa |
| RISK09 | Funcionário não ter facilidade com tecnologia | Baixa | Médio | Baixa |

## Plano de Mitigação de Riscos

| Identificador | Descrição do Risco | Ação de mitigação (probabilidade) | Ação de mitigação (Impacto) |
|--|--|--|--|
| RISK01 | Desmotivação/Desfalque da equipe | Bons benefícios, reconhecimento e incentivo | Automatizar processos para reduzir dependência de equipe |
| RISK02 | Empresa optar pelo método tradicional que já usam | Comprovar eficiência com demonstrações e cases de sucesso | Oferecer suporte e treinamento contínuo para adaptação |
| RISK03 | Não se adequar a como o mercado está funcionando | Monitoramento de tendências e feedback de clientes | Adaptação ágil do produto às necessidades do mercado |
| RISK04 | Custos elevados | Busca por alternativas mais econômicas e parcerias estratégicas | Redução de custos com otimização de processos |
| RISK05 | Ausência de especialistas de Produtos Químicos na empresa | Consultoria externa e capacitação da equipe | Criar uma base de conhecimento acessível sobre o tema |
| RISK06 | Processo de desenvolvimento demorado | Definir prazos realistas e realizar entregas incrementais | Uso de metodologias ágeis para otimizar o fluxo de trabalho |
| RISK07 | Indisponibilidade de componentes | Identificação prévia de fornecedores alternativos | Manutenção de um estoque mínimo de segurança |
| RISK08 | Empresa não disponibilizar acessibilidade para o software | Incentivar a importância da acessibilidade e seguir boas práticas | Criar uma versão acessível com opções de personalização |
| RISK09 | Funcionário não ter facilidade com tecnologia | Treinamentos e guias de uso simplificados | Interface intuitiva e suporte técnico disponível |

## Plano de Contingência de Riscos

| Identificador | Descrição do Risco | Ação de Contingência |
|--|--|--|
| RISK01 | Desmotivação/Desfalque da equipe | Substituir a equipe |
| RISK02 | Empresa optar pelo método tradicional que já usam | Mudar de empresa |
| RISK03 | Não se adequar a como o mercado está funcionando | Mudar todo o sistema |
| RISK04 | Custos elevados | - |
| RISK05 | Ausência de especialistas de Produtos Químicos na empresa | Contratar nossos próprios especialistas |
| RISK06 | Processo de desenvolvimento demorado | Refazer todo o planjemaneto |
| RISK07 | Indisponibilidade de componentes | Esperar |
| RISK08 | Empresa não disponibilizar acessibilidade para o software | Mudar de empresa |
| RISK09 | Funcionário não ter facilidade com tecnologia | Substituir funcionário |

## Monitoramento de Riscos

| Identificador | Descrição do Risco | Mitigação | Contingência | Status |
|--|--|--|--|--|
| RISK01 | Desmotivação/Desfalque da equipe | Oferecer bons benefícios, reconhecimento e incentivo | Substituir a equipe | Monitorado |
| RISK02 | Empresa optar pelo método tradicional que já usam | Comprovar eficiência com demonstrações, cases de sucesso e suporte contínuo | Mudar de empresa | Em Progresso |
| RISK03 | Não se adequar a como o mercado está funcionando | Monitoramento de tendências, coleta de feedback e adaptação ágil do produto | Mudar todo o sistema | Em Avaliação |
| RISK04 | Custos elevados | Buscar alternativas econômicas, parcerias estratégicas e otimização de processos | Sem ação definida | Crítico |
| RISK05 | Ausência de especialistas de Produtos Químicos na empresa | Consultoria externa, capacitação da equipe e criação de base de conhecimento | Contratar especialistas internos | Em Análise |
| RISK06 | Processo de desenvolvimento demorado | Definir prazos realistas, realizar entregas incrementais e utilizar metodologias ágeis | Refazer todo o planejamento | Monitorado |
| RISK07 | Indisponibilidade de componentes | Identificar fornecedores alternativos e manter um estoque mínimo de segurança | Ajustar cronograma/esperar reposição | Sob Observação |
| RISK08 | Empresa não disponibilizar acessibilidade para o software | Incentivar a importância da acessibilidade, seguir boas práticas e criar versão acessível | Mudar de empresa | Em Avaliação |
| RISK09 | Funcionário não ter facilidade com tecnologia | Oferecer treinamentos, guias simplificados, interface intuitiva e suporte técnico | Substituir o funcionário | Monitorado |

# Cronograma
![cronograma](https://github.com/gb-cs-rt/stoc_fispq/blob/main/Imagens/cronograma.png?raw=true)

# Quadro Kanban
![kanban](https://github.com/gb-cs-rt/stoc_fispq/blob/main/Imagens/kanban.png?raw=true)

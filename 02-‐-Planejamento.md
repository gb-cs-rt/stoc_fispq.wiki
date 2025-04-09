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

# Estimativa baseada em ponto por UC
## UC01: Cadastrar-se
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

## UC02: Identificar-se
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

## UC03: Visualizar lista de produtos químicos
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

## UC04: Buscar por nome de produto químico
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

## UC05: Selecionar categoria de informação desejada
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

## UC06: Selecionar subcategoria de informação desejada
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

## UC07: Cadastrar nova FISPQ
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

## Estimativas baseadas em PUC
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

# Estimativa de Prazo
### A produtividade média da empresa é de 20 horas/PUC
### Total de PUC: 33,5
### 20% a mais de horas pelos riscos
### Total de horas utilizadas: (33,5 x 20) x 1,2 = 804h
### Total de dias de desenvolvimento: (804 / 4) / 8 = 25,125 dias (arrendado para 25 dias, ou seja, 800h)
### Equipe de 4 pessoas
### Jornada de 8 horas diárias
### Reunião de Kickoff: 1 dia = 32h
### Reunião de Planejamento: 2 dia = 64h 
### Total de dias utilizados: ((800/ 4) / 8) + 1 + 2 = 28 dias, ou seja, 896h

# Estimativa de Custo
### Valor Hora de trabalho: R$70,00 
### Custo total: 896 x 70 = R$62.720,00

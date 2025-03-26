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
| Simples | Funcionário | 1 |
|  |  | Total = 1 |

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
| Simples | Funcionário | 1 |
|  |  | Total = 1 |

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
| Simples | Funcionário | 1 |
|  |  | Total = 1 |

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
| Simples | Gestor | 1 |
|  |  | Total = 1 |

| Tipo de manipulação de dados | Descrição | Valor | 
|--|--|--|
| Complexa | Inserir e/ou atualizar nova FISPQ | 3 |
|  |  | Total = 3 |

## Estimativas baseadas em PUC
| Casos de uso | Tipo de interação | Regas de negócio | Entidades | Tipos de manipulação | Total de PNAs | Coeficiente | PA | DA | PUC | Total PUC |
|--|--|--|--|--|--|--|--|--|--|--|
| UC01: Cadastrar-se | Média e Complexa | Simples | Média | Média | 10 | 1 |  | 18 | 20h/puc |  |
| UC02: Identificar-se | Média e Complexa | Simples | Média | Simples | 9 | 1 |  | 18 | 20h/puc |  |
| UC03: Visualizar lista de produtos químicos | Média e Complexa | Simples | Média | Simples | 9 | 1 |  | 18 | 20h/puc |  |
| UC04: Buscar por nome de produto químico | Média e Complexa | Simples | Simples | Simples | 8 | 1 |  | 18 | 20h/puc |  |
| UC05: Selecionar categoria de informação desejada | Média e Complexa | Simples | Média | Simples | 8 | 1 |  | 18 | 20h/puc |  |
| UC06: Selecionar subcategoria de informação desejada | Média e Complexa | Simples | Média | Simples | 8 | 1 |  | 18 | 20h/puc |  |
| UC07: Cadastrar nova FISPQ | Média e Complexa | Média | Simples | Complexa | 11 | 1 |  | 18 | 20h/puc |  |


















## Requisitos Não Funcionais
| ID | Descrição do Requisito |
|--|--|
| RNF01 | O Gestor/Funcionário deve se autenticar com login e senha para consultar as FISPQ|
| RNF02 | O sistema somente deve permitir que o Gestor cadastre novas funcionários |
| RNF03 | O sistema somente deve permitir que o Gestor cadastre novas FISPQ |
| RNF04 | Todas as telas devem ser carregadas em até 2 segundos |
| RNF05 | O sistema deve estar disponível 24/7 |
| RNF06 | O sistema deve permitir o cadastro de muitas fichas |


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
|  |  |  |
|  |  | Total =  |

| Tipo de manipulação de dados | Descrição | Valor | 
|--|--|--|
| Média |  |  |
|  |  | Total =  |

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
|  |  |  |
|  |  | Total =  |

| Tipo de manipulação de dados | Descrição | Valor | 
|--|--|--|
|  |  |  |
|  |  | Total =  |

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
|  |  |  |
|  |  | Total =  |

| Tipo de manipulação de dados | Descrição | Valor | 
|--|--|--|
|  |  |  |
|  |  | Total =  |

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
|  |  |  |
|  |  | Total =  |

| Tipo de manipulação de dados | Descrição | Valor | 
|--|--|--|
|  |  |  |
|  |  | Total =  |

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
|  |  |  |
|  |  | Total =  |

| Tipo de manipulação de dados | Descrição | Valor | 
|--|--|--|
|  |  |  |
|  |  | Total =  |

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
|  |  |  |
|  |  | Total =  |

| Tipo de manipulação de dados | Descrição | Valor | 
|--|--|--|
|  |  |  |
|  |  | Total =  |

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
|  |  |  |
|  |  | Total =  |

| Tipo de manipulação de dados | Descrição | Valor | 
|--|--|--|
|  |  |  |
|  |  | Total =  |

## Estimativas baseadas em PUC
| Casos de uso | Tipo de interação | Regas de negócio | Entidades | Tipos de manipulação | Total de PNAs | Coeficiente | PA | DA | PUC | Total PUC |
|--|--|--|--|--|--|--|--|--|--|--|
| UC01: Cadastrar-se |  |  |  |  |  | 1 |  |  |  |  |
| UC02: Identificar-se |  |  |  |  |  | 1 |  |  |  |  |
| UC03: Visualizar lista de produtos químicos |  |  |  |  |  | 1 |  |  |  |  |
| UC04: Buscar por nome de produto químico |  |  |  |  |  | 1 |  |  |  |  |
| UC05: Selecionar categoria de informação desejada | Média e Complexa | Simples | Média | Simples | 9 | 1 | 9 | 18 | 20h/puc | 4,5 |
| UC06: Selecionar subcategoria de informação desejada | Média e Complexa | Simples | Média | Simples | 9 | 1 | 9 | 18 | 20h/puc | 4,5 |
| UC07: Cadastrar nova FISPQ |  |  |  |  |  | 1 |  |  |  |  |


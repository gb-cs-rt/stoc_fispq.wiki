# Fase de Análise

## Operações candidatas

| Operações | Processo To Be | Casos de Uso |
|--|--|--|
| + Buscar lista de produtos químicos | X | X |
| + Buscar funcionário | X |  |
| + Inserir funcionário | X |  |
| + Inserir gestor | X |  |
| + Transcrever FISPQ | X |  |
| + Categorizar informações da FISPQ | X |  |
| + Inserir FISPQ no banco de dados | X |  |
| + Buscar categorias da FISPQ | X | X |
| + Buscar subcategorias da FISPQ | X | X |
| + Buscar dados de cadastro do gestor |  | X |
| + Buscar dados de cadastro do funcionário |  | X |
| + Validar dados de cadastro do gestor |  | X |
| + Validar dados de cadastro do funcionário |  | X |
| + Exibir mensagem de sucesso do cadastro |  | X |
| + Exibir mensagem de erro do cadastro |  | X |
| + Coletar dados de login do gestor |  | X |
| + Validar dados de login do gestor |  | X |
| + Coletar dados de login do funcionario |  | X |
| + Validar dados de login do funcionario |  | X |
| + Exibir mensagem de sucesso do login |  | X |
| + Exibir mensagem de erro do login |  | X |
| + Coletar nome do produto para busca |  | X |
| + Coletar arquivo da FISPQ para cadastro |  | X |
| + Coletar confirmação do arquivo da FISPQ |  | X |
| + Exibir mensagem de erro no cadastro de nova FISPQ |  | X |
| + Exibir mensagem de sucesso no cadastro de nova FISPQ |  | X |

## Operações Agrupadas

### Serviços do Sistema

#### Operações
| << Serviço: Gestor >> |
|--|
| + Buscar dados de cadastro do gestor |
| + Validar dados de cadastro do gestor |
| + Coletar dados de login do gestor |
| + Validar dados de login do gestor |
| + Inserir gestor |

---

#### Operações
| << Serviço: Funcionário >> |
|--|
| + Buscar dados de cadastro do funcionário |
| + Validar dados de cadastro do funcionário |
| + Coletar dados de login do funcionário |
| + Validar dados de login do funcionário |
| + Buscar funcionário |
| + Inserir funcionário |

---

#### Operações
| << Serviço: FISPQ (Ficha de Informação de Segurança de Produto Químico) >> |
|--|
| + Buscar lista de produtos químicos |
| + Buscar categorias da FISPQ |
| + Buscar subcategorias da FISPQ |
| + Coletar nome do produto para busca |

---

#### Operações

| << Serviço: Cadastro de Ficha (FISPQ) >> |
|--|
| + Coletar arquivo da FISPQ para cadastro |
| + Coletar confirmação do arquivo da FISPQ |
| + Transcrever FISPQ |
| + Categorizar informações da FISPQ |
| + Inserir FISPQ no banco de dados |

> Serviço exclusivo que realiza o fluxo completo: upload do arquivo, transcrição, categorização e inserção no banco de dados.

---

#### Operações

| << Serviço: Mensageria >> |
|--|
| + Exibir mensagem de sucesso do cadastro |
| + Exibir mensagem de erro do cadastro |
| + Exibir mensagem de sucesso do login  |
| + Exibir mensagem de erro do login |
| + Exibir mensagem de erro no cadastro de nova FISPQ |
| + Exibir mensagem de sucesso no cadastro de nova FISPQ |
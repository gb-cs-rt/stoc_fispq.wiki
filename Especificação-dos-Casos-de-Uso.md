### UC-01 Cadastrar-se
| Identificação    | UC-01 Cadastrar-se |
| --------------- | ------------------ |
| Função          | Permitir que um novo Funcionário/Gestor se cadastre no sistema |
| Atores         | Funcionário, Gestor |
| Pré-condição   | O Funcionário/Gestor deve ter acesso ao sistema |
| Pós-condição   | O Funcionário/Gestor está cadastrado e pode se autenticar no sistema |
| Fluxo Principal | 1. O Funcionário/Gestor acessa a tela de cadastro.<br>2. O sistema solicita os dados obrigatórios (nome, e-mail, senha).<br>3. O Funcionário/Gestor preenche os dados e confirma o cadastro.<br>4. O sistema valida os dados e cria um novo perfil.<br>5. O sistema exibe uma mensagem de sucesso. |
| Fluxo Alternativo | 3a. Se os dados estiverem incorretos ou incompletos, o sistema exibe uma mensagem de erro e solicita correção. |
| Fluxo de Exceção | 4a. Se houver erro no cadastro, o sistema informa o usuário e não cria o perfil. |

---

### UC-02 Identificar-se
| Identificação    | UC-02 Identificar-se |
| --------------- | -------------------- |
| Função         | Permitir que o Funcionário/Gestor se autentique no sistema |
| Atores        | Funcionário, Gestor |
| Pré-condição  | O Funcionário/Gestor deve estar cadastrado no sistema |
| Pós-condição  | O Funcionário/Gestor está autenticado e autorizado a acessar funcionalidades do sistema |
| Fluxo Principal | 1. O Funcionário/Gestor acessa a tela de login.<br>2. O sistema solicita credenciais (e-mail e senha).<br>3. O Funcionário/Gestor insere os dados e confirma.<br>4. O sistema valida as credenciais.<br>5. Se os dados forem válidos, o sistema autentica o Funcionário/Gestor e redireciona para a página inicial. |
| Fluxo Alternativo | 3a. Se o Funcionário/Gestor esquecer a senha, pode solicitar redefinição via e-mail. |
| Fluxo de Exceção | 4a. Se os dados estiverem incorretos, o sistema exibe uma mensagem de erro e impede o login. |

---

### UC-03 Visualizar lista de produtos químicos
| Identificação    | UC-03 Visualizar lista de produtos químicos |
| --------------- | -------------------------------------------- |
| Função         | Exibir ao Funcionário/Gestor a lista completa de produtos químicos cadastrados |
| Atores        | Funcionário, Gestor |
| Pré-condição  | O Funcionário/Gestor deve estar autenticado |
| Pós-condição  | O Funcionário/Gestor visualiza a lista de produtos químicos |
| Fluxo Principal | 1. O Funcionário/Gestor acessa a página inicial.<br>2. O sistema exibe a lista de produtos químicos disponíveis.<br>3. O Funcionário/Gestor pode percorrer a lista e visualizar detalhes dos produtos. |
| Fluxo Alternativo | - |
| Fluxo de Exceção | - |

---

### UC-04 Buscar por nome de produto químico
| Identificação    | UC-04 Buscar por nome de produto químico |
| --------------- | ----------------------------------------- |
| Função         | Permitir que o Funcionário/Gestor encontre um produto químico específico pelo nome |
| Atores        | Funcionário, Gestor |
| Pré-condição  | O Funcionário/Gestor deve estar autenticado |
| Pós-condição  | O sistema exibe os produtos químicos que correspondem à busca |
| Fluxo Principal | 1. O Funcionário/Gestor acessa a página inicial.<br>2. O sistema exibe um campo para digitação do nome do produto.<br>3. O Funcionário/Gestor insere o nome e confirma a busca.<br>4. O sistema exibe os produtos encontrados. |
| Fluxo Alternativo | 4a. Se não houver produtos correspondentes, o sistema exibe uma mensagem informando que nada foi encontrado. |
| Fluxo de Exceção | - |

---

### UC-05 Selecionar categoria de informação desejada
| Identificação    | UC-05 Selecionar categoria de informação desejada |
| --------------- | -------------------------------------------------- |
| Função         | Permitir que o Funcionário/Gestor selecione uma categoria de informações de segurança |
| Atores        | Funcionário, Gestor |
| Pré-condição  | O Funcionário/Gestor deve estar autenticado e ter acessado um produto químico |
| Pós-condição  | O sistema exibe as subcategorias disponíveis dentro da categoria escolhida |
| Fluxo Principal | 1. O Funcionário/Gestor acessa um produto químico.<br>2. O sistema exibe as categorias disponíveis.<br>3. O Funcionário/Gestor seleciona a categoria desejada.<br>4. O sistema exibe as informações correspondentes. |
| Fluxo Alternativo | 3a. Se nenhuma categoria for selecionada, o sistema mantém a página inalterada. |
| Fluxo de Exceção | - |

---

### UC-06 Selecionar subcategoria de informação desejada
| Identificação    | UC-06 Selecionar subcategoria de informação desejada |
| --------------- | ---------------------------------------------------- |
| Função         | Permitir que o Funcionário/Gestor selecione uma subcategoria dentro da categoria escolhida |
| Atores        | Funcionário, Gestor |
| Pré-condição  | O Funcionário/Gestor deve ter selecionado uma categoria de informação |
| Pós-condição  | O sistema exibe os detalhes da subcategoria selecionada |
| Fluxo Principal | 1. O Funcionário/Gestor visualiza a lista de subcategorias.<br>2. O Funcionário/Gestor escolhe a subcategoria desejada.<br>3. O sistema exibe as informações correspondentes. |
| Fluxo Alternativo | 2a. Se nenhuma subcategoria for selecionada, o sistema mantém a página inalterada. |
| Fluxo de Exceção | - |

---

### UC-07 Cadastrar nova FISPQ
| Identificação    | UC-07 Cadastrar nova FISPQ |
| --------------- | -------------------------- |
| Função         | Permitir que um gestor cadastre uma nova FISPQ no sistema |
| Atores        | Gestor |
| Pré-condição  | O usuário deve estar autenticado como gestor |
| Pós-condição  | A nova FISPQ é adicionada ao banco de dados e fica disponível para consulta |
| Fluxo Principal | 1. O gestor acessa a tela de cadastro de FISPQ.<br>2. O sistema solicita as informações necessárias (produto, categoria, segurança, etc.).<br>3. O gestor preenche os dados e confirma.<br>4. O sistema valida as informações e armazena a nova FISPQ.<br>5. O sistema exibe uma mensagem de sucesso. |
| Fluxo Alternativo | 3a. Se os dados estiverem incompletos, o sistema exibe uma mensagem de erro e solicita correção. |
| Fluxo de Exceção | 4a. Se houver erro no cadastro, o sistema informa o usuário e não finaliza a operação. |

# Fase de Modelagem

## Modelo de Processo As Is

### Consulta às FISPQ's
![image](https://media.discordapp.net/attachments/1289594653204811941/1370582633116860416/modelo_as_is.png?ex=6820060b&is=681eb48b&hm=530f42417ebb03df9e4ae2edc0f87fc4a23d8c07b4f17a4b153035ec0eada795&=&format=webp&quality=lossless&width=1032&height=864)

## Modelos de Processo To Be

### Cadastro de Nova FISPQ
![image](https://media.discordapp.net/attachments/1289594653204811941/1370582634002124840/modelo_to_be_cadastro_ficha.png?ex=6820060c&is=681eb48c&hm=aab29f2305fc9210b11792e913c1401e2fffdda5f3353121fd07f8f620a1ef30&=&format=webp&quality=lossless&width=1768&height=371)

### Consulta às FISPQ's
![image](https://media.discordapp.net/attachments/1289594653204811941/1370582634429939762/modelo_to_be_consulta.png?ex=6820060c&is=681eb48c&hm=5c6f4ec3fa210742f025a6e11753c14010daf7f3372235bc7326b0dbecda6712&=&format=webp&quality=lossless&width=1768&height=253)

## Detalhamento das tarefas do processo

| Nome da tarefa | Dados de entrada | Detalhamento do passa a passo da tarefa | Dados de saída                                                                                                                                                           
|--|--|--|--|
| Buscar por nome do produto químico | Nome do produto | O funcionário acessa a barra de pesquisa do sistema e insere o nome do produto químico do qual deseja consultar as informações de segurança. | Categorias de informação do produto  |
| Selecionar categoria de informação desejada | Categoria desejada | O funcionário acessa a página do produto químico e seleciona, entre as categorias disponíveis, a categoria de informação que deseja consultar (medidas de primeiros-socorros, manuseio e armazenamento, composição, entre outros). | Informações da categoria |
| Selecionar subcategoria de informação desejada | Subcategoria desejada | O funcionário acessa a página da categoria de informação que contém subcategorias (medidas de primeiros socorros, por exemplo) e seleciona a subcategoria de informação que deseja consultar (inalação, contato com a pele, contato com os olhos, ingestão, entre outros). | Informações da subcategoria |
| Cadastrar nova FISPQ | FISPQ | - O gestor acessa a página inicial do sistema e seleciona a opção “Cadastrar nova FISPQ”.<br>- O gestor submete o arquivo da FISPQ ao sistema (PDF, imagem, etc.)<br>- O gestor pré-visualiza o arquivo submetido para confirmar a submissão da ficha correta.<br>- O gestor envia o formulário de cadastro de nova ficha. | Não há |

## Diagrama de Casos de Uso
![image](https://media.discordapp.net/attachments/1289594653204811941/1370582454951219220/diagrama_casos_de_uso.png?ex=682005e1&is=681eb461&hm=a6a5872ddc8497e50cab2d13cbf6ef67ea3377380624db3646359f174b76755c&=&format=webp&quality=lossless&width=485&height=863)

## Especificação dos Casos de Uso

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

## Especificação das Regras de Negócio

#### RN01 – Somente usuários cadastrados como Gestores possuem permissão de inserir novas FISPQ’s no sistema.

#### RN02 – O sistema só deve aceitar FISPQ’s correspondentes com a norma vigente.

#### RN03 - Para consultar informações de segurança, o usuário deve estar logado no sistema

## Requisitos Não Funcionais
| ID | Descrição do Requisito |
|--|--|
| RNF01 | O Gestor/Funcionário deve se autenticar com login e senha para consultar as FISPQ. |
| RNF02 | Somente o Gestor deve possuir permissão de cadastrar novas FISPQ. |
| RNF03 | Todas as telas devem ser carregadas em até 2 segundos. |
| RNF04 | O tempo de consulta à ficha de segurança não deve ultrapassar 10 segundos. |
| RNF05 | O sistema deve estar disponível 24/7. |
| RNF06 | O sistema deve permitir o cadastro de, no mínimo, 10.000 fichas. |
| RNF07 | O sistema deve ser implementado utilizando o linguagem Python. |
| RNF08 | O sistema deve utilizar o modelo de linguagem natural Llama e o modelo de transcrição de imagem Tesseract. |
| RNF09 | As informações do sistema devem ser armazenadas no banco de dados Google Firebase. |

## Stakeholders ##
- <u>Funcionários de chão de fábrica</u>
- <u>Empresas que compram/utilizam produtos químicos</u>
- <u>Fornecedores de produtos químicos</u>
- <u>Transportadoras de produtos químicos</u>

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

#### Gestor - Operações
| << Serviço: Gestor >> |
|--|
| + Buscar dados de cadastro do gestor |
| + Buscar dados de login do gestor |
| + Inserir gestor |

---

#### Funcionário - Operações
| << Serviço: Funcionário >> |
|--|
| + Buscar dados de cadastro do funcionário |
| + Buscar dados de login do funcionário |
| + Buscar funcionário |
| + Inserir funcionário |

---

#### FISPQ (Ficha de Informação de Segurança de Produto Químico) - Operações
| << Serviço: FISPQ (Ficha de Informação de Segurança de Produto Químico) >> |
|--|
| + Buscar lista de produtos químicos |
| + Buscar categorias da FISPQ |
| + Buscar subcategorias da FISPQ |
| + Buscar FISPQ pelo nome do produto |
| + Inserir FISPQ no banco de dados |

---

#### Cadastrar Ficha (FISPQ) - Operações

| << Serviço: Cadastrar Ficha (FISPQ) >> |
|--|
| + Coletar arquivo da FISPQ para cadastro |
| + Coletar confirmação do arquivo da FISPQ |
| + Transcrever FISPQ |
| + Categorizar informações da FISPQ |

> Serviço exclusivo que realiza o fluxo completo: upload do arquivo, transcrição, categorização e inserção no banco de dados.

---

#### Validar Informações - Operações

| << Serviço: Validar Informações >> |
|--|
| + Validar dados de cadastro do gestor |
| + Validar dados de login do gestor |
| + Validar dados de cadastro do funcionário |
| + Validar dados de login do funcionário |

---

#### Enviar Mensagem - Operações

| << Serviço: Enviar Mensagem >> |
|--|
| + Exibir mensagem de sucesso do cadastro |
| + Exibir mensagem de erro do cadastro |
| + Exibir mensagem de sucesso do login  |
| + Exibir mensagem de erro do login |
| + Exibir mensagem de erro no cadastro de nova FISPQ |
| + Exibir mensagem de sucesso no cadastro de nova FISPQ |

### Camadas de Serviço

![image](https://media.discordapp.net/attachments/1289594653204811941/1370582456758964234/CamadaDeServico.png?ex=682005e1&is=681eb461&hm=33af8fd06afc42639c4d80e2bda1a65418316603f860c3097156a0ccedd823d6&=&format=webp&quality=lossless&width=1477&height=864)

## Análise de Gap

Considerando o contexto do nosso projeto, não há atualmente nenhum repositório ou registro de serviços existente na organização. Isso significa que esta é a primeira iniciativa de desenvolvimento e implementação de serviços dentro do ambiente organizacional.

Dessa forma, a etapa de Análise de Gap — cujo objetivo é identificar lacunas entre os serviços candidatos e os serviços já existentes — não se aplica ao nosso cenário. Não há base de serviços pré-existente que possa ser analisada ou reutilizada, o que inviabiliza a identificação de sobreposições, reusos ou necessidades de mediação.

## Análise de Realização

Com base na justificativa apresentada acima, todos os serviços candidatos se enquadram no cenário de reuso "Operação não existente". Sendo assim, a estratégia de realização adotada para este projeto é a **implementação completa, do zero**, de todos os componentes de serviço identificados. Essa abordagem garante que todos os serviços necessários sejam construídos de forma alinhada aos requisitos do sistema e aos princípios da arquitetura orientada a serviços.

# Fase de Design

## Especificação de Contrato de Serviços

### Serviço Gestor

#### Gestor - Descrição
| Descrição | |
|--|--|
| Domínio | Produtos Químicos |
| Taxonomia | Serviço Entidade |
| Operações | + Buscar dados de cadastro do gestor<br>+ Buscar dados de login do gestor<br>+ Inserir gestor |

#### Gestor - Esquema de Mensagens

| << Mensagem >><br>DadosCadastroGestor |
|--|
| - Nome: string |
| - CPF: string |
| - Email: string |
| - Endereço: string |
| - RegistroGestor: string |

| << Mensagem >><br>DadosAuthGestor |
|--|
| - Email: string |
| - Senha: string |

#### Gestor - Interface de Serviço

| << Interface Serviço >><br>Gestor |
|--|
| + Buscar dados de cadastro do gestor<br>**input:** CPF: string<br>**output:** gestor:DadosCadastroGestor |
| + Buscar dados de login do gestor<br>**input:** Email: string<br>**output:** gestor:DadosAuthGestor |
| + Inserir gestor<br>**input:** gestor:DadosCadastroGestor, gestor:DadosAuthGestor <br>**output:** sucesso: bool |

#### Gestor - Políticas de Serviço
| Política | Como |
|--|--|
| Autenticação | Multifatores via e-mail |
| Autorização | Serviços do mesmo domínio |
| Criptografia | Criptografia de Hash para senhas  |
| Limites de Uso | Limitado pela disponibilidade do Banco de Dados |

#### Gestor - Service Level Agreements
| SLA| Como |
|--|--|
| Disponibilidade | 99,9% do tempo mensal |
| Tempo de resposta | Tempo médio de resposta para as operações principais não deve ultrapassar 2000 ms em 95% das chamadas. |
| Taxa de sucesso | Taxa de sucesso mínima de 99,5% para requisições válidas |
| Capacidade de processamento | 10 requisições/s |
| Suporte Técnico | Resposta em até 24h úteis |

### Diagrama de Realização

![image](https://media.discordapp.net/attachments/1289594653204811941/1370599977721663531/diagrama_realizacao_gestor.png?ex=68201633&is=681ec4b3&hm=14ce9abb6fa4a07bec11630d109c65636aca4341fe152fd6df2d19768668f4df&=&format=webp&quality=lossless&width=733&height=864)

---

### Serviço Funcionário

#### Funcionário - Descrição
| Descrição | |
|--|--|
| **Domínio** | Produtos Químicos |
| **Taxonomia** | Serviço Entidade |
| **Operações** | + Buscar dados de cadastro do funcionário<br>+ Buscar dados de login do funcionário<br>+ Buscar funcionário<br>+ Inserir funcionário |

#### Funcionário - Esquema de Mensagens

| << Mensagem >><br>DadosCadastroFuncionario |
|--|
| - Nome: string |
| - CPF: string |
| - Email: string |
| - Setor: string |
| - RegistroFuncionario: string |

| << Mensagem >><br>DadosAuthFuncionario |
|--|
| - Email: string |
| - Senha: string |

#### Funcionário - Interface de Serviço

| << Interface Serviço >><br>Funcionário |
|--|
| + Buscar dados de cadastro do funcionário<br>**input:** CPF: string<br>**output:** funcionario:DadosCadastroFuncionario |
| + Buscar dados de login do funcionário<br>**input:** Email: string<br>**output:** funcionario:DadosAuthFuncionario |
| + Buscar funcionário por nome<br>**input:** Nome: string<br>**output:** funcionario:DadosCadastroFuncionario |
| + Inserir funcionário<br>**input:** funcionario:DadosCadastroFuncionario, funcionario:DadosAuthFuncionario <br>**output:** sucesso: bool |

#### Funcionário - Políticas de Serviço
| Política | Como |
|--|--|
| Autenticação | Multifatores via e-mail |
| Autorização | Serviços do mesmo domínio |
| Criptografia | Criptografia de Hash para senhas  |
| Limites de Uso | Limitado pela disponibilidade do Banco de Dados |

#### Funcionário - Service Level Agreements
| SLA | Como |
|--|--|
| Disponibilidade | 99,9% do tempo mensal |
| Tempo de resposta | Tempo médio de resposta para as operações principais não deve ultrapassar 2000 ms em 95% das chamadas. |
| Taxa de sucesso | Taxa de sucesso mínima de 99,5% para requisições válidas |
| Capacidade de processamento | 10 requisições/s |
| Suporte Técnico | Resposta em até 24h úteis |

### Diagrama de Realização

![image](https://media.discordapp.net/attachments/1289594653204811941/1370599977327263905/diagrama_realizacao_funcionario.png?ex=68201633&is=681ec4b3&hm=65b41383f815c9ba04a83fd2e87d647831619daaaefe61191f1e0d8c0b96ece9&=&format=webp&quality=lossless&width=971&height=864)

---

### Serviço FISPQ (Ficha de Informação de Segurança de Produto Químico)

#### FISPQ - Descrição
| Descrição | |
|--|--|
| **Domínio** | Produtos Químicos |
| **Taxonomia** | Serviço Entidade |
| **Operações** | + Buscar lista de produtos químicos<br>+ Buscar categorias da FISPQ<br>+ Buscar subcategorias da FISPQ<br>+ Buscar FISPQ pelo nome do produto<br>+ Inserir FISPQ no banco de dados |

---

#### FISPQ - Esquema de Mensagens

| << Mensagem >><br>ProdutoQuimico |
|--|
| - Nome do Produto: texto |
| - Código do Produto: texto |
| - Data de Cadastro: data |

| << Mensagem >><br>DetalhesFISPQ |
|--|
| - Nome do Produto: texto |
| - Categorias: lista |
| - Subcategorias: lista |
| - Informações: lista de pares (seção, conteúdo) |

---

#### FISPQ - Interface de Serviço

| << Interface Serviço >><br>FISPQ |
|--|
| + Buscar lista de produtos químicos<br>**input:** nenhum<br>**output:** lista de fispq:ProdutoQuimico |
| + Buscar categorias da FISPQ<br>**input:** nenhum<br>**output:** categorias: lista |
| + Buscar subcategorias da FISPQ<br>**input:** nenhum<br>**output:** subcategorias: lista |
| + Buscar FISPQ pelo nome do produto<br>**input:** nome_produto: string<br>**output:** fispq:DetalhesFISPQ |
| + Inserir FISPQ no banco de dados<br>**input:** fispq:DetalhesFISPQ, fispq:ProdutoQuimico<br>**output:** sucesso: bool |

---

#### FISPQ - Políticas de Serviço
| Política | Como |
|--|--|
| **Autenticação** | Necessária apenas para gestores ao cadastrar novas FISPQs |
| **Autorização** | Consulta liberada apenas para usuários autenticados |
| **Criptografia** | Todos os dados são transmitidos com segurança (HTTPS) |
| **Limites de Uso** | 50 requisições por minuto por usuário autenticado |

---

#### FISPQ - Service Level Agreements
| SLA | Como |
|--|--|
| Disponibilidade | 99,9% do tempo mensal |
| Tempo de resposta | Tempo médio de resposta para as operações principais não deve ultrapassar 2000 ms em 95% das chamadas. |
| Taxa de sucesso | Taxa de sucesso mínima de 99,5% para requisições válidas |
| Capacidade de processamento | 10 requisições/s |
| Suporte Técnico | Resposta em até 24h úteis |

### Diagrama de Realização

![image](https://media.discordapp.net/attachments/1289594653204811941/1370599976945717358/diagrama_realizacao_fispq.png?ex=68201633&is=681ec4b3&hm=f42e1a58f11c29ca022ab60ef7de1da95f5071d48eab3866f07653f8ec927134&=&format=webp&quality=lossless&width=1165&height=864)

---

### Serviço Cadastrar Ficha (FISPQ)

#### Cadastrar Ficha - Descrição
| Descrição | |
|--|--|
| **Domínio** | Produtos Químicos |
| **Taxonomia** | Serviço Tarefa |
| **Operações** | + Coletar arquivo da FISPQ para cadastro<br>+ Coletar confirmação do arquivo da FISPQ<br>+ Transcrever FISPQ<br>+ Categorizar informações da FISPQ |

---

#### Cadastrar Ficha - Esquema de Mensagens

| << Mensagem >><br>ArquivoFISPQ |
|--|
| - Nome do Arquivo: texto |
| - Conteúdo em PDF: arquivo |
| - Tipo de Produto: texto |

| << Mensagem >><br>ConfirmacaoFISPQ |
|--|
| - Arquivo Validado: booleano |
| - Observações: texto |

| << Mensagem >><br>ResultadoProcessamento |
|--|
| - FISPQ Transcrita: texto |
| - Categorias Detectadas: lista |
| - Subcategorias Detectadas: lista |
| - Informações Organizadas: lista de pares (seção, conteúdo) |

---

#### Cadastrar Ficha - Interface de Serviço

| << Interface Serviço >><br>CadastrarFicha |
|--|
| + Coletar arquivo da FISPQ para cadastro<br>**input:** arquivo:ArquivoFISPQ<br>**output:** sucesso: bool |
| + Coletar confirmação do arquivo da FISPQ<br>**input:** confirmacao:ConfirmacaoFISPQ<br>**output:** sucesso: bool |
| + Transcrever FISPQ<br>**input:** arquivo:ArquivoFISPQ<br>**output:** FISPQ Transcrita: texto |
| + Categorizar informações da FISPQ<br>**input:** FISPQ Transcrita: texto<br>**output:** resultado:ResultadoProcessamento |

---

#### Cadastrar Ficha - Políticas de Serviço
| Política | Como |
|--|--|
| **Autenticação** | Exclusiva para gestores autenticados |
| **Autorização** | Somente usuários com permissão de cadastro de FISPQs |
| **Criptografia** | Dados sensíveis e arquivos trafegam por canal seguro (HTTPS) |
| **Limites de Uso** | Até 20 fichas por hora por usuário, limitado também pelo tamanho do banco (mínimo previsto: 10.000 fichas) |

---

#### Cadastrar Ficha - Service Level Agreements
| SLA | Como |
|--|--|
| Disponibilidade | 99,9% do tempo mensal |
| Tempo de resposta | Tempo médio de resposta para as operações principais deve estar entre 10s e 20s em 95% das chamadas. |
| Taxa de sucesso | Taxa de sucesso mínima de 99,5% para requisições válidas |
| Capacidade de processamento | 2 requisições/min |
| Suporte Técnico | Resposta em até 24h úteis |

### Diagrama de Realização

![image](https://media.discordapp.net/attachments/1289594653204811941/1370599976316698744/diagrama_realizacao_cadastrar-fispq.png?ex=68201632&is=681ec4b2&hm=8984513b5d66e5e5773e4684e57fb15b3d657f6f68b63029b793012365a78fb3&=&format=webp&quality=lossless&width=1149&height=864)

---

### Serviço Validar Informações

#### Validar Informações - Descrição
| Descrição | |
|--|--|
| **Domínio** | Produtos Químicos |
| **Taxonomia** | Serviço Utilitário |
| **Operações** | + Validar dados de cadastro do gestor<br>+ Validar dados de login do gestor<br>+ Validar dados de cadastro do funcionário<br>+ Validar dados de login do funcionário |

---

#### Validar Informações - Esquema de Mensagens

| << Mensagem >><br>ResultadoValidacao |
|--|
| - É Válido: booleano |
| - Motivo: texto |

---

#### Validar Informações - Interface de Serviço

| << Interface Serviço >><br>ValidarInformacoes |
|--|
| + Validar dados de cadastro do gestor<br>**input:** gestor:DadosCadastroGestor<br>**output:** resultado:ResultadoValidacao |
| + Validar dados de login do gestor<br>**input:** gestor:DadosAuthGestor<br>**output:** resultado:ResultadoValidacao |
| + Validar dados de cadastro do funcionário<br>**input:** funcionario:DadosCadastroFuncionario<br>**output:** resultado:ResultadoValidacao |
| + Validar dados de login do funcionário<br>**input:** funcionario:DadosAuthFuncionario<br>**output:** resultado:ResultadoValidacao |

---

#### Validar Informações - Políticas de Serviço
| Política | Como |
|--|--|
| **Autenticação** | Não aplicável |
| **Autorização** | Apenas serviços internos do domínio podem invocar |
| **Criptografia** | Criptografia de Hash para senhas |
| **Limites de Uso** | 100 requisições/s |

---

#### Validar Informações - Service Level Agreements
| SLA | Como |
|--|--|
| Disponibilidade | 99,9% do tempo mensal |
| Tempo de resposta | Tempo médio de resposta para as operações principais não deve ultrapassar 2000 ms em 95% das chamadas. |
| Taxa de sucesso | Taxa de sucesso mínima de 99,5% para requisições válidas |
| Capacidade de processamento | 100 requisições/s |
| Suporte Técnico | Resposta em até 24h úteis |

### Diagrama de Realização

![image](https://media.discordapp.net/attachments/1289594653204811941/1370599978845863998/diagrama_realizacao_validar.png?ex=68201633&is=681ec4b3&hm=2eeb83005f447d932d1be340f643256dd8c1fa9fa1b8394efc08c931d0016422&=&format=webp&quality=lossless&width=1353&height=864)

---

### Serviço Enviar Mensagem

#### Enviar Mensagem - Descrição
| Descrição | |
|--|--|
| **Domínio** | Produtos Químicos |
| **Taxonomia** | Serviço Utilitário |
| **Operações** | + Exibir mensagem de sucesso do cadastro<br>+ Exibir mensagem de erro do cadastro<br>+ Exibir mensagem de sucesso do login<br>+ Exibir mensagem de erro do login<br>+ Exibir mensagem de erro no cadastro de nova FISPQ<br>+ Exibir mensagem de sucesso no cadastro de nova FISPQ |

---

#### Enviar Mensagem - Esquema de Mensagens

| << Mensagem >><br>MensagemSistema |
|--|
| - Tipo: texto |
| - Conteúdo: texto |
| - Destinatário: texto |
| - DataHora: data |

| << Mensagem >><br>StatusMensagem |
|--|
| - Mensagem Enviada: booleano |
| - Canal: texto |
| - Código de Confirmação: texto |

---

#### Enviar Mensagem - Interface de Serviço

| << Interface Serviço >><br>EnviarMensagem |
|--|
| + Exibir mensagem de sucesso do cadastro<br>**input:** mensagem:MensagemSistema<br>**output:** status:StatusMensagem |
| + Exibir mensagem de erro do cadastro<br>**input:** mensagem:MensagemSistema<br>**output:** status:StatusMensagem |
| + Exibir mensagem de sucesso do login<br>**input:** mensagem:MensagemSistema<br>**output:** status:StatusMensagem |
| + Exibir mensagem de erro do login<br>**input:** mensagem:MensagemSistema<br>**output:** status:StatusMensagem |
| + Exibir mensagem de erro no cadastro de nova FISPQ<br>**input:** mensagem:MensagemSistema<br>**output:** status:StatusMensagem |
| + Exibir mensagem de sucesso no cadastro de nova FISPQ<br>**input:** mensagem:MensagemSistema<br>**output:** status:StatusMensagem |

---

#### Enviar Mensagem - Políticas de Serviço
| Política | Como |
|--|--|
| **Autenticação** | Não aplicável |
| **Autorização** | Chamado apenas por outros serviços do domínio |
| **Criptografia** | Comunicação interna protegida por canal seguro |
| **Limites de Uso** | Até 100 requisições por segundo |

---

#### Enviar Mensagem - Service Level Agreements
| SLA | Como |
|--|--|
| Disponibilidade | 99,9% do tempo mensal |
| Tempo de resposta | Tempo médio de resposta para as operações principais não deve ultrapassar 2000 ms em 95% das chamadas. |
| Taxa de sucesso | Taxa de sucesso mínima de 99,5% para requisições válidas |
| Capacidade de processamento | 100 requisições/s |
| Suporte Técnico | Resposta em até 24h úteis |

### Diagrama de Realização

![image](https://media.discordapp.net/attachments/1289594653204811941/1370599978350678057/diagrama_realizacao_mensagem.png?ex=68201633&is=681ec4b3&hm=d2091d3584a56d9f53356b0d617c04d5cc8c1f1842637d7883b9db6f6d859c02&=&format=webp&quality=lossless&width=1394&height=864)




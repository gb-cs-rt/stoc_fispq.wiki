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

# Fase de Modelagem

## Modelo de Processo As Is: Consulta às FISPQ's
![image](https://github.com/gb-cs-rt/stoc_fispq/blob/main/modelagem_as_is/modelo_as_is.png)

## Modelos de Processo To Be

### Modelo To Be: Cadastro de Nova FISPQ
![image](https://github.com/gb-cs-rt/stoc_fispq/blob/main/modelagem_to_be/modelo_to_be_cadastro_ficha.png)

### Modelo To Be: Consulta às FISPQ's
![image](https://github.com/gb-cs-rt/stoc_fispq/blob/main/modelagem_to_be/modelo_to_be_consulta.png)

## Detalhamento das tarefas do processo

| Nome da tarefa | Dados de entrada | Detalhamento do passa a passo da tarefa | Dados de saída                                                                                                                                                           
|--|--|--|--|
| Buscar por nome do produto químico | Nome do produto | O funcionário acessa a barra de pesquisa do sistema e insere o nome do produto químico do qual deseja consultar as informações de segurança. | Categorias de informação do produto  |
| Selecionar categoria de informação desejada | Categoria desejada | O funcionário acessa a página do produto químico e seleciona, entre as categorias disponíveis, a categoria de informação que deseja consultar (medidas de primeiros-socorros, manuseio e armazenamento, composição, entre outros). | Informações da categoria |
| Selecionar subcategoria de informação desejada | Subcategoria desejada | O funcionário acessa a página da categoria de informação que contém subcategorias (medidas de primeiros socorros, por exemplo) e seleciona a subcategoria de informação que deseja consultar (inalação, contato com a pele, contato com os olhos, ingestão, entre outros). | Informações da subcategoria |
| Cadastrar nova FISPQ | FISPQ | - O gestor acessa a página inicial do sistema e seleciona a opção “Cadastrar nova FISPQ”.<br>- O gestor submete o arquivo da FISPQ ao sistema (PDF, imagem, etc.)<br>- O gestor pré-visualiza o arquivo submetido para confirmar a submissão da ficha correta.<br>- O gestor envia o formulário de cadastro de nova ficha. | Não há |

## Diagrama de Casos de Uso
![image](https://github.com/gb-cs-rt/stoc_fispq/blob/main/diagrama_casos_de_uso.png)
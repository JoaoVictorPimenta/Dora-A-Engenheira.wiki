<html>
<body>
<!--StartFragment--><h2>Requisitos consolidados e priorizados (Coletivo)</h2>


Número do requisito | Descrição | Classificação | Dependências | Esforço | Relevância | Risco
-- | -- | -- | -- | -- | -- | --
1 - Criar lista | Possibilidade do usuário criar uma lista nova para agrupar os jogos de acordo com seus critérios. | Requisito Funcional | Não há dependência | Alto | Alta | Alto
2 - Consumo de API | O App fará um consumo de API que fornece os dados dos jogos existentes no mundo. | Requisito não Funcional | Não há dependência | Médio | Alta | Médio - há possibilidade da API poder estar Offline.
3 - Poder adicionar os jogos nas listas do usuário | O usuário em questão poder adicionar os respectivos jogos desejados mas listas e bibliotecas que o stakeholder preferir. | Requisito Funcional | 1 - Criar lista                  2 - Consumo de API | Médio | Baixa | Médio
4 - Sistema de nota funcional | O usuário em questão poder “ratear” (dar uma nota) para seus jogos na sua biblioteca, de acordo com sua preferência e experiência durante a gameplay. | Requisito Funcional | 3 - Poder adicionar os jogos nas listas do usuário | Baixo | Baixa | Baixo
5 - Excluir lista | Possibilidade do usuário deletar alguma lista existente na coleção. | Requisito Funcional | 1 - Criar lista | Baixo | Média | Baixo
6 - Excluir jogos da lista | Possibilidade do usuário deletar algum jogo de uma lista existente. | Requisito Funcional | 1 - Criar lista           3 - Poder adicionar os jogos nas listas do usuário | Baixo | Alta | Baixo
7 - Editar jogos da lista | Possibilidade do usuário alterar notas e avaliações de um jogo presente na lista. | Requisito Funcional | 1 - Criar lista              3 - Poder adicionar os jogos nas listas do usuário                         4 - Sistema de nota funcional | Baixo | Média | Baixo
8 - Ordenar jogos da lista | Permitir que usuário ordene sua lista de acordo com os critérios de filtragem (Ex: filtrar por gênero, ano, etc). | Requisito Funcional | 1 - Criar lista                3 - Poder adicionar os jogos nas listas do usuário | Baixo | Baixa | Baixo
9 - Mover jogos de uma lista para outra | Deslocar um jogo presente em uma lista existente no sistema para outra, removendo da lista anterior e adicionando na atual. | Requisito Funcional | 1 - Criar lista                        3 - Poder adicionar os jogos nas listas do usuário | Baixo | Baixa | Baixo
10 - Integração com Câmera | Caso o usuário queira, ele pode adicionar uma foto diferente para o jogo escolhido. As vezes, a API pode não possuir fotos de todos os jogos. | Requisito não Funcional | Não há dependência | Baixo | Baixa | Baixo - lidar com políticas de Privacidade e Segurança que a Apple possui.
11 - Light / Dark Mode | O App possuirá tanto Light quanto Dark mode, e será escolhido de acordo com o usuário. | Requisito Funcional | Não há dependência | Baixo | Baixa | Baixo - aumento da complexidade da paleta de cores.
12 - Integração com Siri | Adicionar uma forma de interação com a Siri para saber o último jogo adicionado na lista, através de um comando de voz. | Requisito não Funcional | Não há dependência | Alto | Baixa | Alto - integração com Siri Kit é complexa.
13 - Banco de dados (oracle/MySQL) | Um banco de dados que poderemos buscar informações sobre certos jogos além de suas respectivas notas, dadas por usuários. | Requisito não Funcional | Não há dependência | Médio | Baixa | Médio
14 - Servidor | Um servidor Web para manter o App on-line e funcional podendo ser uma máquina virtual ou uma máquina local, num modelo servidor-cliente. | Requisito não Funcional | Há dependência com o item 13 (Banco de dados (oracle/MySQL) | Alto | Baixa | Médio
15-Contador de jogos/listas | Uma feature que permita o usuário ter um controle sobre o número de jogos e listas existentes em sua biblioteca, podendo assim o stakeholder ter uma noção maior de suas listas e jogos. | Requisito Funcional | Há dependência com os itens 8 e 9 (Ordenar jogos numa lista e Mover jogos de uma lista pra a outra) | Baixo | Média | Baixo


<!--EndFragment-->
</body>
</html>

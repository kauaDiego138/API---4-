# Equipe de API LOG_RAIL



# Índice
* [Objetivo do Projeto](#objetivo-do-projeto)
* [Equipe](#Equipe)
* [Backlog do produto](#Product-Backlog)
* [Competências desenvolvidas](#competências-desenvolvidas)
* [Registro das Sprints](#Registro-das-Sprints)


# Projeto (API) 
O projeto consiste no desenvolvimento de um dashboard para o controle, análise e acompanhamento dos estoques de materiais da CPTM. Ele serve para transformar dados operacionais em indicadores visuais e alertas em tempo real, auxiliando os gestores a identificar excessos ou faltas de peças de manutenção, otimizar o capital investido e garantir a disponibilidade de suprimentos para o sistema com mais eficiência.

# Equipe
|    Função     | Nome                                  |                                                                                                                                                      LinkedIn & GitHub                                                                                                                                                      |
| :-----------: | :------------------------------------ | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------: |
| Product Owner |   Edcarlos Silva Paes de Lima     |     [![Linkedin Badge](https://img.shields.io/badge/Linkedin-blue?style=flat-square&logo=Linkedin&logoColor=white)](https://www.linkedin.com/in/edcarlos-silva-18141334b?utm_source=share_via&utm_content=profile&utm_medium=member_android) [![GitHub Badge](https://img.shields.io/badge/GitHub-111217?style=flat-square&logo=github&logoColor=white)](https://github.com/Edcarloslimaa2)              |
| Scrum Master  | Iris vitória de Almeida Bento |      [![Linkedin Badge](https://img.shields.io/badge/Linkedin-blue?style=flat-square&logo=Linkedin&logoColor=white)](https://www.linkedin.com/in/irisbento/) [![GitHub Badge](https://img.shields.io/badge/GitHub-111217?style=flat-square&logo=github&logoColor=white)](https://github.com/irxsvxx)     |
| Team Member   | Samir Alves Fonseca           |         [![Linkedin Badge](https://img.shields.io/badge/Linkedin-blue?style=flat-square&logo=Linkedin&logoColor=white)](https://www.linkedin.com/in/samir-alves) [![GitHub Badge](https://img.shields.io/badge/GitHub-111217?style=flat-square&logo=github&logoColor=white)](https://github.com/Samir-A204)        |
|  Team Member  |  Daniele de Jesus Souza           |         [![Linkedin Badge](https://img.shields.io/badge/Linkedin-blue?style=flat-square&logo=Linkedin&logoColor=white)](https://www.linkedin.com/in/daniele-de-jesus-souza-35859a209?utm_source=share_via&utm_content=profile&utm_medium=member_android) [![GitHub Badge](https://img.shields.io/badge/GitHub-111217?style=flat-square&logo=github&logoColor=white)](https://github.com/)        |
|  Team Member  | Kauã Diego de Sousa Manoel             |   [![Linkedin Badge](https://img.shields.io/badge/Linkedin-blue?style=flat-square&logo=Linkedin&logoColor=white)](https://www.linkedin.com/in/kau%C3%A3-diego-manoel-b7069a34b/?lipi=urn%3Ali%3Apage%3Ap_mwlite_feed%3BdmQXx7aPTcON70PpImwDrA%3D%3D) [![GitHub Badge](https://img.shields.io/badge/GitHub-111217?style=flat-square&logo=github&logoColor=white)](https://github.com/kauaDiego138)   |    


# Objetivo do Projeto
Este projeto tem como objetivo principal transformar um grande volume de dados de estoque em informação gerencial e estratégica, desenvolvendo um painel interativo (dashboard em Power BI) que permita acompanhar detalhadamente e em tempo real a evolução física e financeira dos estoques da empresa cliente CPTM.


## Tecnologias Utilizadas

* Power BI
* Microsoft Excel
* Python (Colab)



# Product Backlog

| Rank | Prioridade | User Story                                                                                                                                              | Estimativa | Sprint |
|------|------------|---------------------------------------------------------------------------------------------------------------------------------------------------------|------------|--------|
| 1    | Alta       |    Como Analista de dados: Quero acessar a base de dados da CPTM e obter uma análise de todos os                                                 | 5          | 1      |
| 2    | Alta       |    Como Analista de dados: Quero visualizar os registros da CPTM tratados no Python/Google collab para enteder sua estrutura, identificando colunas, tipos de dados e possíveis inconsistências.                                                                 | 8          | 1      |
| 3    | Média       |  Como Analista de dados: Quero visualizar os registros da CPTM tratados no Python/Google collab para enteder sua estrutura, identificando colunas, tipos de dados e possíveis inconsistências.                                             | 5          | 1      |                                       
| 4 | média| Como Analista de dados: Quero visualizar os registros da CPTM tratados no Python/Google collab para enteder sua estrutura, identificando colunas, tipos de dados e possíveis inconsistências. | 2 | 1 | 
|   5| Baixa      |  Como Analista de dados: Quero visualizar os registros da CPTM tratados no Python/Google collab para enteder sua estrutura, identificando colunas, tipos de dados e possíveis inconsistências.    | 2          | 1     |
|  6 | Alta | Como analista de dados: gostaria de uma pagina onde consigo visualizar todas a questoes financeiras obtidas dos dados desde do consumo dos materias, álem de um gráfico de curva abc do impacto do custo ao longo do tempo| 6 | 2 |
| 7 | Alta | Como analista de dados: Gostaria de uma página onde consigo visualizar o controle operacional e os alertas dos materiais, incluindo filtros para maior precisão dos períodos e tipos de consumos, além de uma recomendações do que fazer com o material. | 6 | 2 |
| 8 | Baixa | Como desenvolvedor: tratarei como possíveis alterações no layout do power BI ajustes de acordo com o cliente | 5 | 2 | 
| 9 | Média| Como Analista de Dados, quero estruturar o Modelo Dimensional no Power BI, relacionando a Tabela Fato de Movimentações com as Dimensões de Materiais e Centros de Custo. | 6  | 2 |
| 10 | Média | Como Cientista de Dados, quero implementar no modelo as medidas DAX de Cobertura de Estoque (em dias), Giro Ponderado e Ponto de Pedido para cada material crítico. | 5 | 2 |
|11 | Alta | Como analista de dados: Quero visualizar uma página onde consigo filtrar a administração dos materiais, com dados referentes a estoque médio, consumo, valores dos estoques, giros deste estoque e seus respectivos valores específicos de cada material | 6 | 3| 
|11 | Alta | Como analista de dados: Quero visualizar uma página com dados gerais dos materiais de forma a qual tenha um panorama de como está o estoque atual de forma geral, além disso, quero poder ver o ranking de materias que mais tem no estoque e o nivel de rotatividade | 5 | 3 | 
| 12 | Alta| Como analista de dados: Quero poder visualizar todo o dashboard e suas telas com a modelagem finalizada | 5 | 3 | 
| 13 | Alta | Como Analista Logístico, quero visualizar o indicador de Lead Time de Atendimento (tempo entre a aprovação da requisição e a entrega física pelo almoxarifado Altino), utilizando a base de Movimentações de Materiais. | 6 | 3 |
| 13 | Alta | Como gestor do projeto: gostaria de ter acesso da documentação e manual do sistema dashboard para que consiga observar e entender como foi o processo de todo o desenvolvimento  | 4 | 3 |




  
# Registro das Sprints

| Sprint            | Previsão   | Status   | Histórico |
|-------------------|------------|----------|-----------|
| 01                | 02/10/2026 | finalizado  | [MVP](https://github.com/kauaDiego138/API---4-/tree/9af51fd00c9f4440e082c1b0b6b4f157484b9126/MVP%201%20/MVP%201%20)  |
| 02                | 31/10/2026| finalizado | [MVP](https://github.com/kauaDiego138/API---4-/blob/b03ed7710ea249edcd62054c4f13823fc52d339d/MVP%201%20/MVP%202%20readme.md)  |
| 03                |  27/11/2026| finalizado  | [MVP]((https://github.com/kauaDiego138/API---4-/blob/dae8d25e46e007b56877b4b691af5fef39d85662/MVP%201%20/MVP%203%20readme.md))  |
| Feira de Soluções | 03/12/2026 | finalizado  | |
(https://drive.google.com/drive/folders/1ugVC8S3mKEFs6yIGfkCUTzOdHv7i54dx)

[PBI]((https://drive.google.com/drive/folders/1ugVC8S3mKEFs6yIGfkCUTzOdHv7i54dx)))

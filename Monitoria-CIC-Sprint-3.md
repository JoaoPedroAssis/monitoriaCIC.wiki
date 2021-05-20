# Monitoria CIC - Sprint #3
Número sprint: 3 \
Data Início: 06 de maio de 2021 \
Data Finalização: 20 de maio de 2021

## Integrantes
- Bruna Azambuja - 18/0014153
- Gianlucas dos Santos - 18/0041991
- Ricardo Santos - 18/0027263
- João Pedro Assis - 17/0146367
- Matheus Augusto - 18/0024906

## Escopo Do Projeto
Do projeto, encontramos as seguintes issues durante a criação do formulário para inscrição na monitoria:

1. Como aluno, gostaria de adicionar meu IRA e Menção para melhor representar meu desempenho no curso
2. Como aluno, gostaria de anexar o Histórico do Curso para poder comprovar meu IRA e Menção obtidos

## Papéis
Para o projeto temos a seguinte equipe de produção
- Scrum Master: Ricardo Santos
- Product Owner: Gianlucas dos Santos,
- Dev Team: Bruna Azambuja, João Pedro Assis, Matheus Augusto

## Funcionalidades
As seguintes funcionalidades foram desenvolvidades pela equipe:
- [x] Migrações e instalação do Active Storage, modificações nos controllers - 3 pontos
  - Dupla: Bruna e Matheus Augusto
- [x] Modificações das views para os novos campos - 3 pontos
  - Dupla: Ricardo e João Pedro 

## Métricas
### Testes Rspec
- A execução dos testes do controller `spec/controllers/monitorias_controller.rb` com o rspec foram bem sucedidas ✅ 
- Coverage report feito pela gem `simple_cov` acusou 89.19% de cobertura do controller

### Testes Cucumber
Os testes do cucumber foram implementados de acordo com a documentação da ferramenta. Entretanto, o grupo notou que alguns dos testes já existentes falhavam e optou por não modificá-los.

### Rubycritic
O teste do método implementado pelo grupo gerou um ABC score de 7, portanto foi aceito segundo os parâmetros solicitados.

### Rdoc
Os trechos de código modificados pelo grupo não necessitavam de comentários, portanto a documentação gerada permanece inalterada. Os trechos modificados são tais que:

- `MonitoriasController::monitoria_params`
- `Monitoria` com `has_one_attached :historico_escolar`
- Arquivos de migrações
  
### Cycromatic
Nenhum método modificado gerou score acima de 10


## Política de Branching
Nesta sprint o grupo utilizou a branch `feature/improvement-form-monitoria` para desenvolvimento em pair programming. A equipe se organizou para realizar as migrações e modificações em banco de dados antes de mexer em códigos de controller e views

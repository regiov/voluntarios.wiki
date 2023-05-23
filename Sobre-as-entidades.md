## Histórico de cadastros

Quando o site foi originalmente criado no fim do século passado, parece que houve uma importação inicial de entidades a partir de alguma fonte. Ou seja, até hoje existem entidades no site que não pediram e nem nunca se cadastraram por si mesmas. Depois disso, durante muito tempo as entidades que desejavam se cadastrar no site preenchiam um formulário online cuja resposta era enviada por e-mail para posterior inserção manual dos dados no banco. No final de 2017 houve uma grande reformulação do site, e os cadastros de entidades foram suspensos até que esta funcionalidade fosse implementada em 10 de janeiro 2019. Com isso, o responsável por cadastrar a entidade passou a ter autonomia para alterar o cadastro a qualquer tempo. Antes disso qualquer alteração precisava ser solicitada via e-mail. Assim, do ponto de vista da maneira em que o cadastro de uma entidade foi realizado, temos as seguintes possibilidades:

1. Importação inicial via planilha (1998?)
2. Solicitação de cadastro via formulário (até o final de 2017)
3. Cadastro feito diretamente no site (a partir do início de 2019)

Tecnicamente, não há hoje como distinguir entre os casos (1) e (2). Em ambos, o campo "importado" é verdadeiro, pois o mesmo foi criado para distinguir entre cadastros novos feitos pelo site em contraposição aos cadastros vindos do sistema antigo. Ou seja, somente no caso (3) o campo "importado" é falso. Da mesma forma os campos "data_cadastro" e "ultima_atualizacao" só passaram a ser preenchidos no sistema atual. Todas as entidades vindas do sistema antigo possuem "data_cadastro" com valor nulo.

## Atualização e gerenciamento de cadastros

Somente a partir do início de 2019 os usuários responsáveis pelo cadastro de entidades (caso 3) ficavam "vinculados" a ela no banco de dados e assim passaram a ter a possibilidade de atualizar seus dados ao longo do tempo. Para as entidades antigas (casos 1 e 2) foi criado um mecanismo automático permitindo a qualquer usuário vincular-se a ela - desde que tenha acesso à caixa postal do e-mail da entidade. Tivemos vários casos em que isso foi feito, ou seja, algumas entidades "órfãs" passaram a ter uma pessoa responsável. Tecnicamente, para saber se uma entidade possui ou não alguém responsável, basta inspecionar a tabela "VinculoEntidade", que é quem relaciona usuários a entidades.
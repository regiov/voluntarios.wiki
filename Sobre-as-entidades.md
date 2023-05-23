## Histórico de cadastros

Quando o site foi originalmente criado no fim do século passado, parece que houve uma importação inicial de entidades a partir de alguma fonte. Ou seja, até hoje existem entidades no site que não pediram e nem nunca se cadastraram por si mesmas. Depois disso, durante muito tempo o cadastro de entidades era feito manualmente via inserção no banco a partir de um formulário que era preenchido no site por alguém ligado à entidade e cuja resposta era enviada por e-mail para a administração do site. Somente a partir de 2018, com a reformulação do site, abriu-se a possibilidade das entidades se cadastrarem diretamente através do próprio site, passando em seguida por um processo de aprovação do cadastro. Somente neste último caso o responsável pelo cadastro passou a ter autonomia para alterar o cadastro da entidade a qualquer tempo. Antes disso qualquer alteração precisava ser solicitada via e-mail. Assim, do ponto de vista da maneira em que o cadastro de uma entidade foi realizado, temos as seguintes possibilidades:

1. Importação inicial via planilha
2. Solicitação de cadastro via formulário
3. Cadastro feito diretamente no site

Tecnicamente, não há hoje como distinguir entre os casos (1) e (2). Em ambos o campo "importado" é verdadeiro. Somente no caso (3) o campo "importado" é falso.

## Atualização e gerenciamento de cadastros

Quando a nova versão do site foi lançada em 2018, os usuários responsáveis pelo cadastro de entidades (caso 3) ficavam "vinculados" a ela no banco de dados e assim passaram a ter a possibilidade de atualizar seus dados ao longo do tempo. Para as entidades antigas (casos 1 e 2) foi criado um mecanismo automático permitindo a qualquer usuário vincular-se a ela - desde que tenha acesso à caixa postal do e-mail da entidade. Tivemos vários casos em que isso foi feito, ou seja, algumas entidades "órfãs" passaram a ter uma pessoa responsável. Tecnicamente, para saber se uma entidade possui ou não alguém responsável, basta inspecionar a tabela "VinculoEntidade".
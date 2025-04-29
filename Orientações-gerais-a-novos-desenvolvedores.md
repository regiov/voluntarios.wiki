## Contexto e premissas

O site voluntarios.com.br foi criado sem pretensão de ter seu código reutilizado e adaptado por outros sites, ou mesmo de ter réplicas instaladas em outros contextos (ex: em outras regiões ou países). Isso até pode acontecer no futuro, mas a realidade hoje é a de ter um único site rodando aqui no Brasil, mantido por um único grupo de pessoas, com cobertura nacional. O foco do site é estimular o trabalho voluntário em entidades beneficentes que atuam no Brasil.

Espera-se portanto que os desenvolvedores voluntários que queiram ajudar sejam majoritariamente brasileiros, não necessariamente fluentes na língua inglesa, e muitas vezes com pouca ou nenhuma experiência profissional.

Até maio de 2022 apenas um desenvolvedor havia escrito todo o código do site. A partir daí vários outros desenvolvedores já contribuíram com código.

## Como contribuir com código

* Faça um fork do projeto no github, que vai funcionar como uma cópia sua do projeto para trabalhar livremente.
* Caso ainda não tenha baixado o código do projeto, faça um clone do projeto principal e adicione seu fork a ele.
* Crie um branch especificamente voltado para as alterações que pretende fazer e torne ele ativo no seu código local.
* Faça as alterações desejadas, teste, documente e salve no branch remoto do seu fork (commit + push).
* Crie um "pull request" a partir do seu branch para que ele seja avaliado e posteriormente incorporado ao projeto principal.
* Ao iniciar novos ciclos de desenvolvimento, retorne ao branch principal, incorpore eventuais alterações que outros desenvolvedores tenham feito, crie um novo branch para as novas alterações e repita a última sequência de procedimentos acima.

### O que fazer

Consulte a lista de pendências ([issues](https://github.com/regiov/voluntarios/issues)) em aberto. Várias delas estão classificadas quanto ao nível de dificuldade. Se tiver pouca experiência, escolha alguma de nível fácil. Se tiver dúvidas para escolher, peça uma sugestão aos outros desenvolvedores. Quando fizer a escolha, <ins>adicione um comentário na issue em que escolheu trabalhar</ins> (pode ser simplesmente "vou fazer essa em tempo recorde!"), pois ao comentar podemos atribuir a issue a você. Observe que se você optar por trabalhar em alguma issue secretamente para não se comprometer, caso mais alguém decida fazer a mesma coisa, teremos algum grau de sobreposição de trabalho, desperdiçando tempo e energia valiosos com tanta coisa a ser feita.

## Padronização do código

Até o momento não foi seguida nenhuma padronização para código em Python, o que não impede de adotarmos uma quando acharmos necessário, como a [PEP8](https://peps.python.org/pep-0008/). O estilo usado até aqui foi de indentar sempre com 4 espaços (sem TAB) e de priorizar o português em nomes de variáveis, funções, classes e atributos, visando facilitar a compreensão por colaboradores que não sejam fluentes na língua inglesa.

Um ponto muito importante que está inclusive no DNA da linguagem Python é sempre se preocupar em escrever código que seja facilmente compreendido por futuros programadores. Não economizar nos comentários e não remover comentários considerados "óbvios", pois o que é óbvio pra uma pessoa pode não ser para outra. Guido van Rossum, o criador da linguagem Python, dizia lá nos primórdios que "código é mais lido do que escrito", daí a importância em se preocupar com legibilidade. Um bom programador não é aquele que escreve códigos "espertos" 100% focados em eficiência, e que na maioria das vezes acabam sendo difíceis de entender (até mesmo pelo próprio programador quando precisa ler novamente seu código!). Ao programar, pense em quem vai dar manutenção no futuro.

## Idiomas

Como até o momento o site é voltado apenas para usuários de língua portuguesa, não houve internacionalização do código. Ao usar novos módulos de terceiros, deve-se ter a preocupação de garantir que todo conteúdo novo (mensagens, templates) tenham tradução para o português.

## Migrações do Django

Como não há mais de uma instância em produção do site, nunca houve a preocupação de incluir migrações dos modelos no github. Ou seja, quando um colaborador atualizar sua cópia local do código, se houver alterações em modelos será preciso gerar e migrar o esquema de dados localmente. Caso haja alguma instrução muito específica relacionada a migrações, espera-se que o grupo ativo de desenvolvedores seja avisado sobre isso por quem fez a alteração. Se for necessário digitar valores default ao gerar migrações sem que haja nenhuma instrução prévia, pode-se usar simplesmente '', None ou qualquer outro valor.

## Estilos (CSS)

Todos os arquivos de estilos usados no site possuem uma versão como parte do nome. Sempre que for necessário alterar qualquer coisa em algum desses arquivos, faça uma cópia dele, altere o que for necessário, e mude o nome para uma nova versão. Essa estratégia visa forçar os navegadores a sempre usar a versão mais atual de estilos, evitando que os navegadores continuem usando alguma versão armazenada em cache. Ao criar um novo arquivo, lembre de alterar o respectivo link no template base.

## Testes automatizados

Recentemente foram criados alguns testes unitários, mas sua cobertura ainda é bastante limitada. Essa é uma tarefa em que precisamos de bastante ajuda, e é uma boa oportunidade de se familiarizar com todo o código e funcionalidade do site.

## Preparando o ambiente de desenvolvimento

Para ter acesso a todas as funcionalidades do site em ambiente de desenvolvimento, você irá precisar:

* Cadastrar um usuário, atribuindo a ele as propriedades is_superuser e is_staff, para poder ter acesso à interface administrativa e ao painel de controle, respectivamente.
* Atribuir a permissão de "revisor de entidades" ao usuário, para que ele consiga aprovar cadastro de entidades.
* Cadastrar um perfil de voluntário, para ter acesso às funcionalidades exclusivas de voluntários.
* Cadastrar uma entidade, para poder ter acesso às funcionalidades exclusivas das entidades.

### Como cadastrar um superusuário da equipe do Voluntários

1. Coloque o site pra rodar em ambiente de teste:
```
    python3 manage.py runserver
```
2. Cadastre-se como usuário pela interface do site (http://127.0.0.1:8000/), certificando-se do sistema ter enviado para o email que você usou no cadastro a mensagem de confirmação de email. Faça a confirmação.

3. Em seguida torne-se superusuário para poder acessar a interface administrativa e membro da equipe do site para poder acessar o painel de controle:
```
    python3 manage.py shell
```
```python
    from vol.models import Usuario
    u = Usuario.objects.get(email='SEU@EMAIL')
    u.is_staff = True
    u.is_superuser = True
    u.save()
```
### Como atribuir permissões adicionais a um usuário via interface administrativa

1. Certifique-se de conseguir acessar a interface administrativa. Caso tenha configurado MY_ADMIN_PREFIX em local_settings.py, utilize essa configuração para compor o link da interface administrativa. Ex: http://127.0.0.1:8000/adm

2. Ao entrar na interface administrativa, clique em usuários, localize seu usuário e atribua a ele permissão de "revisor de entidades" e outras, se necessário.

### Como cadastrar um perfil de voluntário

Qualquer usuário cadastrado no site pode tanto ter um perfil de voluntário quanto gerenciar entidades. Faça as duas coisas com o seu usuário para ter acesso a tudo.

1. Utilize o menu "Voluntários" / "Cadastre-se como voluntário", ou clique no seu nome no canto superior direito e depois em "Perfil de voluntário". Preencha os dados e submeta. Seu perfil precisará ser aprovado na próxima etapa.

2. Aprove-se como voluntário: quando o usuário é parte da equipe do site (is_staff) aparece um menu "Adm" com a opção "Painel de controle". Clique nessa opção e em seguida clique na quantidade de voluntários aguardando revisão. Aprove seu novo perfil.

### Como cadastrar uma entidade

1. Utilize o menu "Entidades" / "Cadastre sua entidade". Use como email da entidade um email que você tenha acesso - pode ser o mesmo email do seu usuário. Após cadastrar, acesse sua caixa postal e confirme o email da entidade.

2. Em seguida aprove essa entidade no menu "Adm" / "Painel de controle" clicando na quantidade de entidades aguardando revisão.

Pronto. Com essas etapas você terá acesso a todas as funcionalidades do site através de um único usuário. Além disso, é recomendável gerar alguns voluntários e entidades de teste para não ter que ficar criando tudo manualmente:

```
    python3 manage.py gerar_registros --num-voluntarios X --num-entidades Y
```
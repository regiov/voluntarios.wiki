Em várias situações no site podemos querer exibir para todos os usuários - inclusive usuários não logados ou não cadastrados - links ou botões cuja ação depende de uma ou mais condições para ser realizada. Por exemplo, o link "cadastre-se como voluntário" deve ser exibido para todo mundo, porém requer cadastro prévio de usuário. Outro exemplo mais complexo é o botão "quero me inscrever" para uma determinada vaga. Neste caso, para levar a cabo a inscrição é preciso: cadastrar-se como usuário, cadastrar um perfil de voluntário, aguardar a aprovação do cadastro, para só depois conseguir se inscrever.

Em todos esses casos temos utilizado a seguinte abordagem, uma vez que apenas o __@login_required__ numa "__view__" com redirecionamento automático via parâmetro "__next__" não é suficiente para conduzir o usuário adequadamente por toda sequência de procedimentos em cada caso assim. Este tem sido o procedimento:

1) Define-se a URL correspondente em urls.py. Ex: uma URL chamada '__link_voluntario_novo__'.
2) Os botões ou links desejados devem apontar para a URL em questão.
3) Implementa-se uma "__view__" própria para o link utilizando o mesmo nome da URL. Na "__view__" deve ficar toda a lógica de redirecionamentos necessários. Se o usuário não estiver logado, deve-se armazenar uma instrução na sessão do usuário com a chave 'link'. Ex: __request.session['link'] = 'voluntario_novo'__. A ideia aqui é indicar qual é a ação desejada pelo usuário (cadastrar-se como voluntário).
4) Essa instrução será automaticamente armazenada em banco assim que o usuário se cadastrar no site (lógica implementada em __signals.py__ na função '__my_user_signed_up__'.
5) Quando o usuário faz o login, o site foi configurado para executar a view '__redirect_login__' através da configuração LOGIN_REDIRECT_URL do Django-allauth. Nesta view pode-se acessar a instrução armazenada no cadastro de usuário, podendo ali incluir mais lógicas de redirecionamento em função do ponto em que o usuário estiver na sequência de procedimentos necessários.  

Exemplo em pseudo código da lógica de cadastro de voluntário:

```
View link_voluntario_novo:
    Se usuário está autenticado:
        Redireciona para página de cadastro de perfil voluntário, que irá exibir o formulário preenchido ou não
    Caso contrário:
        Armazena na sessão o conteúdo 'voluntario_novo' na chave 'link'
        Redireciona para a página de cadastro de usuário com mensagem dizendo que 
        antes de fazer o cadastro de voluntário é preciso se cadastrar como usuário 
        (obs: a página de cadastro também possui um link para login, caso o usuário 
        já possua cadastro no site)
```

```
View redirect_login:
    Se o conteúdo do campo link for 'voluntario_novo':
        Se o usuário já possui cadastro de voluntário, redireciona para 
        uma ação típica de voluntário (ex: busca de entidades)
        Caso contrário:
            Exibe a página de cadastro de voluntário
```
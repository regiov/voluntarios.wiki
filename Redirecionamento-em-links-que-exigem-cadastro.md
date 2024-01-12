Para embutir maior inteligência por trás de certas ações no site cuja porta de acesso (botão ou link) desejamos exibir a todos os usuários, mas que para serem levadas a cabo exigem cadastro prévio, cada porta de acesso é encapsulada por uma view própria. Por exemplo, queremos exibir links do tipo "cadastre-se como voluntário" para todo mundo - inclusive usuários não logados, porém o cadastro de voluntário só pode ser feito quando já se possui um cadastro de usuário. O procedimento utilizado nesses casos é o seguinte:

1) Define-se a URL correspondente em urls.py. Ex: uma URL chamada '__link_voluntario_novo__'.
2) Os botões botões ou links desejados devem apontar para a URL em questão.
3) Implementa-se uma view própria para o link utilizando o mesmo nome da URL. Na view deve ficar toda a lógica de redirecionamentos necessários. Caso o usuário não esteja logado, deve-se armazenar uma instrução na sessão do usuário com a chave 'link'. Ex: __request.session['link'] = 'voluntario_novo'__. A ideia aqui é indicar qual é a ação desejada pelo usuário (cadastrar-se como voluntário).
4) Essa instrução será automaticamente armazenada em banco assim que o usuário se cadastrar no site (lógica implementada em __signals.py__ na função '__my_user_signed_up__'.
5) Quando o usuário faz o login, o site foi configurado para executar a view '__redirect_login__' através da configuração LOGIN_REDIRECT_URL do Django-allauth. Nesta view pode-se acessar a instrução armazenada no cadastro de usuário, podendo ali incluir mais lógicas de redirecionamento.  

Exemplo em pseudo código da lógica de cadastro de voluntário:

```
View link_voluntario_novo:
    Se usuário está autenticado:
        Redireciona para página de cadastro de voluntário que irá exibir o formulário, preenchido ou não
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
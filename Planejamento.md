Espaço reservado para planejar e discutir novos desenvolvimentos.

## Vagas

### Considerações

Toda vaga busca uma ou mais pessoas para desempenhar uma ou mais atividades dentro da entidade. Cada atividade tem um propósito dentro de um contexto maior, seja ele um projeto, uma iniciativa, uma solução (que nome genérico poderíamos dar a isso??), algo que vai de alguma forma contribuir direta ou indiretamente para que a entidade cumpra sua missão, entregando algum produto, serviço, benefício ou valor à sociedade. E cada projeto ou iniciativa pode ter caráter pontual ou contínuo.

### Exemplo

Um dos serviços oferecidos pelo Voluntários é o "Clipping de notícias". Ou seja, quem se interessa por voluntariado pode nos acompanhar pelas redes sociais e ter acesso a notícias sobre voluntariado. Essa iniciativa envolve hoje as seguintes atividades:

```mermaid
  flowchart TD;
    prospeccao("Prospecção de notícias");
    triagem("Triagem");
    resumo("Elaboração de resumo");
    arte("Trabalho de arte/design");
    revisao("Revisão final");
    postagem("Agendamento & postagem");
    prospeccao ----> triagem;
    triagem ----> resumo;
    resumo ----> arte;
    resumo ----> revisao;
    arte ----> revisao;
    revisao ----> postagem
```
Para cada atividade podemos pensar nos seguintes atributos:

* Nome
* Descrição (o que deve ser feito)
* Instruções/Orientações
* Quantidade de pessoas necessárias
* Requisitos (habilidades?) necessários para desempenhar a atividade
* Outras características desejáveis para desempenhar a atividade
* Áreas de trabalho normalmente relacionadas ao desempenho deste tipo de atividade


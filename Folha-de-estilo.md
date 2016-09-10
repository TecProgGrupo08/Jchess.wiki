# Folha de estilo

1. Abrir chave na mesma linha da assinatura da função.

1. Na primeira linha das funções já deve haver código.  

 **Exemplo (1 e 2):**

  ![](http://i.imgur.com/8nnVaN6.png)


1. Comentários simples(de apenas uma linha), começa com letra maiúscula e finalizar com ponto final.  

  Exemplo: 

  ![](http://i.imgur.com/rOw2tIk.png)

1. Comentários de múltiplas linhas, começam com /*, nas linhas abaixo os comentários terminando com ponto final e na última linha termina apenas com */. 

  Exemplo:

  ![](http://i.imgur.com/IaqT3FV.png)

1. Todos as variáveis do mesmo tipo devem estar juntas.

1. Inicializar e atribuir valor para todas as variáveis.

  Exemplo itens (5 e 6):

  ![](http://i.imgur.com/YY0RT88.png)
	
1. Utilizar o import apenas de funções especificas e não de toda a biblioteca. 

   Exemplo:

   ![](http://i.imgur.com/ElikwgZ.png)

1. Ter chaves em case de switch!

1. Códigos que se assemelham devem ficar juntos. 

    Exemplo:

    ![](http://i.imgur.com/mz8IZWP.png)

1. Todo inicio de função utilizar os comentários de múltiplas linhas com /** 	para comentar o objetivo da função e caso ela retorne, dizer o que ela deve retornar, com excessao da main. Além disso, caso ela receba parâmetros, especificá-los.  

       Exemplo 1:

       ![](http://i.imgur.com/Sx0obnB.png)

   Exemplo 2:

       ![](http://i.imgur.com/Y2dnPEk.png)

1. Operadores matemáticos devem sempre esta separados por espaços antes e depois.

1. Identação deve ser feita com 1 tabulação (4 espaços) e as chaves do inicio das funções ou classes com 1 espaço apenas.  

1. Após os import ou na primeira linha caso não haja imports. No início das classes deve haver um cometário geral simples caso seja uma classe simples, ou um de múltiplas linhas caso a classe seja bem complexa.

1. As excessões em caso de sistemas apenas na console, deve aparecer uma mensagem de erro no console e pedir para informar o dado novamente, em caso de sistema com janelas, deve-se aparecer uma janela de erro e após ela a janela antiga para preencher os dados novamente.

1. Para debug**(Criar logs)**, fazer mensagens mais elegantes, para não precisar retirar depois.

1. Funções devem ser verbos do que ela faz.

1. Todo if ter else, switch ter default, e neles mesmo que não utilizados, colocar um comentário. 
   Exemplo: //do nothing

1. Todos primeiros fluxos do if, colocar o fluxo certo da aplicação e no else o fluxo alternativo.

1. Mesmo que o código tenha apenas 1 linha dentro de um if, for, while, etc. Colocar chaves(identar).

1. Seguir o idioma da linguagem. 

Exemplo: 
    Java – tudo em inglês(Váriavel, cometário, etc)).

1. Utilizar constantes para números significativos no código.
Exemplo: 
  ID_ADMIN = 7 

  if(usuario = ID_ADMIN)…

1. Códigos ruins que precisam ser melhorados devem seguir um padrão de comentário. 

Exemplo: //CODIGO RUIM
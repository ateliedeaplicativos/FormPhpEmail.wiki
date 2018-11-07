Bom, primeiro ponto: o id é utilizado para identificar cada elemento em uma página. É por meio dele que normalmente conseguimos aplicar a interação com JavaScript sem que todos os elementos sejam afetados, pois ele é único, e com isso o JS não irá se "confundir" em relação a qual elemento ele deve atuar. Se dois ou mais elementos tivessem um mesmo **id**, como ele saberia se é o elemento X ou o Y?

Já o **name** é utilizado nos campos de um formulário e ele é responsável justamente para enviar os dados informados para uma outra página, seja ela PHP, ou ASP, .Net, JSP, ColdFusion, etc. E diferentemente do que você disse, ele não é usado somente em casos em que vários **inputs** possuam o mesmo **name**. Cada **input** em um formulário pode ter um **name** específico, e isso inclusive é a situação mais comum. 

Agora, quando vários elementos possuem um mesmo **name**? Imagine um cadastro para receber newsletters em um site de notícias, e nesse cadastro você deve indicar suas áreas de interesse. Observe que normalmente nesse tipo de recurso utiliza-se **inputs** do tipo checkbox, pois você pode marcar mais do que um. Nesse caso, ao submeter o formulário você enviará um **array**, concorda? Pois são valores diferentes para um mesmo **name**. O que mudará em cada checkbox será o **id** (se ele tiver um, pois **id** não é obrigatório) e o valor definido no **value** (esse sim é obrigatório no caso do checkbox). Sendo assim, você deverá tratar na sua página que irá receber os dados informados nesse formulário essa informação como um **array**, e para isso cada linguagem possui as funções adequadas.

Outra coisa, ainda com o exemplo dos checkboxes de área de interesse, imagine que se você quisesse aplicar algum recurso via JavaScript em cada checkbox ao ser clicado: se cada um deles não tiver um **id**, como o JavaScript saberá qual é o checkbox que foi clicado se ele se basear pelo **name**? Imagem Postada Nessa situação então, aí sim é necessário que cada um tenha um **id** próprio e todos eles tenham o mesmo **name**...

Percebe a diferença entre um e outro? Se você não definir um **name** para seus campos, o browser não tem como "empacotar" os dados informados e enviá-los para uma outra página, não importando o método de envio (**GET** ou **POST**), e ele utiliza justamente o **name** dos campos para isso, e não o **id**...

Ah! Outra coisa, isso explica o motivo de o atributo **name** não poder ser mais aplicado às tags **<form>**, como antigamente, pois o que você envia não é o formulário, mas sim os dados que foram informados nos campos que estão dentro dele...


_Explicação original:https://forum.imasters.com.br/topic/402155-resolvido-diferen%C3%A7a-entre-id-e-name/_
_Postado por: Paulo de Tarso F. M._
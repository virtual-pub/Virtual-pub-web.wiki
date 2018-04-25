![Logo Fecomercio SENAC](http://www.senacrs.com.br/imagens/logo_fecomercio_senac.png)
***
# Virtual Pub
## _Rede Social de Cervejas Artesanais_
***
 **Curso:** Superior de Tecnologia em Análise e Desenvolvimento de Sistemas

 **Discente:** Vinicius Ugoski Bacchieri

 **Orientador:** Prof. Esp. Carlos Vinícius Rasch Alves

 **Email:** vbacch@gmail.com
***
## Resumo
_Virtual pub_ é uma rede social que **ajuda consumidores** de cervejas artesanais a descobrirem novos **tipos e marcas**, para fins de **conhecimento e consumo**, além de auxiliar os produtores no sentido de **divulgar seu produto**.

## Introdução
### Redes Sociais
Redes sociais "virtuais" são websites que permitem compartilhar dados e informações.

As redes sociais podem contribuir para a mobilização dos saberes,
o reconhecimento das diferentes identidades e a articulação dos pensamentos que
compõem a coletividade. [[Machade e Tijiboy](http://www.anpad.org.br/admin/pdf/2013_EnANPAD_EOR200.pdf) 2005]

### Cervejas Artesanais
Cervejas artesanais são aquelas não industrializadas, produzidas em baixa escala, utilizando-se de matéria-prima natural. 

Várias micro-cervejarias, mesmo utilizando equipamentos modernos e engarrafando suas produções, ainda assim são consideradas como cervejarias artesanais pelo cuidado que têm com sua produção, indo desde os ingredientes básicos da cerveja, passando pela receita de preparo e chegando até aos conservantes finais, que devem ser naturais e não químicos. [[Brejas](http://www.brejas.com.br/cervejas-artesanais.shtml) 2015]

### Realidade Aumentada
Realidade Aumentada é a integração de informações virtuais a visualizações do mundo real.
***

## Motivação
Com o aumento de produção e consumo de cervejas artesanais bem como a sua **procura**, prover uma ferramenta que possa auxiliar tanto os consumidores quanto os produtores, no
sentido de sua **divulgação**, **avaliação** e **consumo**, bem como promover uma integração social entre seus
usuários afim de conhecer novas marcas e expressar suas impressões é de extremo favorecimento para o mercado.
<br>
Por isso, a ideia de desenvolver uma rede social para que usuários e produtores tenham **melhor comunicação**, e ainda **prover um aplicativo** com reconhecimento de rotulo, para ajudar os usuários de forma rápida e eficaz a conhecer o produto se faz valida e útil nos dias atuais.


## Objetivo(s)
### Geral
Criar uma Rede Social de **compartilhamento** de cervejas artesanais, utilizando **ferramenta** de reconhecimento de rotulo (em dispositivos moveis) para fins de uma **busca mais dinâmica**, além de utilizar a **comunicação por API** (Interface de Programação de Aplicativos) com o objetivo de utilizar o sistema em **plataformas diversas**.

### Específicos
* Desenvolver Diagrama ER
* Desenvolver Diagrama de Caso de Uso
* Analisar as necessidades do usuário;
* Entender o funcionamento de Redes Sociais;
* Estudar autenticação com provedores _OAuth_ usando o _Laravel Socialite_;
* Desenvolver _CRUD_ do Sistema;
* Desenvolver interface do usuário;
* Desenvolver IA para cervejas favoritas;
* Estudar a linguagem de programação _C#_;
* Explorar a ferramenta _Unity_;
* Estudar _API_ de Realidade Aumentada _Vulforia_ (Reconhecimento de Rotulo);
* Desenvolver _API_ Web Service;
* Desenvolver _App_ com função de reconhecimento de rotulo;
* Hospedar sistema na web.
***
## Tecnologias utilizadas
* [MySQL](https://dev.mysql.com/doc/)
* [Laravel 5.6]
* [Unity 2017](https://unity3d.com/pt/learn)
* [Vuforia](https://www.vuforia.com/tools-and-resources.html)
***
## Levantamento de Requisitos

### Requisitos Funcionais
* [RF 001] O usuário poderá fazer publicações em seu perfil
* [RF 002] O usuário poderá visualizar publicações de amigos
* [RF 003] O usuário poderá avaliar e favoritar cervejas
* [RF 004] O usuário poderá curtir, compartilhar e comentar publicações
* [RF 005] O usuário poderá fazer requisição de cerveja, caso ela não esteja no sistema
* [RF 006] O usuário poderá escanear o rotulo da cerveja para visualizar as informações da mesma
* [RF 007] O usuário poderá visualizar cervejas favoritas
* [RF 008] O administrador deverá cadastrar cervejas no sistema
* [RF 009] O administrador terá controle sobre a conta do usuário caso uso improprio do sistema
* [RF 010] O administrador deverá cadastrar a imagem do rotulo da cerveja na API Vulforia
* [RF 011] O administrador deverá validar a requisição do usuário
* [RF 012] O sistema deverá mostrar ao usuário cervejas que de acordo com sua lista de favoritos
* [RF 013] O aplicativo deverá mostrar informações da cerveja através do reconhecimento de rotulo

### Requisitos Não Funcionais
* [RNF 001] Para desenvolvimento WEB o projeto utilizará a linguagem de programação PHP
* [RNF 002] O sistema será desenvolvido com o Framework Laravel Para utilização de padrão MVC (model, view, controller)
* [RNF 003] Será utilizado framework Bootstrap para desenvolvimento da interface
* [RNF 004] O aplicativo será desenvolvido na linguagem C# utilizando a game engine Unity
* [RNF 005] O aplicativo utilizará a API Vulforia para reconhecimento de rotulo
* [RNF 006] O sistema necessitará de internet para comunicação com banco de dados
* [RNF 006] O banco de dados será desenvolvido em MYSQL
* [RNF 007] O sistema utilizará uma API para comunicação entre plataformas
***

## Cronograma
<table>
<tr>
<td>:heavy_check_mark:</td>
<td> </td>
<td> MAR </td>
<td> ABR </td>
<td> MAI </td>
<td> JUN </td>
<td> JUL </td>
<td> AGO </td>
<td> SET </td>
<td> OUT </td>
<td> NOV </td>
<td> DEZ </td>
</tr>
<tr>
<td>:heavy_check_mark:</td>
<td>Desenvolver Diagrama ER </td>
<td>:heavy_multiplication_x:</td>
<td></td>
<td></td>
<td></td>
<td> </td>
<td> </td>
<td> </td>
<td> </td>
<td> </td>
<td> </td>
</tr>
<tr>
<tr>
<td>:heavy_check_mark:</td>
<td>Desenvolver Diagrama de Caso de Uso </td>
<td>:heavy_multiplication_x:</td>
<td></td>
<td></td>
<td></td>
<td> </td>
<td> </td>
<td> </td>
<td> </td>
<td> </td>
<td> </td>
</tr>
<td> </td>
<td>Analisar as necessidades do usuário </td>
<td>:heavy_multiplication_x:</td>
<td>:heavy_multiplication_x:</td>
<td>:heavy_multiplication_x:</td>
<td>:heavy_multiplication_x:</td>
<td> </td>
<td> </td>
<td> </td>
<td> </td>
<td> </td>
<td> </td>
</tr>
<tr>
<td> </td>
<td>Entender o funcionamento de Redes Sociais </td>
<td>:heavy_multiplication_x:</td>
<td>:heavy_multiplication_x:</td>
<td> </td>
<td> </td>
<td> </td>
<td> </td>
<td> </td>
<td> </td>
<td> </td>
<td> </td>
</tr> 
<tr>
<td> </td>
<td>Estudar autenticação com provedores OAuth usando o Laravel Socialite </td>
<td>:heavy_multiplication_x:</td>
<td>:heavy_multiplication_x:</td>
<td>:heavy_multiplication_x:</td>
<td> </td>
<td> </td>
<td> </td>
<td> </td>
<td> </td>
<td> </td>
<td> </td>
</tr> 
<tr>
<td> </td>
<td>Desenvolver CRUD do Sistema </td>
<td></td>
<td>:heavy_multiplication_x:</td>
<td>:heavy_multiplication_x:</td>
<td> </td>
<td> </td>
<td> </td>
<td> </td>
<td> </td>
<td> </td>
<td> </td>
</tr>
<tr>
<td> </td>
<td>Desenvolver interface do usuário</td>
<td> </td>
<td>:heavy_multiplication_x:</td>
<td>:heavy_multiplication_x:</td>
<td>:heavy_multiplication_x:</td>
<td>:heavy_multiplication_x:</td>
<td>:heavy_multiplication_x:</td>
<td> </td>
<td> </td>
<td> </td>
<td> </td>
</tr>
<tr>
<td> </td>
<td>Desenvolver IA para cervejas favoritas</td>
<td> </td>
<td> </td>
<td> </td>
<td>:heavy_multiplication_x:</td>
<td>:heavy_multiplication_x:</td>
<td>:heavy_multiplication_x:</td>
<td>:heavy_multiplication_x:</td>
<td>:heavy_multiplication_x:</td>
<td>:heavy_multiplication_x:</td>
<td> </td>
</tr>
<tr>
<td> </td>
<td>estudar sobre Inteligência Artificial</td>
<td> </td>
<td> </td>
<td>:heavy_multiplication_x:</td>
<td>:heavy_multiplication_x:</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td> </td>
</tr>
<tr>
<td> </td>
<td>Estudar a linguagem de programação C# </td>
<td>:heavy_multiplication_x:</td>
<td>:heavy_multiplication_x:</td>
<td>:heavy_multiplication_x:</td>
<td>:heavy_multiplication_x:</td>
<td> </td>
<td> </td>
<td> </td>
<td> </td>
<td> </td>
<td> </td>
</tr> 
<tr>
<td> </td>
<td>Explorar a ferramenta Unity</td>
<td>:heavy_multiplication_x:</td>
<td>:heavy_multiplication_x:</td>
<td>:heavy_multiplication_x:</td>
<td> </td>
<td> </td>
<td> </td>
<td> </td>
<td> </td>
<td> </td>
<td> </td>
</tr> 
<tr>
<td> </td>
<td>Estudar API de Realidade Aumentada Vulforia </td>
<td>:heavy_multiplication_x:</td>
<td>:heavy_multiplication_x:</td>
<td>:heavy_multiplication_x:</td>
<td>:heavy_multiplication_x:</td>
<td>:heavy_multiplication_x:</td>
<td> </td>
<td> </td>
<td> </td>
<td> </td>
<td> </td>
</tr>
<tr>
<td> </td>
<td>Desenvolver API Web Service</td>
<td> </td>
<td> </td>
<td> </td>
<td>:heavy_multiplication_x:</td>
<td>:heavy_multiplication_x:</td>
<td>:heavy_multiplication_x:</td>
<td>:heavy_multiplication_x:</td>
<td> </td>
<td> </td>
<td> </td>
</tr> 
<tr>
<td> </td>
<td> Desenvolver App com função de reconhecimento de rotulo</td>
<td> </td>
<td> </td>
<td> </td>
<td>:heavy_multiplication_x:</td>
<td>:heavy_multiplication_x:</td>
<td>:heavy_multiplication_x:</td>
<td>:heavy_multiplication_x:</td>
<td>:heavy_multiplication_x:</td>
<td> </td>
<td> </td>
</tr>
<tr>
<td> </td>
<td> Hospedagem no sistema na Web</td>
<td> </td>
<td> </td>
<td> </td>
<td> </td>
<td> </td>
<td>:heavy_multiplication_x:</td>
<td>:heavy_multiplication_x:</td>
<td>:heavy_multiplication_x:</td>
<td>:heavy_multiplication_x:</td>
<td> </td>
</tr>
<tr>
<td> </td>
<td> Escrever Relatorio</td>
<td>:heavy_multiplication_x:</td>
<td>:heavy_multiplication_x:</td>
<td>:heavy_multiplication_x:</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td> </td>
</tr>
<tr>
<td> </td>
<td> Escrever Artigo</td>
<td> </td>
<td> </td>
<td> </td>
<td>:heavy_multiplication_x:</td>
<td>:heavy_multiplication_x:</td>
<td>:heavy_multiplication_x:</td>
<td>:heavy_multiplication_x:</td>
<td>:heavy_multiplication_x:</td>
<td>:heavy_multiplication_x:</td>
<td> </td>
</tr>
</table>

**Legenda**

:heavy_check_mark: - Etapa concluída

:heavy_multiplication_x: - Tempo estimado para conclusão da etapa

:warning: - Etapa em atraso
***

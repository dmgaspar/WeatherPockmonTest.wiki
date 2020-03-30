## Introdução
Porkemon Weather é um projeto que tem como objetivo descobrir onde vivem os pokemon no planeta terra.
Imaginando que os pokémon fossem reais, em que lugares do mundo foi definito o seguintes requisito:

## Requisitos

1. Dividir os Pokemon de acordo com o clima do nosso planeta 

Abaixo encontra-se a regras para cada tipo:
* 	Lugares onde a temperatura for menor (<) que 5ºC, deve-se retornar um pokémon de gelo (ice).
*	Lugares onde a temperatura estiver entre (>=) 5ºC e (<) 10ºC, deve-se retornar um pokémon do tipo água (water).
*	Lugares onde a temperatura estiver entre (>=) 12ºC e (<) 15ºC, deve-se retornar um pokémon do tipo grama (grass).
*	Lugares onde a temperatura estiver entre (>=) 15ºC e (<) 21ºC, deve-se retornar um pokémon do tipo terra (ground).
*	Lugares onde a temperatura estiver entre (>=) 23ºC e (<) 27ºC, deve-se retornar um pokémon do tipo inseto (bug).
*	Lugares onde a temperatura estiver entre (>=) 27ºC e 33ºC inclusive, deve-se retornar um pokémon do tipo pedra (rock).
*	Lugares onde a temperatura for maior que 33ºC, deve-se retornar um pokémon do tipo fogo (fire).
*	Para qualquer outra temperatura, deve-se retornar um pokémon do tipo normal.
*	E, no caso em que esteja chovendo na região um pokémon elétrico (electric) deve ser retornado, independente da temperatura.

2. Em uma página HTML deve ser possível informar uma cidade de qualquer lugar do mundo.

3. De acordo com as condições climáticas desta cidade deve-se exibir um Pokémon baseado em seu tipo (fogo, água, elétrico, etc) seguindo as regras definidas acima.

4. Usar as seguintes API para fazer a cunsulta do tempo e dos tipos de Pokémons que vivem naquela cidade.
*	Para consultas de condições climáticas utilize a API [OpenWeatherMap](https://openweathermap.org/api);
*	Para consultas de Pokémons utilize a API [PokéAPI](https://pokeapi.co/docs/v2.html/).

5. Após a consulta deve-se exibir na tela:
*	Temperatura atual da cidade em graus Celcius;
*	Se está chovendo ou não;
*	Nome do Pokémon seguindo as regras acima.

## Arquitetura
Como se trata de uma aplicação Web, o padrão arquitetural escolhido para as características desse projeto foi o MVC (Model-View-Controller). Essa arquitetura é distribuída em três camadas independentes o que proporciona uma manutenção mais fácil e com possível reaproveitamento das classes e partes do projeto em futuros projetos. 

Distribuição das classes em cada camada:
### View: 
- About. cshtml – Pagina de informações sobre a aplicação
- Contact.cshtml – Pagina que exibe contatos
- Index.cshtml – Pagina inicial da aplicação, onde aparece um campo para entrar com o nome da cidade e um botão para fazer a pesquisa.
LookUpPokemon.cshtml – Pagina que mostra o resultado da pesquisa.

### Controller:
HomeController: Essa classe é responsável por interpretar as ações do usuário e mapear para as chamadas do Modelo.

### Model:
A camada modelo foi divido em alguns diretórios para facilitar a organização do projeto.
**Data: **
*  PokemonInfo .cs: Esta classe guarda as informações que serão utilizadas nos algoritmos da camada Model e também nas exibições dos resultados na camada View.
* PokemonType.cs: Classe que guarda as constantes referentes ao tipo de pokemon.

* **Data/Json** 
– Contém as classes utilizadas para receber as informações enviadas pelas API OpenWeatherMap, e PokéAPI.

* **Data/Service**
* PokemonService.cs:  classe responsável por acessar as API assim como a implementação da lógica de negócio da aplicação relacionadas as informações referentes ao pokemon.

## Tecnologia:
*  ASP .NET Core MVC 5.
*  Linguagem C# 
* Razor Engine View – inserir e manipular dados da View
* Newtonsoft.Json -  acessar as API


## Setup:
* Instalar o Microsoft Visual Studio Community 2019 ou outra versão compatível. É necessário que tenha instalado o módulo “ASP.NET and web development”, caso contrário será necessário instalar.
* Fazer o clone ou download do projeto em uma pasta local.
* Abrir o arquivo WeatherPockmonTest.sln no Visual Studio, compilar e executar o projeto. 
* Ao executar a aplicação é carregado o IIS automaticamente e a página principal da aplicação ira se abrir no seu navegador favorito. 
* A página principal irá apresentar um campo para entrar com nome da cidade e um botão para se fazer a pesquisa do pokemon que vive nesta cidade. 
* O resultado da pesquisa vai ser exibido em uma outra página com as seguintes informações:
Cidade da pesquisa, se está chovendo ou não, temperatura e o pokemon que vive nesta cidade.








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
Como se trata de uma aplicação Web, o padrão arquitetural escolhido para as caracteristicas desse projeto foi o MVC(Model-View-Controller). Essa arquitetura usa treis camadas




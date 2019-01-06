## Configurando o Sensor

Os Sensores Ultrassônicos (US) são usados para medir distância. Nos sensores utilizados no Kit da Lego podemos realizas sua leitura em centímetros ou em polegadas. Para usá-los é necessário especificar a porta que ele será ligado e configurar o modo de operação dele como Lowspeed utilizando a função `SetSensorLowspeed()`. Para fazer uma leitura basta usar a função `SensorUS()`, essa função inclui um atraso de 15 milisegundos, pois o sensor não suporta leituras mais frequentes.

Como o sensor ultrassônico utiliza o protocolo de comunicação [I2C](http://www.arduinobr.com/arduino/i2c-protocolo-de-comunicacao/) seu valor não pode ser lido pela função `Sensor(n)`.

## Filtros

Nem sempre as leituras dos sensores são boas. As vezes ela é imprecisa ou então muito sensível a pequenas variações, por exemplo ele fazer uma leitura que não faz sentido (lixo de leitura, ruído) ou então para uma faixa especifica de distância ele deixa de ter leituras boas fazendo com que o seu código deixe de funcionar. Nesses casos é necessário fazer filtros para que as leituras possam ser usadas. Existem diversos tipos de filtros que podemos fazer, entre eles o filtro de mediana, exemplo 2, e o filtro de média móvel, exemplo 3, sendo que o melhor a ser usado depende do problema enfrentado.

### Filtro de Mediana

Esse filtro pega mais de uma leitura por iteração do código, ordena as leituras em um vetor e utiliza o valor mediano para ser considerado. Esse filtro serve para casos do sensor conseguir ler o valor real, porém eventualmente lendo algum ruído. Pode-se usar com meis leituras do que 5, porém isso pode deixar o programa lento.

### Filtro de Média Móvel

Esse filtro pega apenas uma leitura por iteração e subistitui a leitura mais antiga pela nova e calcula a média aritmética do número total de leituras consideradas novas, ou seja ele guarda em uma quantidade determinada de leituras e calcula a média dessas leituras ao invés de considerar apenas a leitura atual. Esse filtro é útil para que o sistema não fique muito sensível a pequenas variações, pois ele considera um histórico de leituras. Ele também melhora a sensibilidade a ruído. Nesse caso foi usada 4 leituras para o histórico.
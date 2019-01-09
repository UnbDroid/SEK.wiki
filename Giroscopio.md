<br>

![](https://github.com/UnbDroid/SEK/blob/master/docs/wiki_docs/img/gyro.jpg)

<br>

O sensor giroscópio utilizado está descrito no seguinte link:
[HiTechnic Gyro](http://www.hitechnic.com/cgi-bin/commerce.cgi?preadd=action&key=NGY1044)
Como é visto no site, o sensor é da HiTechnic e mede a **velocidade angular** de um único eixo.

Como nas competições esse sensor foi mais utilizado para calcular o ângulo de giro do robô, é necessário que seja feita uma integração númerica simples em software para transformar o valor lido do sensor no ângulo.

Um exemplo de código que realiza essa integração pode ser encontrado na pasta de sensores desse git.

Falta falar sobre o offset desse sensor.
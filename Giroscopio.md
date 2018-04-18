O sensor giroscópio utilizado está descrito no seguinte link:
[HiTechnic Gyro](http://www.hitechnic.com/cgi-bin/commerce.cgi?preadd=action&key=NGY1044)
Como é visto no site, o sensor é da HiTechnic e mede a **velocidade angular** de um único eixo.

Como nas competições esse sensor foi mais utilizado para calcular o ângulo de giro do robô, é necessário que seja feita uma integração númerica simples em software para transformar o valor lido do sensor no ângulo.

Um exemplo de código que realiza essa integração e de uso do sensor pode ser vista abaixo.

``
SetSensorHTGyro(GYRO);

/* Admite-se que o robô estará girando na posição correta.*/
sub GetAngle(float degrees){
    float angle = 0, gyro = 0;
    unsigned long time, prev_time;
    time = CurrentTick();
    while(angle > degrees){
        prev_time = time;
        time = CurrentTick();
        gyro = SensorHTGyro(GYRO, offset);
        angle += gyro * (time - prev_time)/1000.0;
    }
}
``

Falta falar sobre o offset desse sensor.
# Documentação do Sensor do Acelerômetro

E um sensor responsavel por medir a aceleração, ou a mudança de velocidade, e a vibração. Neste documento é falado e demonstrado com base em um projeto já estabelecido, logo é necessario ficar atento com as mudanças necessarias para seu projeto.

## Instalações

Para a construção desse projeto é possivel obtar entre usar o aplicativo do Arduino para fazer a programação do codigo e o upload, ou o visual studio code, Ambos são necessarios instalar extensões.

**Arduino**
- Instalar ESP32 dev module
- Instalar ADXL345

**VS CODE**
- Instalar a extensão PLatformIo IDE na aba de extensões 
- Adicione o arquivo platformio.ini
    lib_des = adafruit/Adafruit ADXL345


## Teste

Para realizar os teste necessarios basta fazer o upload do codigo e pegando com cuidado o PCB (para não estragar o cabo) move ele em eixos unicos, tentando não mover em outro eixo. Se caso mostrar os valores esperados teremos a confirmação que esta funcionando   

**Codigo Teste (em arduino)**

    #include <Wire.h>
    #include <Adafruit_Sensor.h>
    #include <Adafruit_ADXL345_U.h>

    Adafruit_ADXL345_Unified accel = Adafruit_ADXL345_Unified(123);

    void setup() {
    Serial.begin(9600);

     if (!accel.begin()) {
        Serial.println("ADXL345 nao encontrado!");
        while (1);
    }

    accel.setRange(ADXL345_RANGE_2_G); // ±2g
    Serial.println("ADXL345 pronto!");
    }

    void loop() {
    sensors_event_t event;
    accel.getEvent(&event);

    Serial.print("X: ");
    Serial.print(event.acceleration.x);
    Serial.print("  Y: ");
    Serial.print(event.acceleration.y);
    Serial.print("  Z: ");
    Serial.print(event.acceleration.z);
    Serial.println(" m/s^2");

    delay(500);
    }

Para acessar o **serial monitor** basta ir em ferramentas (tools) e clicar em monitor serial (serial monitor), ou ctrl + shift + M. E arrumar o canal em que esta sendo enviado (neste caso 9600U).

**AUTOR**
@Maxter33



# Documentação do Sensor do Acelerômetro

E um sensor responsavel por medir a temperatura e a humidade, ou a mudança delas. Neste documento é falado e demonstrado com base em um projeto já estabelecido, logo é necessario ficar atento com as mudanças necessarias para seu projeto.

## Instalações

Para a construção desse projeto é possivel obtar entre usar o aplicativo do Arduino para fazer a programação do codigo e o upload, ou o visual studio code, Ambos são necessarios instalar extensões.

**Arduino**
- Instalar ESP32 dev module

**VS CODE**
- Instalar a extensão PLatformIo IDE na aba de extensões 
- Adicione o arquivo platformio.ini
    lib_des = adafruit/Adafruit ADXL345


## Teste

Para realizar o teste de depuração necessario basta fazer o upload do codigo e pegando com cuidado o PCB (para não estragar o cabo) move ele em eixos unicos, tentando não mover em outro eixo. Se caso mostrar os valores esperados teremos a confirmação que esta funcionando   

**Codigo Teste (em arduino)**

    #include <Wire.h>

    #define HDC3022_ADDR 0x44   // Pode ser 0x44 ou 0x45
    #define CMD_MEASURE_MSB 0x24
    #define CMD_MEASURE_LSB 0x00

    void setup() {
    Serial.begin(115200);
    Wire.begin(21, 22);
    }

    void loop() {
    // Dispara medição
    Wire.beginTransmission(HDC3022_ADDR);
    Wire.write(CMD_MEASURE_MSB);
    Wire.write(CMD_MEASURE_LSB);
    Wire.endTransmission();

    delay(20); // tempo típico de conversão

    // Lê dados (Temp + Umidade)
    Wire.requestFrom(HDC3022_ADDR, (uint8_t)6);

    uint16_t rawTemp = (Wire.read() << 8) | Wire.read();
    Wire.read(); // CRC (ignorado)

    uint16_t rawHum = (Wire.read() << 8) | Wire.read();
    Wire.read(); // CRC (ignorado)

    // Conversão conforme datasheet
    float temperatura = -45.0 + 175.0 * ((float)rawTemp / 65535.0);
    float umidade = 100.0 * ((float)rawHum / 65535.0);

    Serial.print(temperatura);
    Serial.print(",");
    Serial.println(umidade);

    delay(1000);
    }


Para acessar o **serial monitor** basta ir em ferramentas (tools) e clicar em monitor serial (serial monitor), ou ctrl + shift + M. E arrumar o canal em que esta sendo enviado (neste caso 115200U).

**AUTOR**
@Maxter33



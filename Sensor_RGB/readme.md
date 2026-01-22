# Documentação do Sensor do RGB

É um sensor responsavel por medir as intensidades das cores vermelho, verde e azul (Possuindo opção de medir assim como a intensidade da luz). Neste documento é falado e demonstrado com base em um projeto já estabelecido, logo é necessario ficar atento com as mudanças necessarias para seu projeto.

## Instalações

Para a construção desse projeto é possivel obtar entre usar o aplicativo do Arduino para fazer a programação do codigo e o upload, ou o visual studio code, Ambos são necessarios instalar extensões.

**Arduino**
- Instalar ESP32 dev module
- Instalar TCS34725

**VS CODE**
- FAZER ESSA PARTE


## Teste

Para realizar os teste necessarios basta fazer o upload do codigo e pegando com cuidado o PCB (para não estragar o cabo) move ele em eixos unicos, tentando não mover em outro eixo. Se caso mostrar os valores esperados teremos a confirmação que esta funcionando   

**Codigo Teste (em arduino)**

  #include <Wire.h>
  #include <Adafruit_TCS34725.h>

  Adafruit_TCS34725 tcs =
    Adafruit_TCS34725(TCS34725_INTEGRATIONTIME_614MS, TCS34725_GAIN_1X);

  void setup(void) {
    Serial.begin(9600);

    if (tcs.begin()) {
      Serial.println("Found sensor");
    } else {
      Serial.println("No TCS34725 found ... check your connections");
      while (1);
    }
    // Now we're ready to get readings!
  }

  void loop(void) {
    uint16_t r, g, b, c, colorTemp, lux;

    tcs.getRawData(&r, &g, &b, &c);
    colorTemp = tcs.calculateColorTemperature(r, g, b);
    lux = tcs.calculateLux(r, g, b);

    float r_norm = (float)r / c;
    float g_norm = (float)g / c;
    float b_norm = (float)b / c;

    int R = (int)(r_norm * 255);
    int G = (int)(g_norm * 255);
    int B = (int)(b_norm * 255);

    Serial.print("Color Temp: ");
    Serial.print(colorTemp, DEC);
    Serial.print(" K - ");
    Serial.print("Lux: ");
    Serial.print(lux, DEC);
    Serial.print(" - ");
    Serial.print("RGB(");
    Serial.print(R);
    Serial.print(", ");
    Serial.print(G);
    Serial.print(", ");
    Serial.print(B);
    Serial.println(")");

    Serial.print("C: ");
    Serial.print(c, DEC);
    Serial.println(" ");

    delay(1000);
  }


Para acessar o **serial monitor** basta ir em ferramentas (tools) e clicar em monitor serial (serial monitor), ou ctrl + shift + M. E arrumar o canal em que esta sendo enviado (neste caso 9600U).

**AUTOR**
@Maxter33



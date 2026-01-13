# Documentação do Sensor do Acelerômetro

E um sensor responsavel por medir a turbidez da agua. Neste documento é falado e demonstrado com base em um projeto já estabelecido, logo é necessario ficar atento com as mudanças necessarias para seu projeto.

## Instalações

Para a construção desse projeto é possivel obtar entre usar o aplicativo do Arduino para fazer a programação do codigo e o upload, ou o visual studio code, Ambos são necessarios instalar extensões.

**Arduino**
- Instalar ESP32 dev module
- Instalar Adafruit_ADS1X15

**VS CODE**
- Instalar a extensão PLatformIo IDE na aba de extensões 
- Adicione o arquivo platformio.ini
    lib_des = adafruit/Adafruit ADS1x15


## Teste

Para realizar os teste necessarios basta fazer o upload do codigo e pegando com cuidado o PCB (para não estragar o cabo) move ele em eixos unicos, tentando não mover em outro eixo. Se caso mostrar os valores esperados teremos a confirmação que esta funcionando   

**Codigo Teste (em vs code)**

#include <Arduino.h>
#include <Adafruit_ADS1X15.h>

#define   ADC_16BIT_MAX   65536
#define PINO 32

Adafruit_ADS1115 ads;  /* Use this for the 16-bit version */

float ads_InputRange = 6.144f;
float ads_bit_Voltage = (ads_InputRange * 2) / (ADC_16BIT_MAX - 1);

void setup(void)
{

  pinMode(PINO, OUTPUT);
  digitalWrite(PINO, HIGH);

  Serial.begin(9600);
  Serial.println("Hello!");

  Serial.println("Single-ended readings from AIN0 with >3.0V comparator");
  Serial.println("ADC Range: +/- 6.144V (1 bit = 3mV/ADS1015, 0.1875mV/ADS1115)");

  if (!ads.begin(0x49)) {
    Serial.println("Failed to initialize ADS.");
    while (1);
  }

}

void loop(void)
{

  int16_t ads_ch0 = 0;
  int16_t nano_ch0_0 = 0;           // usando referencia de Vcc (5V)
  int16_t nano_ch0_1 = 0;           // usando referencia interna (1.1V)

  float ads_Voltage_ch0 = 0.0f;

  ads_ch0 = ads.readADC_SingleEnded(0);
  ads_Voltage_ch0 = ads_ch0 * ads_bit_Voltage;

  Serial.println("comunicando");
  Serial.print(ads_ch0);    Serial.print("\t\t");   Serial.print(ads_Voltage_ch0,15);       Serial.print("\t\t");
  Serial.println();
  
  delay(200);
}

Para acessar o **serial monitor** basta ir em ferramentas (tools) e clicar em monitor serial (serial monitor), ou ctrl + shift + M. E arrumar o canal em que esta sendo enviado (neste caso 9600U).

**AUTOR**
@Maxter33



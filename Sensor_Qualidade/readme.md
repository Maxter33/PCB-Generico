# Documentação do Sensor do Acelerômetro

E um sensor responsavel por medir a qualidade da agua. Neste documento é falado e demonstrado com base em um projeto já estabelecido, logo é necessario ficar atento com as mudanças necessarias para seu projeto.

## Instalações

Para a construção desse projeto é possivel obtar entre usar o aplicativo do Arduino para fazer a programação do codigo e o upload, ou o visual studio code, Ambos são necessarios instalar extensões.

**Arduino**
- Não foi necessario instalar nada.


## Teste

Para realizar os teste necessarios basta fazer o upload do codigo e pegando com cuidado o PCB (para não estragar o cabo) move ele em eixos unicos, tentando não mover em outro eixo. Se caso mostrar os valores esperados teremos a confirmação que esta funcionando   

**Codigo Teste (em arduino)**

    #define TDS_PIN 34   // Pino ADC do ESP32

    void setup() {
    Serial.begin(115200);
    delay(1000);

    Serial.println("=== DEBUG TDS METER V1.0 ===");

    // Configuração do ADC do ESP32
    analogReadResolution(12);          // 12 bits → 0 a 4095
    analogSetAttenuation(ADC_11db);    // até ~3.3V
    }

    void loop() {
    int adcValue = analogRead(TDS_PIN);

    // Converte ADC para tensão (aproximada)
    float voltage = adcValue * (3.3 / 4095.0);

    Serial.print("ADC bruto: ");
    Serial.print(adcValue);
    Serial.print(" | Tensao: ");
    Serial.print(voltage, 3);
    Serial.println(" V");

    delay(1000);
}


Para acessar o **serial monitor** basta ir em ferramentas (tools) e clicar em monitor serial (serial monitor), ou ctrl + shift + M. E arrumar o canal em que esta sendo enviado (neste caso 115200U).

**AUTOR**
@Maxter33



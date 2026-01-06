# Documentação do Sensor do Acelerômetro

E um sensor responsavel por medir a turbidez da agua. Neste documento é falado e demonstrado com base em um projeto já estabelecido, logo é necessario ficar atento com as mudanças necessarias para seu projeto.

## Instalações

Para a construção desse projeto é possivel obtar entre usar o aplicativo do Arduino para fazer a programação do codigo e o upload, ou o visual studio code, Ambos são necessarios instalar extensões.

**Arduino**
- Instalar ESP32 dev module
- Instalar ADXL345

**VS CODE**
- FAZER ESSA PARTE


## Teste

Para realizar os teste necessarios basta fazer o upload do codigo e pegando com cuidado o PCB (para não estragar o cabo) move ele em eixos unicos, tentando não mover em outro eixo. Se caso mostrar os valores esperados teremos a confirmação que esta funcionando   

**Codigo Teste (em arduino)**

int turbidezPin = 34; // Pino analógico conectado ao AO do sensor
int valorTurbidez = 0;

void setup() {
  Serial.begin(115200);
}

void loop() {
  valorTurbidez = analogRead(turbidezPin);
  float tensao = valorTurbidez * (5.0 / 4095.0); // ESP32 ADC 12 bits
  Serial.print("Valor bruto: ");
  Serial.print(valorTurbidez);
  Serial.print(" | Tensão: ");
  Serial.println(tensao);
  
  delay(1000);
}

Para acessar o **serial monitor** basta ir em ferramentas (tools) e clicar em monitor serial (serial monitor), ou ctrl + shift + M. E arrumar o canal em que esta sendo enviado (neste caso 9600U).

**AUTOR**
@Maxter33



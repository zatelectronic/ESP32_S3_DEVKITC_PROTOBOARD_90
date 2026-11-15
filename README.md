# ESP32-S3 DEVKITC-1 PROTOBOARD 90° — ESP32-S3-DevKitC-1 (44 pinos) em pé na protoboard

Placa adaptadora da **Zat Electronic**: a **ESP32-S3-DevKitC-1 (ESP32-S3-WROOM-1, 44 pinos)** encaixa em 2 barras fêmea 1×22 e **todos os 44 pinos** saem numa **barra de pinos 1×44 a 90°** na borda de baixo. A placa fica **em pé na protoboard** e ocupa só **uma linha de furos por pino**.

<p align="center">
  <img src="imagem_2.png" width="90%">
</p>

## Funcionalidades
- ✅ **ESP32-S3-DevKitC-1 44 pinos** removível, em 2 barras fêmea 1×22 (fileiras a 22,86 mm)
- ✅ **Barra 1×44 90°** na borda: **pino n da barra = pino n da DevKit** (1 → 44 da esquerda para a direita, vista de cima)
- ✅ Nome de cada pino na serigrafia (frente) e **GND destacados em caixa**
- ✅ **Antena sem cobre embaixo**: área de keepout (sem trilha, via nem zona) sob a antena do ESP32-S3-WROOM-1
- ✅ **Verso didático com tabelas de traços**: mapa dos 36 GPIO (ADC · toque · UART · I2C · SPI · USB · JTAG · PSRAM · boot), tabela de alimentação/controle e quadro de atenção 3,3 V
- ✅ Logos ZAT ELECTRONIC, KiCad e Open Source Hardware; bandeira do Brasil + MADE IN BRAZIL na frente e no verso
- ✅ Cantos arredondados (r = 1 mm)
- ✅ Roteamento numa camada só, **sem via**, sem cruzamentos; GND nas 2 faces
- ✅ 3V3, 5V e GND com trilha de 0,6 mm (net class POWER); sinais 0,3 mm
- ✅ 100% THT · 2 camadas · **130,47 × 51,97 mm**

## Pinagem da barra J1 (vista de cima, da esquerda para a direita)

| J1 | Sinal | J1 | Sinal | J1 | Sinal | J1 | Sinal |
|---|---|---|---|---|---|---|---|
| 1 | 3V3 | 12 | GPIO8 (SDA) | 23 | GND | 34 | GPIO37 (PSRAM*) |
| 2 | 3V3 | 13 | GPIO3 (boot) | 24 | GND | 35 | GPIO38 (LED RGB v1.1) |
| 3 | EN (RST) | 14 | GPIO46 (boot) | 25 | GPIO19 (USB D-) | 36 | GPIO39 (MTCK) |
| 4 | GPIO4 | 15 | GPIO9 (SCL) | 26 | GPIO20 (USB D+) | 37 | GPIO40 (MTDO) |
| 5 | GPIO5 | 16 | GPIO10 (SS) | 27 | GPIO21 | 38 | GPIO41 (MTDI) |
| 6 | GPIO6 | 17 | GPIO11 (MOSI) | 28 | GPIO47 | 39 | GPIO42 (MTMS) |
| 7 | GPIO7 | 18 | GPIO12 (SCK) | 29 | GPIO48 (LED RGB v1.0) | 40 | GPIO2 |
| 8 | GPIO15 | 19 | GPIO13 (MISO) | 30 | GPIO45 (boot) | 41 | GPIO1 |
| 9 | GPIO16 | 20 | GPIO14 | 31 | GPIO0 (BOOT) | 42 | GPIO44 (RX0) |
| 10 | GPIO17 (TX1) | 21 | 5V | 32 | GPIO35 (PSRAM*) | 43 | GPIO43 (TX0) |
| 11 | GPIO18 (RX1) | 22 | GND | 33 | GPIO36 (PSRAM*) | 44 | GND |

## Verso da placa (mapa dos GPIO)

<p align="center">
  <img src="imagem_3.png" width="90%">
</p>

Como ler: `ADC1_3` = ADC1 canal 3; `T4` = toque 4; `boot` = pino de inicialização (GPIO0, 3, 45, 46) — evite carga que force nível na partida; `PSRAM*` = GPIO35-37 usados pela PSRAM octal nos módulos N8R8/N16R8 (não use nesses módulos).

## Montagem
1. Solde as **2 barras fêmea 1×22** nos furos da DevKit (fileiras a 22,86 mm).
2. Solde a **barra 1×44 90°**: corpo plástico deitado sobre a placa, pinos saindo pela borda de baixo.
3. Encaixe a DevKit (antena para a esquerda, USB para a direita, pino 1 = 3V3 no quadrado) e espete a placa em pé na protoboard.

## Cuidados
- Lógica **3,3 V**, sem proteção: não ligue 5 V nos GPIO.
- **ADC2** (GPIO11-20) não lê com o Wi-Fi ligado — use ADC1 (GPIO1-10).
- **GPIO0** em LOW na partida entra em modo de gravação; **GPIO45** e **GPIO46** devem ficar em LOW na partida.
- **GPIO19/20** são a USB nativa (porta "USB" da DevKit); **GPIO43/44** são a UART0 (porta "UART").
- **5V** = USB ou fonte externa de 5 V. **3V3** é saída do regulador da DevKit — consumo externo limitado.
- Não coloque metal nem cobre perto da antena (lado esquerdo).

## Lista de materiais
| Ref. | Qtd | Item | Footprint |
|---|---|---|---|
| U1 | 1 | ESP32-S3-DevKitC-1 44 pinos (ESP32-S3-WROOM-1) | ZAT_Board_Espressif:ESP32-S3-DevKitC |
| — | 2 | Barra fêmea 1×22 passo 2,54 mm (encaixe da DevKit) | nos furos do U1 |
| J1 | 1 | Barra de pinos macho 1×44 90° passo 2,54 mm (ou 1×40 + 1×04) | ZAT_Connector:PinHeader_1x44_P2.54mm_Horizontal_EdgeMount |

## Esquemático (KiCad 10)
| Pág. | Folha | Conteúdo |
|---|---|---|
| 1 | Capa (A2) | blocos, pinagem colorida da barra, vista da placa |
| 2 | ESP32 | U1 + global labels dos 44 pinos + **função de cada pino ao lado do label** + legenda |
| 3 | BARRA_90 | J1 1×44 90° com a função de cada pino |

## Arquivos
- `ESP32_S3_DEVKITC_PROTOBOARD_90.kicad_pro` — projeto KiCad 10 (bibliotecas globais KiCad + ZAT, sem pasta lib)
- `Zat_TitleBlock.kicad_wks` — moldura Zat Electronic

## Licença / autor
Projeto **Zat Electronic** — Kenneth Zat · Osasco/SP · hardware aberto · Instagram: @zatelectronic

*Revisão R01 — 2026-11-14 — KiCad 10.*

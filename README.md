<div align="center">

<img src="imagem_1.png" alt="ESP32-S3 DEVKITC-1 PROTOBOARD 90° — render 3D" width="920"/>

# ESP32-S3 DEVKITC-1 PROTOBOARD 90°

### ESP32-S3 DevKitC-1 de 44 pinos em pé na protoboard

**44 pinos acessíveis · módulo removível · mais espaço para prototipar**

[![KiCad 10](https://img.shields.io/badge/KiCad-10-blue?logo=kicad&logoColor=white)](https://www.kicad.org/)
[![PCB de 2 camadas](https://img.shields.io/badge/PCB-2%20camadas-426FB6)](#dados-da-pcb)
[![Montagem PTH](https://img.shields.io/badge/Montagem-PTH-blueviolet)](#lista-de-materiais)
[![Parceria NextPCB](https://img.shields.io/badge/Fabricado%20em-parceria%20com%20NextPCB-e53935)](#parceria-nextpcb)

**Projeto de Kenneth Zat (KennethZat) · ZAT ELECTRONIC · Osasco, Brasil**

</div>

---

## Índice

- [Visão geral](#vis%C3%A3o-geral)
- [Parceria NextPCB](#parceria-nextpcb)
- [Renders 3D](#renders-3d)
- [Dados da PCB](#dados-da-pcb)
- [Funcionalidades](#funcionalidades)
- [Pinagem da barra J1](#pinagem-da-barra-j1-vista-de-cima-da-esquerda-para-a-direita)
- [Verso da placa](#verso-da-placa)
- [Montagem](#montagem)
- [Cuidados elétricos e compatibilidade](#cuidados-el%C3%A9tricos-e-compatibilidade)
- [Lista de materiais](#lista-de-materiais)
- [Esquemático e arquivos](#esquem%C3%A1tico-kicad-10)
- [Fabricar na NextPCB](#fabricar-na-nextpcb)
- [Revisões e verificações](#revis%C3%B5es-e-verifica%C3%A7%C3%B5es)
- [Autor e termos de uso](#autor-e-termos-de-uso)

---

## Visão geral

O adaptador coloca a ESP32-S3-DevKitC-1 na vertical e distribui os 44 pinos em uma barra 1×44 de ângulo reto. O módulo encaixa em duas barras fêmeas e pode ser removido; a borda de pinos se conecta à protoboard, deixando o centro livre para o circuito de aplicação.

O verso da placa funciona como referência rápida de ADC, touch, UART, I²C, SPI, USB, JTAG, boot e PSRAM. A região da antena do ESP32-S3-WROOM-1 conta com keepout sem cobre, trilhas ou zonas; zonas GND estão presentes nas duas faces.

### Para que serve

- Desenvolver protótipos com acesso fácil aos sinais do módulo.
- Montar sensores, displays e circuitos auxiliares sem cobrir o centro da protoboard.
- Usar a placa de desenvolvimento de forma removível, sem soldá-la diretamente ao adaptador.
- Consultar a pinagem durante a montagem sem depender de uma folha separada.

## Parceria NextPCB

Este projeto foi desenvolvido por **Kenneth Zat (KennethZat), da ZAT ELECTRONIC, em colaboração com a [NextPCB](https://www.nextpcb.com/)**. A PCB apresentada neste projeto foi fabricada pela NextPCB. A parceria conecta o projeto eletrônico à fabricação da placa e torna possível compartilhar com a comunidade o processo e os arquivos de hardware.

Agradeço à equipe da **NextPCB** pelo apoio ao projeto e por contribuir para que esta solução chegue a makers, estudantes, professores e entusiastas de eletrônica. 🇧🇷🤝🌏

## Renders 3D

<div align="center">

<img src="imagem_2.png" alt="Vista 3D montada de ESP32-S3 DEVKITC-1 PROTOBOARD 90°" width="84%"/>

*Vista montada: módulo encaixado no adaptador e conector lateral para a protoboard.*

<img src="imagem_3.png" alt="Verso de ESP32-S3 DEVKITC-1 PROTOBOARD 90° com guia de pinos" width="84%"/>

*Verso da placa: identificação e consulta das funções dos pinos.*

</div>

## Dados da PCB

| Parâmetro | Especificação |
|---|---|
| Módulo compatível | ESP32-S3-DevKitC-1 · ESP32-S3-WROOM-1 · versão de 44 pinos |
| Dimensões | 130,47 × 51,97 mm |
| Camadas | 2 · F.Cu e B.Cu |
| Montagem | 100% por furos metalizados (PTH/THT) |
| Header da protoboard | 1×44 a 90° · passo 2,54 mm (alternativa: 1×40 + 1×04) |
| Soquetes do módulo | 2 barras fêmeas 1×22 · fileiras a 22,86 mm |
| Roteamento | Sinais em uma face, sem vias; zona(s) GND conforme especificação da revisão |
| Ferramenta CAD | KiCad 10 |
| Revisão atual | R01 · 14/11/2026 |

> **Compatibilidade mecânica:** esta revisão foi desenhada para a ESP32-S3-DevKitC-1 oficial com fileiras separadas por 22,86 mm; clones podem variar. GPIO trabalham em 3,3 V e não toleram 5 V. Consulte as notas da variante do módulo: GPIO35–37 podem ser usados pela PSRAM octal, e GPIO de boot precisam de níveis corretos durante a partida.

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

## Verso da placa

(mapa dos GPIO)

Como ler: `ADC1_3` = ADC1 canal 3; `T4` = toque 4; `boot` = pino de inicialização (GPIO0, 3, 45, 46) — evite carga que force nível na partida; `PSRAM*` = GPIO35-37 usados pela PSRAM octal nos módulos N8R8/N16R8 (não use nesses módulos).

## Montagem

e uso

A lista de materiais, orientação de encaixe, tabela de pinagem e cuidados elétricos estão nas seções técnicas abaixo. Recomenda-se montar e inspecionar a placa sem alimentação; em seguida, encaixar o módulo na orientação descrita e testar as conexões antes de ligar periféricos.

### Verificações antes da fabricação

As notas R01 registram conferências de correspondência esquemático/PCB, ERC simulado, serigrafia, keepout da antena e folgas. Antes de fabricar, confira o modelo exato da DevKitC-1 e rode ERC/DRC no KiCad 10.

## Cuidados elétricos e compatibilidade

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

## Arquivos do projeto

| Recurso | Arquivo |
|---|---|
| **Pacote Gerber + furação** | [`production/ESP32-S3_DEVKITC-1_PROTOBOARD_90__ESP32-S3_DevKitC-1_44_pinos_em_pé_na_protoboard_R01.zip`](production/ESP32-S3_DEVKITC-1_PROTOBOARD_90__ESP32-S3_DevKitC-1_44_pinos_em_pé_na_protoboard_R01.zip) |
| Projeto KiCad | [`ESP32_S3_DEVKITC_PROTOBOARD_90.kicad_pro`](ESP32_S3_DEVKITC_PROTOBOARD_90.kicad_pro) |
| PCB | [`ESP32_S3_DEVKITC_PROTOBOARD_90.kicad_pcb`](ESP32_S3_DEVKITC_PROTOBOARD_90.kicad_pcb) |
| Esquemático principal | [`ESP32_S3_DEVKITC_PROTOBOARD_90.kicad_sch`](ESP32_S3_DEVKITC_PROTOBOARD_90.kicad_sch) |
| Renders e imagens | [`imagem_1.png`](imagem_1.png), [`imagem_2.png`](imagem_2.png), [`imagem_3.png`](imagem_3.png) |
| Modelos 3D | pasta [`packages3D/`](packages3D/) |
| Notas de revisão | [LEIA-ME_REVISAO_R01.md](LEIA-ME_REVISAO_R01.md) |

> O projeto utiliza KiCad 10 e bibliotecas padrão do KiCad junto a bibliotecas ZAT. Em outro computador, configure as bibliotecas ZAT referenciadas no projeto para visualizar e editar todos os símbolos, footprints e modelos corretamente.

## Fabricar na NextPCB

O pacote ZIP acima contém camadas Gerber e arquivos de furação PTH/NPTH. Para solicitar a fabricação:

1. Baixe o ZIP da revisão indicada e envie os arquivos Gerber na página de pedido da [NextPCB](https://www.nextpcb.com/).
2. Confira dimensões, número de camadas, contorno e arquivos de furação no visualizador antes de confirmar as opções do pedido.
3. Consulte as instruções oficiais da NextPCB: [como fazer um pedido de PCB](https://support.nextpcb.com/portal/en/kb/articles/how-to-place-a-pcb-order).

> Este repositório é a referência para a revisão indicada. Se editar a PCB no KiCad, gere novamente os Gerbers e a furação a partir dos arquivos atualizados e inspecione o resultado antes de encomendar.

## Revisões e verificações

As notas R01 registram conferências de esquema e PCB, ERC simulado, textos e serigrafia, keepout da antena e folgas entre redes. Rode ERC e DRC no KiCad 10 antes de gerar novos arquivos.

## Autor e termos de uso

Projeto de Kenneth Zat (KennethZat) · ZAT ELECTRONIC · Osasco, Brasil · [GitHub: ZAT ELECTRONIC](https://github.com/zatelectronic) · [YouTube: @kennethzat](https://youtube.com/@kennethzat) · [Instagram: @zatelectronic](https://instagram.com/zatelectronic) · [LinkedIn: Kenneth Zat](https://linkedin.com/in/kennethzat)

O repositório disponibiliza os arquivos do projeto para consulta. Esta revisão não inclui um arquivo `LICENSE`; consulte o autor sobre os termos de redistribuição e fabricação de derivados.

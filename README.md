<div align="center">

<img src="imagem_1.png" alt="ESP32-S3 DEVKITC-1 PROTOBOARD 90° — render 3D" width="920"/>

# ESP32-S3 DEVKITC-1 PROTOBOARD 90°

### ESP32-S3 DevKitC-1 de 44 pinos, em pé na protoboard

**44 pinos expostos · encaixe removível · mais espaço para criar**

[![KiCad](https://img.shields.io/badge/KiCad-10-blue?logo=kicad&logoColor=white)](https://www.kicad.org/)
[![PCB](https://img.shields.io/badge/PCB-2%20camadas-426FB6)](#especifica%C3%A7%C3%B5es-da-pcb)
[![Montagem](https://img.shields.io/badge/Montagem-100%25%20PTH-blueviolet)](#lista-de-materiais)
[![Parceria](https://img.shields.io/badge/Parceria-NextPCB-e53935)](#parceria-nextpcb-e-zat-electronic)
[![Projeto](https://img.shields.io/badge/Projeto-ZAT%20ELECTRONIC-black)](https://github.com/zatelectronic)
[![Brasil](https://img.shields.io/badge/Projetado%20no-Brasil%20%F0%9F%87%A7%F0%9F%87%B7-009c3b)](.)

**ZAT ELECTRONIC × NextPCB** · Projeto de hardware aberto · Osasco, Brasil

</div>

---

## Uma parceria que transforma uma ideia em placa

A **ZAT ELECTRONIC** e a **NextPCB** estão juntas neste projeto para aproximar o projeto eletrônico da fabricação de PCB. Esta placa faz parte de uma família de adaptadores de protoboard criada para resolver um problema cotidiano de makers e educadores: o espaço ocupado pelas placas de desenvolvimento durante a prototipagem.

### O conceito em uma frase

> 44 sinais visíveis. Uma demonstração clara de densidade de pinagem, documentação e encaixe mecânico.

### Sobre o projeto

O adaptador transforma a ESP32-S3-DevKitC-1 de 44 pinos em uma plataforma vertical para protoboard. Duas barras fêmeas mantêm a DevKit removível; um conector de borda 1×44 a 90° apresenta toda a pinagem na protoboard, preservando espaço para o circuito ao redor.

A placa foi pensada também como referência de bancada: identificação dos pinos na frente e tabelas no verso com funções GPIO, ADC, touch, UART, I²C, SPI, USB, JTAG, boot e observações sobre PSRAM. A região sob a antena do ESP32-S3-WROOM-1 tem keepout de cobre; a malha GND ocupa as duas faces.

## Parceria NextPCB e ZAT ELECTRONIC

### Engenharia aberta. Fabricação profissional. Conhecimento compartilhado.

Esta colaboração dá visibilidade ao caminho completo do hardware: **conceito → esquemático → PCB → fabricação → montagem → demonstração**. Os arquivos do projeto estão organizados para que a equipe de marketing e a comunidade técnica possam explorar tanto a solução quanto os detalhes de engenharia.

| O que torna o projeto uma boa história | O que o público pode acompanhar |
|---|---|
| Solução visual e fácil de entender | Da placa renderizada à PCB fabricada |
| Arquivos KiCad e pacote Gerber disponíveis | Leitura do pacote de produção e da serigrafia |
| Montagem 100% por furos (PTH) | Montagem, encaixe do módulo e inserção na protoboard |
| Pinagem e notas técnicas impressas na própria placa | Demonstração prática e dicas de uso seguro |
| Aplicação em educação, makerspaces e prototipagem | Um projeto aberto criado no Brasil |

### Conteúdo editorial da parceria

A história pode ser apresentada em formatos complementares, conforme o calendário combinado entre as equipes:

- **Vídeo principal:** objetivo do adaptador, arquivos de fabricação, placa recebida, montagem e demonstração.
- **Vídeos curtos:** encaixe do módulo, conexão à protoboard e destaques de design.
- **Publicações sociais:** renders, bastidores, detalhes técnicos e chamada para o repositório.
- **Projeto aberto:** arquivos de hardware e instruções acessíveis à comunidade.

> O README documenta a parceria confirmada. Os links de campanha e materiais finais de divulgação poderão ser acrescentados quando publicados.

## Galeria de renders

<div align="center">

<img src="imagem_2.png" alt="ESP32-S3 DevKitC-1 · 44 pinos montado no adaptador — vista 3D" width="86%"/>

*Vista montada: módulo removível, placa adaptadora e conector de borda a 90°.*

<img src="imagem_3.png" alt="Verso da placa com mapa de funções e identificação dos pinos" width="86%"/>

*Vista do verso: referência de sinais, alimentação e orientações de uso.*

</div>

## Destaques de engenharia

- **Pinagem direta e legível:** pino *n* do conector lateral corresponde ao pino *n* do módulo, conforme a orientação indicada no projeto.
- **Construção acessível:** montagem 100% por furos (PTH) com soquetes para remover e substituir a placa de desenvolvimento.
- **Referência incorporada:** nomes de pinos, GND em destaque e tabelas funcionais na serigrafia.
- **Projeto documentado:** esquemático hierárquico, layout PCB, modelos 3D e revisão registrados no repositório.
- **Pensado para prototipagem:** posicionamento vertical que devolve área de trabalho à protoboard.

## Especificações da PCB

| Parâmetro | Especificação |
|---|---|
| Placa compatível | ESP32-S3-DevKitC-1 · ESP32-S3-WROOM-1 · versão de 44 pinos |
| Dimensões | 130,47 × 51,97 mm |
| Camadas | 2 · F.Cu e B.Cu |
| Montagem | 100% por furos metalizados (PTH) |
| Conector para protoboard | 1×44 a 90° · passo 2,54 mm (alternativa 1×40 + 1×04) |
| Soquetes do módulo | 2 barras fêmeas 1×22 · fileiras a 22,86 mm |
| Estratégia de roteamento | Sinais em uma face, sem vias; zona GND conforme descrito nas notas do projeto |
| Ferramenta CAD | KiCad 10 |
| Revisão documentada | R01 · 14/11/2026 |

## Arquivos para fabricação e projeto

O repositório inclui o projeto KiCad editável, esquemático, PCB, renderizações 3D, modelos STEP e um pacote ZIP de produção. O ZIP contém os arquivos Gerber e de furação preparados para cotação e revisão de fabricação.

| Recurso | Arquivo |
|---|---|
| **Pacote Gerber + furação** | [production/ESP32-S3_DEVKITC-1_PROTOBOARD_90__ESP32-S3_DevKitC-1_44_pinos_em_pé_na_protoboard_R01.zip](production/ESP32-S3_DEVKITC-1_PROTOBOARD_90__ESP32-S3_DevKitC-1_44_pinos_em_pé_na_protoboard_R01.zip) |
| Projeto KiCad | [ESP32_S3_DEVKITC_PROTOBOARD_90.kicad_pro](ESP32_S3_DEVKITC_PROTOBOARD_90.kicad_pro) |
| Placa PCB | [ESP32_S3_DEVKITC_PROTOBOARD_90.kicad_pcb](ESP32_S3_DEVKITC_PROTOBOARD_90.kicad_pcb) |
| Esquemático principal | [ESP32_S3_DEVKITC_PROTOBOARD_90.kicad_sch](ESP32_S3_DEVKITC_PROTOBOARD_90.kicad_sch) |
| Modelos 3D | [packages3D/](packages3D/) |
| Notas de revisão | [LEIA-ME_REVISAO_R01.md](LEIA-ME_REVISAO_R01.md) |

### Fabricação na NextPCB

1. Baixe o ZIP de produção indicado acima.
2. Abra a página de pedido da [NextPCB](https://www.nextpcb.com/) e envie os arquivos Gerber.
3. Confira os parâmetros interpretados pelo sistema — dimensões, número de camadas e demais opções — antes de confirmar o pedido.
4. Consulte a [orientação oficial de pedido de PCB da NextPCB](https://support.nextpcb.com/portal/en/kb/articles/how-to-place-a-pcb-order).

> Antes de fabricar, confira a revisão, visualize os Gerbers e confirme as dimensões e o encaixe com o modelo físico específico da sua placa de desenvolvimento.

## Montagem e uso

A lista de materiais, orientação de encaixe, tabela de pinagem e cuidados elétricos estão nas seções técnicas abaixo. Recomenda-se montar e inspecionar a placa sem alimentação; em seguida, encaixar o módulo na orientação descrita e testar as conexões antes de ligar periféricos.

### Verificações antes da fabricação

As notas R01 registram conferências de correspondência esquemático/PCB, ERC simulado, serigrafia, keepout da antena e folgas. Antes de fabricar, confira o modelo exato da DevKitC-1 e rode ERC/DRC no KiCad 10.

## Projeto no GitHub

[Abrir o repositório ESP32_S3_DEVKITC_PROTOBOARD_90](https://github.com/zatelectronic/ESP32_S3_DEVKITC_PROTOBOARD_90) · [Canal YouTube](https://youtube.com/@kennethzat) · [Instagram](https://instagram.com/zatelectronic) · [LinkedIn](https://linkedin.com/in/kennethzat)

<details>
<summary><b>English brief for the NextPCB marketing team</b></summary>

This ZAT ELECTRONIC and NextPCB partner project adapts the 44-pin ESP32-S3-DevKitC-1 for upright breadboard use. The 1×44 right-angle connector exposes the complete edge pinout; the reverse-side guide covers interfaces, boot pins, and PSRAM notes. The PCB includes an antenna keepout and ground zones on both faces. KiCad source, 3D renders, revision notes, and Gerber/drill production files are included. Campaign story: a dense, clearly labeled board from fabrication through assembly and ESP32-S3 demonstrations.

</details>

## Navegação

- [Funcionalidades e dados da placa](#funcionalidades)
- [Pinagem completa](#pinagem-da-barra-j1-vista-de-cima-da-esquerda-para-a-direita)
- [Montagem e cuidados elétricos](#montagem)
- [Lista de materiais](#lista-de-materiais)
- [Esquemático e arquivos](#esquem%C3%A1tico-kicad-10)
- [Galeria de renders](#galeria-de-renders)
- [NextPCB × ZAT ELECTRONIC](#parceria-nextpcb-e-zat-electronic)

---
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

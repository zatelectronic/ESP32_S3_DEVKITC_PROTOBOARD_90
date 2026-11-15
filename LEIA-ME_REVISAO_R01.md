# ESP32_S3_DEVKITC_PROTOBOARD_90 — R01 (2026-11-14)

Primeira revisão, replicada do ESP32_DEVKIT_V1_PROTOBOARD_90 do Kenneth (com todos os ajustes dele).

## Mantido do projeto do Kenneth
- Logos ZAT_Logo: KiCad 22x10, OSHW 11.4x12, ZAT 30x14.5 (mesma posição em relação à borda direita).
- Bandeira do Brasil na frente e no verso + MADE IN BRAZIL nas 2 faces.
- Títulos 1,778 negrito, INSTAGRAM: @ZATELECTRONIC, "Pino Número da barra = Pino Número da DevKit", OPEN SOURCE HARDWARE no verso.
- Textos com iniciais maiúsculas (Terra, Saída 3,3 V · Regulador, Em LOW = Reset…, NÃO Ligue 5 V nos GPIO).
- Sem os rótulos de grupo e sem "< USB" na frente; referência do J1 oculta.
- Zona GND em F.Cu + B.Cu (conexão sólida, folga 0,254, espessura mínima 0,127) e .kicad_pro do Kenneth (ajustes de zona).

## Novo para o S3
- U1 = ZAT_Board_Espressif:ESP32-S3-DevKitC (biblioteca global do Kenneth), J1 = barra 1x44 90°.
- Antena no lado do pino 1 (esquerda), keepout F.Cu + B.Cu sob a antena saliente.
- Pinos 1 e 2 (3V3) ligados por trilha; 4 GND pela zona.
- Verso: 2 tabelas de 18 GPIO + quadro de atenção (PSRAM*, ADC2 × Wi-Fi), tabela de alimentação entre as fileiras.
- Biblioteca global ZAT_Connector: Conn_01x44 + PinHeader_1x44_P2.54mm_Horizontal_EdgeMount (3D = 1x40 + 1x04), só adição, backup `ZAT_Connector.kicad_sym.bak_20261114b`.

## Verificações feitas aqui
| Item | Resultado |
|---|---|
| Esquema × PCB | 0 diferenças (40 redes) |
| ERC simulado / textos do esquema | 0 / 0 |
| Serigrafia frente/verso (inclui textos do footprint da DevKit) | 0 |
| Folga mínima entre redes | 0,30 mm |
| Trilha–borda / pad–borda | 1,76 / 3,19 mm |
| Trilhas no keepout da antena | 0 |
| Courtyards sobrepostos | 0 |

## Antes de fabricar (no KiCad 10)
1. PCB → **B** (preencher zonas) → **Inspect → Design Rules Checker**; ERC no esquemático. Devem dar 0.
2. Conferir a DevKit física: fileiras a 22,86 mm (DevKitC-1 oficial). Clones podem variar.
3. Rodar o Archive 3D Models se quiser os STEP dentro de `packages3D` (como no V1).

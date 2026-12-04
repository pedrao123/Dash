# Dash — Formula CEFAST

Firmware do painel do carro. Lê os dados da ECU (Megasquirt) pelo CAN, mostra no display Victor Vision e acende as shifting lights. Roda num STM32F722RE com FreeRTOS.

```
[ECU Megasquirt] ──CAN 500k──► STM32F722 ──USART3──► Display Victor Vision
                                   │
                                   ├──TIM3/DMA──► WS2812 (heartbeat + shifting lights)
                                   └──USART2────► USB-serial (configuração)
```

## Hardware

| Função | Periférico | Pinos |
|---|---|---|
| CAN (ECU) | CAN1, 500 kbit/s | PA11 RX / PA12 TX |
| Display Victor Vision | USART3, 115200 8N1, DMA | PB10 TX / PB11 RX |
| Porta de configuração | USART2, 115200 8N1, DMA | PA2 TX / PA3 RX |
| LEDs WS2812 | TIM3 CH3, DMA | PB0 |
| Gravação/debug | SWD (ST-Link) | PA13 SWDIO / PA14 SWCLK |

Clock de 128 MHz. Para a porta de configuração, ligar um adaptador USB-serial 3,3 V em PA2/PA3 + GND.

**LEDs:** 7 (LED 0 = heartbeat, LEDs 1–6 = shifting). Para mudar a quantidade, ver [Mudar a quantidade de LEDs](#mudar-a-quantidade-de-leds).

## O que os LEDs indicam

- **Shifting (LEDs 1–6):** acendem conforme o RPM sobe; ao passar do RPM de troca, todos piscam. Os limites podem ser fixos ou por marcha, e as cores são configuráveis. Em neutro, ficam apagados.
- **Heartbeat (LED 0):** pisca em padrão "lub-dub".
  - verde: tudo ok;
  - amarelo: sem RPM novo no CAN (ECU desligada ou cabo solto);
  - vermelho: a task do CAN travou.
- **Logo após ligar:** se o boot anterior terminou num fault, todos os LEDs acendem numa cor por 3 s (vermelho = HardFault, azul = MemManage, verde = BusFault, amarelo = UsageFault, branco = outro).

## Build e gravação

Precisa de `arm-none-eabi-gcc`, `make` e `openocd`.

```sh
make            # compila → build/Dash.elf
make flash      # grava via ST-Link (OpenOCD)
make clean
```

Debug pelo VS Code com a extensão Cortex-Debug (configuração em `.vscode/`). O STM32CubeMX (`Dash.ioc`) só é usado para regenerar o código da HAL quando se muda pino ou periférico; o código do projeto fica nas seções `USER CODE` e em arquivos próprios.

`make flash` não apaga a configuração salva. Um mass erase apaga.

## Configuração

Existem dois níveis:

- **`App/Inc/config.h`:** tudo o que exige recompilar. IDs, bytes e conversões CAN, quantidade de LEDs, e os **valores padrão** de todo o resto.
- **Porta serial (USART2):** muda em tempo real, sem recompilar, e grava na flash. Limites e cores das shifting lights, cores do heartbeat, endereços VP e timeout do display, período do display e watchdogs.

### Usando a porta serial

Abrir um terminal serial (115200 8N1) com **eco local ligado**, porque o firmware não ecoa o que é digitado. Um comando por linha, com maiúsculas ou minúsculas. Toda resposta termina em `OK` ou `ERRO <motivo>`.

| Comando | O que faz |
|---|---|
| `INFO` | versão do firmware e origem da config ativa (`flash` ou `defaults` + motivo) |
| `DUMP` | lista todos os parâmetros com o valor atual |
| `GET <chave>` | mostra um parâmetro |
| `SET <chave> <valor>` | muda um parâmetro **na hora** (só RAM) |
| `SAVE` | grava a config ativa na flash |
| `DEFAULTS` | volta aos valores do `config.h` (só RAM; usar `SAVE` para gravar) |

Exemplo:

```
> SET shift.rpm_shift_by_gear.1 12500
shift.rpm_shift_by_gear.1=12500
OK
> SET shift.colors.0 0,64,0
shift.colors.0=0,64,0
OK
> SAVE
OK
```

Valores: números em decimal ou hexadecimal (`0x0032`), cores no formato `r,g,b` (0–255) e `shift.mode` como `fixed` ou `gear`. O `DUMP` mostra todas as chaves. As principais:

| Chave | Significado |
|---|---|
| `shift.mode` | `fixed` (um limite só) ou `gear` (limite por marcha) |
| `shift.rpm_start` / `shift.rpm_shift` | RPM onde começa a acender / onde pisca (modo fixed) |
| `shift.rpm_start_by_gear.N` / `shift.rpm_shift_by_gear.N` | o mesmo, por marcha (N = 1–6) |
| `shift.colors.N` | cor de cada LED de shifting (0 = o de RPM mais baixo) |
| `shift.flash` / `shift.flash_ticks` | cor e velocidade do pisca |
| `hb_colors.ok` / `.warn` / `.error` | cores do heartbeat |
| `display.vp.rpm` (`gear`, `tps`, `battery`, `ect`) | endereço VP de cada dado no display |
| `display_period_ms` | intervalo de atualização do display |
| `can_stale_ms` | tempo sem RPM até o heartbeat ficar amarelo |

Valores fora da faixa ou incoerentes (ex.: `rpm_shift` menor que `rpm_start`) são recusados com o motivo. Uma mudança feita sem `SAVE` se perde ao desligar.

**Recuperação:** se a config ficar estranha, `DEFAULTS` seguido de `SAVE`. Se a flash tiver uma config inválida ou de outra versão do firmware, o dash sobe com os padrões sozinho, e o `INFO` mostra o motivo.

**Cuidado:** um `SAVE` normal leva menos de 1 ms. Mais ou menos a cada 800 saves, ele precisa apagar um setor da flash, e o dash congela por cerca de 1 s. Por isso, salve com o carro parado.

## Estrutura do código

```
Core/                 gerado pelo CubeMX (main, IRQs, MSP, FreeRTOS config)
  Src/main.c          tasks FreeRTOS (CAN, Display, Heartbeat, Config)
App/                  código da aplicação (Inc/ e Src/)
  can_receiver.c      CAN → snapshot do estado do veículo (Megasquirt broadcast)
  victor_vision.c     protocolo do display (Proculus / UnicView AD)
  shifting_lights.c   lógica das shifting lights
  heartbeat_led.c     LED de status
  uart_transport.c    UART com DMA + idle line, uma instância por porta
  dash_config.c       config em runtime: defaults, validação, carga e gravação
  config_cmd.c        protocolo de texto da porta serial
  config_store.c      log de config na flash (CRC, à prova de queda de energia)
  config_flash.c      acesso à flash (setores 6 e 7)
```

O projeto de tela do display (UnicView AD) não fica neste repositório. Ele precisa usar os mesmos endereços VP que a config (`DUMP` mostra os atuais).

## Tarefas comuns

### Mudar a quantidade de LEDs

No `config.h`: `CFG_LED_TOTAL_COUNT`, `CFG_SHIFT_LED_COUNT` e uma cor por LED em `CFG_SHIFT_COLORS`. Em `dash_config.h`, incrementar `DASH_CONFIG_VERSION`, porque o formato da config gravada muda. A config salva é descartada no primeiro boot, e o dash sobe com os padrões. Antes de gravar o firmware novo, guarde a saída do `DUMP` para refazer os `SET`.

### Adicionar ou mudar um parâmetro configurável

Qualquer mudança em `dash_config_t` exige incrementar `DASH_CONFIG_VERSION`. Para expor o parâmetro na serial, adicionar uma linha na tabela `k_params` em `config_cmd.c`.

## Status

- Implementado e testado no PC: config serial, gravação em flash (com simulação de queda de energia).
- Pendente na bancada: teste de integração CAN real → display + LEDs; config serial e `SAVE` na placa; queda de energia real durante o `SAVE`.
- Planejado: escolher em runtime qual dado vai para cada VP do display (16 slots).

## Documentação

- `CLAUDE.md`: arquitetura, interfaces de cada camada e regras do projeto.
- `dash_firmware_config_serial.md`: decisões da config serial, plano dos slots de display e guia para replicar no PDM.

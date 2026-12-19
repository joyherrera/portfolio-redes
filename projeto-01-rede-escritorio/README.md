# Rede de Pequeno Escritório (Packet Tracer)

## Objetivo
Montar uma rede com 4 PCs e 1 servidor em duas redes diferentes, ligadas por um roteador.

## Topologia
![Topologia](topologia.png)

## Endereçamento
- PCs: 192.168.0.10 a 192.168.0.13, máscara 255.255.255.0, gateway 192.168.0.1
- Servidor: 192.168.1.10, máscara 255.255.255.0, gateway 192.168.1.1
- Roteador: 192.168.0.1 (rede dos PCs) e 192.168.1.1 (rede do servidor)

## Teste realizado
Ping do PC0 para o servidor com sucesso, passando pelo roteador.
![Ping](ping-and-tracert-pc0-servidor.png)

## O que aprendi

Projeto que demonstra, na prática, como duas redes IP distintas se comunicam por meio de um roteador.

Neste projeto montei duas redes locais ligadas por um roteador e entendi, na prática,
como funciona a comunicação entre redes diferentes. Aprendi que dispositivos na mesma
rede (mesmos três primeiros números do IP com máscara /24) conversam direto pelo switch,
mas, para falar com outra rede, o pacote precisa passar pelo gateway, que é o roteador.

Também aprendi a configurar IPs estáticos, a configurar interfaces de roteador pela CLI
(sem esquecer o "no shutdown") e a testar a conectividade com ping e tracert.

Dificuldades e soluções:
- Abri o Terminal em vez do Command Prompt no PC e demorei a perceber a diferença.
  Aprendi que o ping nos PCs é feito pela aba Desktop > Command Prompt.
- Ao configurar o roteador respondi "yes" ao assistente inicial. Resolvi cancelando
  com Ctrl+C e voltando ao prompt normal.
- No modo Simulation apareceu um envelope vermelho com X e achei que era erro.
  Descobri que era tráfego DTP automático do switch e aprendi a usar os filtros
  (ICMP) para acompanhar só o ping.
- Usei o comando "show ip interface brief" para conferir se as interfaces estavam
  up/up com os IPs corretos.

Próximos passos: configurar DHCP e DNS, criar VLANs e documentar um cenário de
troubleshooting.

# Portfólio de Redes

Projetos práticos de redes de computadores feitos no Cisco Packet Tracer,
durante meus estudos no curso técnico em Telecomunicações.

## Projetos
- Projeto 01: Rede de pequeno escritório. Duas redes IP interligadas por um roteador, com testes de conectividade.

# Rede de Pequeno Escritório (Packet Tracer)

## Objetivo
Montar duas redes IP interligadas por um roteador, com 4 PCs em uma rede e 1 servidor na outra, e validar a comunicação entre elas.

## Topologia
![Topologia](projeto-01-rede-escritorio/topologia.png)

## Equipamentos
- 4 PCs
- 1 switch 2960
- 1 roteador 2911
- 1 servidor

## Endereçamento
| Dispositivo | IP | Máscara | Gateway |
|---|---|---|---|
| PC0 | 192.168.0.10 | 255.255.255.0 | 192.168.0.1 |
| PC1 | 192.168.0.11 | 255.255.255.0 | 192.168.0.1 |
| PC2 | 192.168.0.12 | 255.255.255.0 | 192.168.0.1 |
| PC3 | 192.168.0.13 | 255.255.255.0 | 192.168.0.1 |
| Roteador (Gi0/0) | 192.168.0.1 | 255.255.255.0 | - |
| Roteador (Gi0/1) | 192.168.1.1 | 255.255.255.0 | - |
| Servidor | 192.168.1.10 | 255.255.255.0 | 192.168.1.1 |

## Teste realizado
Ping do PC0 para o servidor, passando pelo roteador, com resposta bem-sucedida.

![Ping e tracert](projeto-01-rede-escritorio/ping-and-tracert-pc0-servidor.jpg)


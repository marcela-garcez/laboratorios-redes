# laboratorios-redes

# Rede de pequena empresa com sub-redes e DHCP

## Objetivo
Montar a rede de uma pequena empresa com três setores, cada um em sua
própria sub-rede, com endereçamento automático via DHCP.

## Topologia
![Topologia](rede_empresarial.png)

## Endereçamento IP
| Setor          | Rede            | Máscara         | Gateway       |
|----------------|-----------------|-----------------|---------------|
| Administrativo | 192.168.10.0/24 | 255.255.255.192   | 192.168.10.1  |
| Suporte        | 192.168.20.0/24 | 255.255.255.192   | 192.168.20.1  |
| Visitantes     | 192.168.30.0/24 | 255.255.255.192   | 192.168.30.1  |

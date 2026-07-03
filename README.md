# VPN Site to Site - Basada en Políticas (IPSec IKEv1)

**Autor:** Roger Rodriguez  
**Matrícula:** 20250757  
**Fecha:** Julio 2026  
**Link:** https://youtu.be/yU_HbXVXgz4

---

## Objetivo del laboratorio

Demostrar la implementación de una VPN site to site punto a punto **basada en
políticas**, utilizando **IPSec con IKEv1**, entre dos routers peer (R1 y R2)
separados por un router ISP de tránsito, cifrando únicamente el tráfico
definido por una lista de acceso entre las LAN de ambos extremos, sin que el
proveedor de tránsito (ISP) tenga visibilidad ni rutas hacia las redes
internas.

---

## Objetivo de la configuración

La configuración aplicada en R1 y R2 realiza las siguientes acciones:

1. Establece la Fase 1 (ISAKMP) con cifrado AES 256, hash SHA-256,
   autenticación por llave precompartida y grupo Diffie-Hellman 14
2. Define el Transform-Set de Fase 2 con AES 256 y SHA-256 en modo túnel
3. Identifica el tráfico "interesante" mediante una ACL extendida (101)
4. Aplica un `crypto map` sobre la interfaz WAN física que intercepta y cifra
   solo el tráfico que coincide con la ACL

---

## Parámetros usados

| Parámetro | Valor | Descripción |
|---|---|---|
| `IKE` | `IKEv1` | Protocolo de intercambio de llaves |
| `ENCRYPTION` | `AES 256` | Cifrado de Fase 1 y Fase 2 |
| `HASH` | `SHA-256` | Integridad de Fase 1 |
| `AUTH` | `pre-share` | Autenticación por llave precompartida |
| `GROUP` | `14` | Grupo Diffie-Hellman |
| `LIFETIME` | `86400` | Duración de la SA de Fase 1 (segundos) |
| `TRANSFORM-SET` | `esp-aes 256 esp-sha256-hmac` | Cifrado/hash de Fase 2 |
| `MODE` | `tunnel` | Modo de encapsulación IPSec |
| ACL tráfico interesante | `101` | LAN R1 (10.7.57.32/27) <-> LAN R2 (10.7.57.64/27) |

---

## Requisitos para utilizar la configuración

### Software / Plataforma
- EVE-NG
- Cisco IOS c7206vxr

### Acceso a modo de configuración
```bash
enable
configure terminal
```

---

## Documentación del funcionamiento

### ¿Cómo funciona una VPN basada en políticas?

A diferencia de una VPN basada en enrutamiento (VTI), aquí no existe una
interfaz de túnel dedicada. El router evalúa cada paquete saliente contra una
ACL; si coincide, el `crypto map` lo cifra y lo envía al peer remoto. La
negociación IKE solo se dispara cuando aparece tráfico que cumple la ACL
(tráfico "interesante").

### Flujo de la VPN

```
SIN VPN:
PC1 --ping 10.7.57.65--> R1 --> ISP --> R2   -> timeout (ISP no tiene ruta a la LAN de R2)

CON VPN:
PC1 --ping-->  R1 (ACL 101 coincide) --cifra con crypto map-->
      ESP (10.7.57.1 -> 10.7.57.6) --> ISP (solo transporta ESP) -->
      R2 (descifra) --> PC2   -> respuesta exitosa
```

### Diagrama del túnel

```
PC1                R1                    ISP                    R2               PC2
10.7.57.34    10.7.57.1/10.7.57.33                    10.7.57.6/10.7.57.65    10.7.57.66
   |                |                      |                      |                |
   |--ICMP--------->|                      |                      |                |
   |                |--ESP (cifrado)------>|--ESP (cifrado)------>|                |
   |                |                      |                      |--ICMP--------->|
   |                |<--ESP (cifrado)------|<--ESP (cifrado)------|<---------------|
   |<---------------|                      |                      |                |
```

---

## Documentación de la red

### Topología

```
                          ISP
                    Fa0/0     Fa1/0
                   /                \
              Fa0/0                Fa0/0
               R1                   R2
              Fa1/0                Fa1/0
                |                    |
              SW1                  SW2
                |                    |
               PC1                  PC2
          10.7.57.34            10.7.57.66
```

### Interfaces y direccionamiento

| Dispositivo | Interfaz | IP | Conecta a |
|---|---|---|---|
| R1 | Fa0/0 | 10.7.57.1/30 | ISP Fa0/0 |
| R1 | Fa1/0 | 10.7.57.33/27 | SW1 |
| ISP | Fa0/0 | 10.7.57.2/30 | R1 |
| ISP | Fa1/0 | 10.7.57.5/30 | R2 |
| R2 | Fa0/0 | 10.7.57.6/30 | ISP Fa1/0 |
| R2 | Fa1/0 | 10.7.57.65/27 | SW2 |
| PC1 | eth0 | 10.7.57.34/27 | SW1 |
| PC2 | eth0 | 10.7.57.66/27 | SW2 |

---

## Aplicación de la configuración

```bash
# Clonar el repositorio
git clone https://github.com/tu-usuario/vpn-politicas-ikev1

# Entrar al directorio
cd vpn-politicas-ikev1

# Copiar y pegar R1.txt en la consola de R1
# Copiar y pegar ISP.txt en la consola de ISP
# Copiar y pegar R2.txt en la consola de R2
```

### Resultado esperado
```
R1#show crypto isakmp sa
IPv4 Crypto ISAKMP SA
dst             src             state          conn-id status
10.7.57.6       10.7.57.1       QM_IDLE           1001 ACTIVE

R1#show crypto ipsec sa
#pkts encaps: 14, #pkts decaps: 14
inbound esp sas:  Status: ACTIVE(ACTIVE)
outbound esp sas: Status: ACTIVE(ACTIVE)
```

---

## Contra-medida / consideración de seguridad

### Descripción
La llave precompartida (`Cisco0757`) usada en este laboratorio es solo de
demostración. En un entorno productivo debe reemplazarse por una llave
robusta, rotada periódicamente y nunca versionada en texto plano en un
repositorio público. Además, se recomienda usar certificados digitales
(PKI) en lugar de PSK para autenticación en escenarios reales.

### ¿Por qué es importante?
Una VPN basada en políticas con clave precompartida débil es vulnerable a
ataques de fuerza bruta offline si un atacante logra capturar el intercambio
de Fase 1. El grupo Diffie-Hellman 14 y AES 256 mitigan esto, pero la
fortaleza de la PSK sigue siendo el eslabón más débil.

---

## Diferencia entre VPN basada en políticas y VPN basada en enrutamiento

| Característica | Basada en políticas | Basada en enrutamiento (VTI) |
|---|---|---|
| Definición del tráfico | ACL (crypto map) | Interfaz de túnel (routing) |
| Escalabilidad | Baja, requiere ACL por sitio | Alta, soporta rutas dinámicas |
| Soporta multicast/OSPF sobre el túnel | No | Sí |
| Complejidad de configuración | Menor | Mayor |
| Caso de uso típico | Pocos sitios, tráfico estático | Múltiples sitios, DMVPN |

---

## Capturas de pantalla

| Archivo | Descripción |
|---|---|
|<img width="410" height="324" alt="image" src="https://github.com/user-attachments/assets/feb4c7ba-252f-400e-ab28-1518111faa4d" />| Topología en EVE-NG |



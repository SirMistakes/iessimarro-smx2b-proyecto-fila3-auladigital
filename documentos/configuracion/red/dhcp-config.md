# Configuración de red y servicio DHCP

## 1. VLAN del aula
- Creación/asignación de la VLAN correspondiente al aula digital en el switch y el router para segmentar la red local[cite: 8, 16].
- Asociación de los puertos de red conectados a las rosetas RJ45 del aula a dicha VLAN[cite: 8, 16].

## 2. Activación y configuración del DHCP en el router
- Activación del servidor DHCP en la interfaz asociada a la VLAN del aula[cite: 16].
- Definición del rango de direcciones IP dinámicas: `192.168.1.10` - `192.168.1.50`[cite: 13, 16].
- Configuración de máscara de subred, puerta de enlace predeterminada (IP del router) y servidores DNS.

## 3. Verificación con 3 equipos de prueba
- Conexión de 3 equipos de prueba a la red del aula y comprobación de que reciben IP automáticamente dentro del rango `192.168.1.10` - `192.168.1.50`[cite: 13, 16].
- Comprobación de conectividad local y salida a Internet desde los 3 equipos (según la ficha de actividad del Anexo B)[cite: 8, 16].

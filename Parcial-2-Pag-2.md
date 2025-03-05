# Clase 05/03/2025
***
![image](https://github.com/user-attachments/assets/ed827270-e1f8-48fa-ae18-9ce843573573)

### Diagrama de Arquitectura
* IDS/IPS + Wazuh
* 3 Layer arch(LoadBalancer, front, back, db)
* 1, 2 y 3 nodos

Permite:
* *Monitoring*
* *Logging*
* *Tracing*

EL *Logging* está relacionado con la SIEM, como Wazuh. EL tracing se utiliza para coorelacionar una querie desde el front de tu arquitectura y relacionarlo con una consulta en la DB.

para la actividad: Instalar wazuh e integrar snort3. Crear un .txt con datos de tarjeta de crédito (buscar expresiones regulares CC), realizar el diagrama de arquitectura(investigar eso).

## Hardening de CentOS7 con CIS Benchmark Repaso
Hardenig de mi elección, instalar agente de wazuh y obtener porcentaje

¿Que prácticas de hardening hay?
* Usar llaves
* No usar superusuario
* Desactivar servicios innecesarios
* Descativar puertos abiertos no usados

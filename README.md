# Laboratorio-de-Comandos-Linux

Este repositorio contiene una serie de ejercicios prácticos realizados en **Ubuntu Linux** para dominar la línea de comandos, una habilidad esencial para el análisis en un **SOC (Security Operations Center)**.

## Comandos Explorados
| Comando | Función SOC | Analogía |
| :--- | :--- | :--- |
| `pwd` | Localización de logs | GPS del sistema |
| `ls -la` | Detección de archivos ocultos | Encender la luz en una habitación |
| `grep` | Búsqueda de IPs o errores | El "Google" dentro de los archivos |
| `cat` | Lectura rápida de registros | Abrir un libro para una consulta rápida |

---

## 💻 Ejercicios Prácticos

### 1. Investigación de Identidad y Ubicación
**Objetivo:** Determinar en qué parte del sistema estamos y quién es el usuario actual.
- **Comando:** `pwd` y `whoami`
- **Resultado:** Confirmación de la ruta `/home/kevin<img width="755" height="312" alt="PWD" src="https://github.com/user-attachments/assets/6268b337-733c-4f6e-aa1f-77d6c63b7f0b" />
` y privilegios del usuario.

<img width="755" height="312" alt="PWD" src="https://github.com/user-attachments/assets/c686cdfc-c515-49c1-bd5c-245dd4c31a8d" />


### 2. Filtrado de Logs de Sistema (Uso de Pipes)
**Objetivo:** Buscar intentos de acceso o menciones a la red en los archivos de configuración.
- **Comando:** `ls /etc | grep "network"`
- **Análisis:** Este comando filtra cientos de archivos para mostrarnos solo los relevantes para la conectividad.

<img width="727" height="208" alt="ls_network" src="https://github.com/user-attachments/assets/231a06db-93b9-41cc-95ab-52f5e38e7060" />


### 3. Gestión de Evidencias (Creación y Movimiento)
**Objetivo:** Simular la recolección de un archivo sospechoso para su posterior análisis.
1. `mkdir Evidencias_Mayo`
2. `echo "Posible malware detectado" > alerta.txt`
3. `mv alerta.txt Evidencias_Mayo/`

<img width="907" height="288" alt="mkdir" src="https://github.com/user-attachments/assets/511f95de-0084-4040-8727-20a7ac7ac153" />

---

## 🧠 Conclusión
El dominio de la terminal permite a un analista responder con rapidez ante incidentes, permitiendo automatizar búsquedas y navegar por servidores sin interfaz gráfica.

Varios eventos recientes han permitido realizar este ejercicio en adJ 7.6:

* La publicación de DeepSeek-V3 en Enero de 2025 como módelo de fuentes abiertas con posibilidad de presentar su línea de "pensamiento" con DeepSeek-R1. Así como la simplificación de esos modelos y su aplicación con otros por partes de varios usuarios de https://huggingface.co/
* El porte de la herramienta llama.cpp a OpenBSD-current (que será 7.7) en Enero de 2025, con posibilidad de operar sólo con CPU o con GPU de tarjetas graficadoras que usen por ejemplo amdgpu o inteldrm

Retroportamos el porte de llama.cpp a adJ 7.6 y notamos que opera correctamente, tuvimos un problema compilando en una máquina con amdgpu, pero usando el paquete compilado en otra puedo correrse bien.


Tras instalar el paquete llama.cpp lo que hicimos fue descargar diversos modelos de huggingface en formato GGUF (que es el soportado por llama.cpp aunque el paquete incluye herramientas para convertir de otros formatos a GGUF) e iniciar cada uno con:

```sh
doas llama-server --host 192.168.1.47 --model bartowski/DeepSeek-R1-Distill-Llama-8B-F16.gguf
```
Cambiando 192.168.1.47 por la IP del computador y `bartowski/DeepSeek-R1-Distill-Llama-8B-F16.gguf` por el modelo que probamos.
Después abrimos la interfaz web que queda en http://192.168.1.47/ la cual configuramos para presentar la velocidad e iniciamos una conversación así:

1. Darle un nombre para facilitarme referenciar
2. Preguntar "¿Hablas español?"
3. Preguntar "¿Qué conoces de la historia del español?"


| Modelo .gguf | Tamaño del modelo | Mínima configuración | Memoria que usa | Velocidad | Dominio del español | Precisión en la historia |
|---|---|---|---|---|---|---|
| unsloth/DeepSeek-R1-Distill-Qwen-1.5B-Q2_K | 752MB | Intel . 16GB en RAM | | | Mal | Muy mal |
| unsloth/DeepSeek-R1-Distill-Qwen-1.5B-Q2_K_L | 807MB | Intel . 16GB en RAM | | | Mal | Muy mal |
| unsloth/DeepSeek-R1-Distill-Qwen-1.5B-Q3_K_M | 924MB | Intel . 16GB en RAM | | | Pobre | Muy mal |
| unsloth/DeepSeek-R1-Distill-Qwen-1.5B-Q3_K_M | 924MB | Intel . 16GB en RAM | | | Pobre | Muy mal |
| bartowski/DeepSeek-R1-Distill-Qwen-1.5B-Q4_K_M | 1.1GB | AMD Ryzen 7 5700G with Radeon Graphics "ATI Cezanne", 64GB en RAM | | | Pobre | Mal |
| bartowski/DeepSeek-R1-Distill-Qwen-1.5B-Q5_K_M | 1.3GB | AMD Ryzen 7 5700G with Radeon Graphics "ATI Cezanne", 64GB en RAM | | | Aceptable | Mal |
| bartowski/DeepSeek-R1-Distill-Qwen-1.5B-Q8_0 | 1.9GB | AMD Ryzen 7 5700G with Radeon Graphics "ATI Cezanne", 64GB en RAM | | | Aceptable | Pobre |
| bartowski/DeepSeek-R1-Distill-Qwen-7B-Q2_K | 3GB | AMD Ryzen 7 5700G with Radeon Graphics "ATI Cezanne", 64GB en RAM | | | Aceptable | Pobre |
| bartowski/DeepSeek-R1-Distill-Qwen-7B-Q8_0 | 8GB | AMD Ryzen 7 5700G with Radeon Graphics "ATI Cezanne", 64GB en RAM | | | Aceptable | Aceptable |
| bartowski/DeepSeek-R1-Distill-Qwen-7B-f32 | 30.4GB | Bloqueó al anterior | |  |  |  |
| unsloth/DeepSeek-R1-Distill-Llama-8B-Q6_K | 6.6GB | AMD Ryzen 7 5700G with Radeon Graphics "ATI Cezanne", 64GB en RAM | 8.5GB | | Bien | Aceptable |
| unsloth/DeepSeek-R1-Distill-Llama-8B-Q8_0 | 8.54GB |AMD Ryzen 7 5700G with Radeon Graphics "ATI Cezanne", 64GB en RAM |  | |  | |  
| unsloth/DeepSeek-R1-Distill-Llama-8B-f16 | 16.1GB | AMD Ryzen 7 5700G with Radeon Graphics "ATI Cezanne", 64GB en RAM | 23GB | 2.3t/s | Muy Bien | Muy Bien |
| deepseek-ai/DeepSeek-V3 | >1TB | Granja con NVIDIA H800 y más de 1T en RAM usable gratuitamente  desde https://chat.deepseek.com/  | ? | rapidisimo | Excelente | Excelente |


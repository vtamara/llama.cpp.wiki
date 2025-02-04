Varios eventos recientes han permitido realizar este ejercicio en adJ 7.6:

* La publicación de DeepSeek-V3 en Enero de 2025 como módelo de fuentes abiertas con posibilidad de presentar su línea de "pensamiento"
* El porte de la herramienta llama.cpp a OpenBSD-current (que será 7.7) en Enero de 2025, con posibilidad de operar sólo con CPU o con GPU de tarjetas graficadoras que usen por ejemplo amdgpu o inteldrm

Retroportamos el porte de llama.cpp a adJ 7.6 y notamos que opera correctamente, tuvimos un problema compilando en una máquina con amdgpu, pero usando el paquete compilado en otra puedo correrse bien.


Lo que hicimos fue:
1. Darle un nombre
2. Preguntar "¿Hablas español?"
3. Preguntar "¿Qué conoces de la historia del español?"



| Modelo | Tamaño del modelo | Mínima configuración donde lo vimos | Memoria que usa | Dominio del español | Precisión en la historia del español |
|---|---|---|---|---|---|
| bartowski/DeepSeek-R1-Distill-Llama-8B-Q6_K.gguf | 6.6G | AMD Ryzen 7 5700G with Radeon Graphics "ATI Cezanne", 64GB en RAM | 8.5GB | Bien | Regular |
| bartowski/DeepSeek-R1-Distill-Llama-8B-f16.gguf | 16.1G | AMD Ryzen 7 5700G with Radeon Graphics "ATI Cezanne", 64GB en RAM | 8.5GB | Bien | Regular |
| bartowski/DeepSeek-R1-Distill-Qwen-7B-f32.gguf | 30.4G | Bloqueó al anterior  |  |  |  |



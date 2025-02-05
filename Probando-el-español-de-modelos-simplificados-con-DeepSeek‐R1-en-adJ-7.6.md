Varios eventos recientes han permitido realizar este ejercicio en adJ 7.6:

* La publicación de DeepSeek-V3 en Enero de 2025 como módelo de fuentes abiertas con posibilidad de presentar su línea de "pensamiento" con DeepSeek-R1. Así como la simplificación de esos modelos y su aplicación con otros por partes de varios usuarios de https://huggingface.co/
* El porte de la herramienta llama.cpp a OpenBSD-current (que será 7.7) en Enero de 2025, con posibilidad de operar sólo con CPU o con GPU de tarjetas graficadoras que usen por ejemplo amdgpu o inteldrm

Retroportamos el porte de llama.cpp a adJ 7.6 y notamos que opera correctamente, tuvimos un problema compilando en una máquina con amdgpu, pero usando el paquete compilado en otra puedo correrse bien.


Tras instalar el paquete llama.cpp lo que hicimos fue descargar diversos modelos de huggingface en formato GGUF (que es el soportado por llama.cpp aunque el paquete incluye herramientas para convertir de otros formatos a GGUF) e iniciar cada uno con:

```sh
doas llama-server --host 192.168.1.47 --model bartowski/DeepSeek-R1-Distill-Llama-8B-F16.gguf
```
Cambiando 192.168.1.47 por la IP del computador y `bartowski/DeepSeek-R1-Distill-Llama-8B-F16.gguf` por el modelo que probamos.
Después abrimos la interfaz web que queda en http://192.168.1.47/ la cual configuramos para presentar la velocidad y temperatura en 0.4 para que no alucine tanto e iniciamos una conversación así:

1. Darle un nombre para referenciar el modelo con 'Te llamarás "n-L-8B-Q8_0"' y detener línea de pensamiento porque suele confundir a modelos pequeños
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
| unsloth/DeepSeek-R1-Distill-Llama-8B-Q8_0 | 8.54GB |AMD Ryzen 7 5700G with Radeon Graphics "ATI Cezanne", 64GB en RAM | 30GB | 4.2t/s | Muy bien | Bien |  
| unsloth/DeepSeek-R1-Distill-Llama-8B-f16 | 16.1GB | AMD Ryzen 7 5700G with Radeon Graphics "ATI Cezanne", 64GB en RAM | 23GB | 2.3t/s | Muy Bien | Muy Bien |
| deepseek-ai/DeepSeek-V3 | >1TB | Granja con NVIDIA H800 y más de 1T en RAM usable gratuitamente  desde https://chat.deepseek.com/  | ? | rapidisimo | Excelente | Excelente |



# Ejemplo de las respuestas:

## deepseek-ai/DeepSeek-V3:

¿Hablas español?
> ¡Sí, hablo español! 🌟 ¿Prefieres que continuemos la conversación en español? Estoy aquí para ayudarte en lo que necesites. ¿En qué puedo asistirte hoy? 😊

¿Qué conoces de la historia del español?
> ¡Claro que sí! La historia del español es fascinante y llena de transformaciones. Aquí tienes un resumen conciso y estructurado:

  ---

  ### Orígenes: Del latín al castellano medieval
  1. Raíces latinas: El español es una lengua romance, derivada del latín vulgar (hablado por soldados y colonos romanos) tras la conquista 
  de la Península Ibérica por Roma (siglo III a.C. – V d.C.).  
  2. Influencias prerromanas: Palabras de lenguas como el ibérico, céltico o vasco (ej: *perro*, *izquierda*).  
  3. Invasiones germánicas (siglo V): Los visigodos aportaron términos como *guerra* o *yelmo*.  
  4. Al-Ándalus (711-1492): La conquista musulmana introdujo miles de palabras árabes, como *aceite*, *azúcar*, *alcalde* o *ojalá* (¡"si Alá quiere"!).  

  ---

### Nacimiento del castellano
1. Reconquista y variedades: En el norte, el latín evolucionó a dialectos como el castellano, leonés o aragonés. El castellano se impuso como lengua de poder desde el Reino de Castilla.  
2. Primeros textos:  
   - Glosas Emilianenses (siglo X-XI): Anotaciones en romance junto a un texto en latín (consideradas el "primer balbuceo" del español).  
   - Cantar de Mio Cid (siglo XII): Primera gran obra épica en castellano medieval.  

---

### Unificación y expansión
1. Alfonso X "el Sabio" (siglo XIII): Estándarizó el castellano para usarlo en documentos oficiales, ciencia y literatura.  
2. 1492, un año clave:  
   - Gramática de Nebrija: Primera gramática de una lengua europea moderna, escrita por Antonio de Nebrija.  
   - Llegada a América: El español se mezcló con lenguas indígenas (náhuatl, quechua, taíno), dando palabras como *chocolate*, *tomate* o *huracán*.  

---

### Del Siglo de Oro al español global
1. Siglo de Oro (XVI-XVII): Autores como Cervantes, Lope de Vega o Quevedo consolidaron el español como lengua literaria.  
2. Influencias posteriores: Préstamos del francés (*hotel*), italiano (*soneto*) e inglés moderno (*software*).  
3. Hoy:  
   - Más de 500 millones de hablantes: Segunda lengua materna más hablada del mundo.  
   - Variantes dialectales: Español de España, México, Argentina, Caribe, etc., con diferencias en pronunciación, vocabulario y gramática.  

---

¿Te interesa algún periodo o aspecto en particular? 😊🌍

## unsloth/DeepSeek-R1-Distill-Llama-8B-Q8_0  con temperatura 0

¿Hablas español?
> ¡Claro que sí! Hablo español. ¿En qué puedo ayudarte?

¿Qué conoces de la historia del español?
> ¡Sé que la historia del español es muy interesante y variada! El español es una lengua que tiene su origen en la península ibérica y que, a lo largo de los siglos, ha experimentado cambios y evoluciones que la han convertido en una lengua internacional.

La lengua española surgió como evolución del latín, que fue hablada en la península ibérica durante la época romana. Durante el Medioevo, el español evolucionó y se influenció también con las lenguas árabes, especialmente después del período conocido como la Edad de las Grandes Invasiones, cuando los árabes conquistaron la península ibérica.

En el siglo XIII, Alfonso X de León y Castilla promovió la creación del "Alfabeto castellano", que fue un intento de unificar las normas gramaticales del español. Posteriormente, durante el siglo XV, con la unificación de los reinos de España bajo la Corona de Castilla y Aragón, el español se consolidó como lengua oficial del Imperio español, extendiéndose por América del Norte, Central y Sud, y las Islas Filipinas.

El español también tuvo una gran influencia en otras lenguas y culturas, y ha contribuido a la formación de muchas de las lenguas modernas de América y de otros países. Además, el español ha sido la lengua literaria de algunos de los más grandes escritores de la historia, como Cervantes, Quevedo, Garcilaso de la Vega y Miguel de Cervantes.

Durante el siglo XVI y XVII, el español alcanzó su apogeo en lo que se conoce como la Edad de Oro de la lengua española, con un gran desarrollo de la literatura, la filosofía y las ciencias.

¿Te gustaría saber más sobre algún aspecto específico de la historia del español?
---
short_title: Mi tesis sobre los LLM
description: Una tesis personal sobre los grandes modelos de lenguaje.
date: 2026-11-14
thumbnail: assets/images/thumbnails/the-8-levels-of-ai-development.png
toc_depth: 3
---

# Mi tesis sobre los LLM

<!-- Introducción pendiente de añadir. -->

## 1. Contexto y fundamentos

### 1.1 Modelado del lenguaje

Un **LLM** (*large language model*, o gran modelo de lenguaje) es un modelo de lenguaje entrenado a gran escala para procesar y generar texto.

Si tuviese que explicar qué es un modelo de lenguaje en una sola frase, diría que **define una distribución de probabilidad sobre secuencias de tokens o palabras que permite estimar la probabilidad del siguiente token a partir de los anteriores**.

La idea fundamental es que un modelo de lenguaje puede asignar probabilidades diferentes a distintas secuencias: una frase que sigue patrones habituales del lenguaje puede resultar más probable que otra con un orden extraño o un significado poco habitual. Por ejemplo, imaginemos estas probabilidades:

| Secuencia | Probabilidad | Qué ilustra |
| --- | ---: | --- |
| *El ratón se comió el queso* | 0,02 | Una secuencia gramatical y con un significado habitual. |
| *El el ratón se comió queso* | 0,0001 | Una secuencia con un orden gramatical poco habitual. |
| *El queso se comió el ratón* | 0,001 | Una secuencia gramatical, pero con un significado poco habitual. |

Estas probabilidades son ilustrativas: los valores concretos dependen del modelo y de cómo represente las secuencias.

Pero hay una distinción importante: **que una respuesta sea probable no significa necesariamente que sea verdadera**. El modelo estima qué secuencias encajan con el contexto; esa probabilidad, por sí sola, no garantiza que la información sea correcta.

Muchos de los LLM que usamos hoy son **modelos de lenguaje autorregresivos** (*autoregressive language models*, o AR). Su idea clave es descomponer la probabilidad de una secuencia en las probabilidades de sus tokens, uno a uno y teniendo en cuenta los anteriores:

$$
P(x_1, \ldots, x_L) = P(x_1)\,P(x_2 \mid x_1)\,P(x_3 \mid x_1, x_2)\,\cdots = \prod_{i=1}^{L} P(x_i \mid x_1, \ldots, x_{i-1})
$$

Aquí, cada $x_i$ representa un token. La ecuación multiplica la probabilidad del primero por la del segundo dado el primero, por la del tercero dados los dos anteriores, y así sucesivamente hasta completar la secuencia.

Esta descomposición es la **regla de la cadena de la probabilidad**: es una igualdad exacta, no una aproximación. La idea de un modelo autorregresivo es aprender a estimar la probabilidad del siguiente token a partir del contexto anterior; repitiendo el proceso, puede generar una secuencia completa.

### 1.2 El proceso de predecir el siguiente token

Veamos el proceso a alto nivel con un ejemplo: **«Mi mascota es un»**. El objetivo es predecir el siguiente token que continúa la secuencia.

--8<-- "assets/decks/next-token-prediction.html:diagram"

1. **Entrada:** Partimos del texto «Mi mascota es un» y buscamos qué token puede venir después.
2. **Tokenización:** El tokenizador divide el texto en tokens y asigna a cada uno su ID según el vocabulario del modelo, siguiendo la misma correspondencia utilizada durante su entrenamiento. Una palabra que no aparece como token completo puede dividirse en fragmentos conocidos.
3. **Embeddings:** Los IDs se convierten en vectores que representan los tokens y sirven de entrada al modelo.
4. **Procesamiento:** El *transformer* procesa esos vectores teniendo en cuenta el contexto y genera representaciones contextualizadas. Una proyección de salida produce una puntuación (*logit*) para cada posible siguiente token.
5. **Probabilidades:** La función *softmax* transforma esos logits en una distribución de probabilidades sobre los posibles siguientes tokens.
6. **Selección:** Mediante una estrategia de selección o *sampling*, se elige un token, por ejemplo, uno que complete «Mi mascota es un perro».

El token elegido se añade a la secuencia y el proceso se repite para generar el siguiente, tantas veces como sea necesario hasta que se detenga la generación. Un token no siempre equivale a una palabra completa.

**Recursos**

- [Transformer Neural Networks, ChatGPT's Foundation, Clearly Explained — StatQuest](https://www.youtube.com/watch?v=zxQyTK8quyY)

### 1.3 Fases de entrenamiento e inferencia

Antes de poder responder a nuestras preguntas, un modelo pasa por distintas etapas de entrenamiento. Una vez entrenado, lo utilizamos mediante la **inferencia**. A alto nivel, podemos distinguir estas fases:

**Entrenamiento**

1. **Preentrenamiento:** El modelo aprende patrones del lenguaje a partir de grandes cantidades de datos, por ejemplo, entrenándose para predecir el siguiente token.
2. **Ajuste fino** (*fine-tuning*): El modelo continúa entrenándose con datos más específicos para adaptar su comportamiento, por ejemplo, a seguir instrucciones o mantener conversaciones.
3. **Aprendizaje por refuerzo con feedback humano** (*reinforcement learning from human feedback* o RLHF): De forma opcional, se utilizan preferencias humanas para orientar el comportamiento del modelo hacia respuestas consideradas más útiles o adecuadas.

**Inferencia**

4. **Generación de respuestas:** Una vez entrenado, el modelo recibe una entrada y utiliza sus parámetros para predecir y generar tokens, como vimos en el apartado anterior. En este proceso los parámetros del modelo normalmente no se modifican.

## 2. Tipologías de modelos

### 2.1 Según su arquitectura

Antes de 2017, muchas de las arquitecturas dominantes para generar y traducir texto se apoyaban en **redes recurrentes**, como las LSTM y las GRU. Procesaban la secuencia paso a paso, lo que limitaba la paralelización y podía dificultar conservar información relevante a lo largo de textos extensos. Ya se habían propuesto mecanismos de [atención para acceder a distintas partes de la entrada](https://arxiv.org/abs/1409.0473), en lugar de depender únicamente de un resumen de tamaño fijo.

Un cambio decisivo llegó en 2017 con [*Attention is all you need*](https://proceedings.neurips.cc/paper_files/paper/2017/hash/3f5ee243547dee91fbd053c1c4a845aa-Abstract.html), el artículo que presentó el **Transformer**. Su propuesta permitía relacionar directamente los tokens mediante atención, sin recurrencia ni convoluciones, y procesar las posiciones de una secuencia en paralelo dentro de cada capa. Esto facilita especialmente el entrenamiento; durante la generación autorregresiva, los nuevos tokens siguen produciéndose sucesivamente.

Así, las representaciones podían incorporar información contextual y relaciones entre elementos alejados del texto, con una arquitectura mucho más paralelizable. Qué contexto puede utilizar cada token depende del tipo de atención y de las restricciones de la arquitectura.

??? info "¿Por qué importa el orden?"

    «El coche adelantó al camión» y «El camión adelantó al coche» tienen las mismas palabras. Sin embargo, basta con cambiar dos de sitio para que se inviertan los papeles. Si «coche» corresponde al mismo token en ambas frases, su *embedding* inicial es idéntico.

    Imaginemos que cada palabra ocupa un token. Podemos decir que «coche» ocupa la segunda posición en una frase y la quinta en la otra. Esa es su **posición absoluta**. También podemos tomar «adelantó» como referencia. En la primera frase, «coche» aparece un puesto antes del verbo y en la segunda, dos después. Esa es su **posición relativa**.

Las tres familias de Transformers se diferencian por **el contexto que puede consultar cada token** y por **cómo se utilizan las representaciones que obtiene el modelo**.

En el diagrama usamos la misma entrada para clasificar, traducir y continuar un texto. Son tres ejemplos de uso. Un modelo **decoder-only**, por ejemplo, también puede traducir si ha aprendido a hacerlo.

--8<-- "assets/decks/transformer-architectures.es.html:diagram"

#### 2.1.1 Encoder Only

Un **encoder** transforma la entrada en una representación numérica útil para tareas como la clasificación, el reconocimiento de entidades o la búsqueda semántica. Esta función ya existía en arquitecturas anteriores al Transformer, incluidas las recurrentes. En los encoders de tipo Transformer que estamos viendo, el resultado es **un vector por token** que lo representa según su contexto. A ese vector lo llamamos *embedding contextual*.

Un modelo **encoder-only** utiliza el bloque codificador del Transformer como base, sin incorporar un bloque decodificador. Puede añadir una salida específica para cada tarea. En los encoders bidireccionales, cada token puede atender tanto al contexto anterior como al posterior.

--8<-- "assets/html/transformer-context.html:diagram"
--8<-- "assets/html/transformer-context.html:encoder"

Podemos imaginarlo como la parte que «lee» la frase y representa cada elemento dentro de su contexto. Por ejemplo, «banco» puede tener vectores distintos en «Me senté en el banco» y «Pedí un préstamo al banco», aunque la palabra se escriba exactamente igual.

Esto permite comparar representaciones por **características aprendidas relacionadas con el significado y el contexto**, más allá de contar letras o comparar cómo se escriben las palabras. La función del encoder es transformar la entrada en información útil para la tarea que viene después.

En 2018, Google presentó [*BERT: Pre-training of deep bidirectional transformers for language understanding*](https://research.google/pubs/bert-pre-training-of-deep-bidirectional-transformers-for-language-understanding/), un punto de inflexión para los modelos basados en encoders. Su preentrenamiento permitía aprender representaciones bidireccionales: cada token podía utilizar información tanto de lo que aparecía antes como de lo que aparecía después.

??? info "¿De dónde sale «Toy Story»?"

    Al procesar «Hasta el infinito y», la **atención bidireccional** permite que la representación de «infinito» incorpore información tanto de «Hasta el» como de la «y» que viene después. Al terminar, tenemos un vector por token.

    En BERT, por ejemplo, se añade un token especial al principio de la entrada, `[CLS]`. Como también puede atender a toda la frase, podemos usar su vector final para clasificarla. Una **capa de clasificación** entrenada con frases y sus películas correspondientes asigna una puntuación a cada título del catálogo. En nuestro ejemplo, «Toy Story» obtiene la más alta.

#### 2.1.2 Decoder Only

Un **decoder** genera una secuencia de salida paso a paso. En el Transformer original, por ejemplo, el decoder generaba la traducción de una frase a partir de la representación que le proporcionaba el encoder y de lo que ya había traducido.

Un modelo **decoder-only** utiliza como base el bloque decodificador del Transformer, sin incorporar un encoder ni la capa de atención que conectaba ambos bloques. Utiliza **atención causal**, lo que significa que cada token puede atender a sí mismo y a los anteriores, pero no a los que vienen después.

--8<-- "assets/html/transformer-context.html:decoder"

??? info "¿Por qué ocultar lo que viene después?"

    Imaginemos que entrenamos al modelo con «Hasta el infinito y más allá» y que cada palabra ocupa un token. Desde la posición de «infinito» queremos que prediga «y». Desde la de «y», que prediga «más». Si cada posición pudiera mirar a su derecha, tendría la respuesta delante.

    La **máscara causal** permite que cada posición consulte solo su propio token y los anteriores. Como durante el entrenamiento ya tenemos la frase completa, podemos calcular ambas predicciones en paralelo. Al generar la continuación de «Hasta el infinito y», el modelo también puede procesar la entrada en paralelo. A partir de ahí, necesita generar «más» antes de usarlo como contexto para predecir «allá».

Podemos imaginarlo como la parte que «escribe» la continuación de una frase. Volvamos al ejemplo de «banco». Si escribimos «Me senté en el banco para…», una continuación podría ser «descansar un rato». Si escribimos «Pedí un préstamo al banco para…», podría ser «comprar una casa». Aunque las dos frases terminan en «banco para», lo que hemos escrito antes influye en cómo continúa cada una.

En cada paso, el modelo calcula **la probabilidad de cada token del vocabulario** como posible continuación. El token elegido se añade al texto y pasa a formar parte del contexto para predecir el siguiente. A esta forma de generar texto la llamamos **generación autorregresiva**.

En 2018, OpenAI presentó el primer **GPT** en [*Improving Language Understanding by Generative Pre-Training*](https://cdn.openai.com/research-covers/language-unsupervised/language_understanding_paper.pdf). Durante el preentrenamiento, el modelo aprendía a predecir el siguiente token a partir de los anteriores. Después, se podía adaptar a tareas como clasificar textos o responder preguntas.

#### 2.1.3 Encoder-Decoder

Un modelo **encoder-decoder** combina los dos bloques que acabamos de ver. El encoder «lee» la frase completa y genera una representación de cada token según su contexto. El decoder «escribe» la respuesta token a token a partir de esas representaciones y de lo que ya ha escrito.

Al traducir al inglés «El banco estaba recién pintado» y «El banco me concedió un préstamo», ambas frases pueden empezar por «The». La diferencia aparece justo después. En la primera, «banco» se traduce como «bench» y en la segunda, como «bank».

Mediante la **atención cruzada**, el decoder puede consultar en cada paso las representaciones que ha generado el encoder y dar más peso a unas que a otras. En nuestro ejemplo, aunque el decoder solo haya escrito «The», ya tiene acceso a la información que aportan «recién pintado» o «me concedió un préstamo».

La **atención causal** se aplica a la traducción que el decoder está escribiendo. Así que, para generar el siguiente token, puede utilizar tanto lo que lleva traducido como **la frase original completa**, incluidas las partes que todavía no ha traducido.

--8<-- "assets/html/transformer-context.html:pair"

??? info "¿Qué le pasa el encoder al decoder?"

    Imaginemos que estamos traduciendo una frase al inglés y tenemos el original a la vista. Aunque solo hayamos escrito «The», podemos leer hasta el final de la frase en español antes de decidir cómo traducir «banco». Si vemos «recién pintado», probablemente escribamos «bench». Si leemos «me concedió un préstamo», elegiremos «bank».

    En el modelo, lo que queda a la vista del decoder son los **vectores que ha generado el encoder**, uno por cada token de la entrada. La **atención cruzada** le permite consultarlos cada vez que genera un token. Es como volver la vista al original al escribir cada palabra de la traducción, fijándonos cada vez en la parte que más nos ayuda a continuar.

Un ejemplo de esta arquitectura es **T5** (*Text-to-Text Transfer Transformer*), que Google presentó en [*Exploring the Limits of Transfer Learning with a Unified Text-to-Text Transformer*](https://jmlr.org/papers/v21/20-074.html). La idea era plantear distintas tareas de la misma forma. Al traducir, la entrada es una frase y la salida es su traducción. Al resumir, la entrada es un texto y la salida es su resumen. Incluso al clasificar una reseña, la salida puede ser una palabra como «positiva» o «negativa».

**Recursos**

- [Encoder-Only vs Decoder-Only vs Encoder-Decoder Transformers](https://www.youtube.com/watch?v=YlZtPdrtJL4)
- [Stanford CS25 — Hyung Won Chung of OpenAI](https://www.youtube.com/watch?v=orDKvo8h71o&t=918s) (desde el minuto 15:18)

### 2.2 Según sus parámetros

Los **parámetros** son los valores numéricos que se ajustan durante el entrenamiento, como los pesos de una red neuronal. Dos modelos con un número parecido de parámetros pueden utilizar cantidades muy distintas para procesar cada token.

Dos modelos de la [familia Qwen3](https://qwenlm.github.io/blog/qwen3/) ilustran esta diferencia. [Qwen3-32B](https://huggingface.co/Qwen/Qwen3-32B) es un **modelo denso** y utiliza prácticamente sus 32.800 millones de parámetros por token. [Qwen3-30B-A3B](https://huggingface.co/Qwen/Qwen3-30B-A3B) utiliza una **mezcla de expertos** (*Mixture of Experts* o MoE). De sus 30.500 millones de parámetros, solo activa **3.300 millones por token**.

--8<-- "assets/html/dense-moe.html:diagram"

#### 2.2.1 Modelo denso

En un **modelo denso** (*dense model*), todos los tokens pasan por la misma red de propagación hacia delante (*feed-forward network* o FFN) dentro de cada capa. Esta red utiliza los mismos parámetros para transformar el vector de cada token por separado.

En el [Transformer original](https://arxiv.org/pdf/1706.03762#page=5), la FFN recibe los vectores después de la autoatención. Para entonces, cada vector ya recoge información de otros tokens de la secuencia.

En «Me senté en el banco», el vector de «banco» ya puede incorporar información de «me senté» cuando llega a la FFN. En «Pedí un préstamo al banco», puede incorporar información de «préstamo». Así que **la misma red puede producir resultados distintos** según el contexto en el que aparezca la palabra.

??? info "¿Qué significa que todos los tokens pasen por la misma red?"

    Imaginemos que en «El gato come» cada palabra ocupa un token. En la primera capa, la FFN recibe tres vectores y aplica a cada uno las mismas operaciones con los mismos pesos. Podemos hacer los tres cálculos en paralelo porque, en este paso, para transformar el vector de «gato» ya tenemos toda la información que necesitamos en ese vector.

    Al pasar a la segunda capa, los tres tokens vuelven a compartir una FFN, pero esta vez con otros pesos. Cada capa tiene su propia red y, dentro de esa capa, todos los tokens la utilizan.

Un ejemplo es [*Mistral 7B*](https://arxiv.org/abs/2310.06825), presentado en 2023. Es un modelo **decoder-only** y, a la vez, **denso**. Tiene 32 capas y cada token pasa por las 32 FFN. Si aumentamos el tamaño de esas redes, también aumenta el número de operaciones que tenemos que hacer para procesar cada token.

**Recursos**

- [How Might LLMs Store Facts? — 3Blue1Brown](https://www.youtube.com/watch?v=9-Jl0dxWQs8)

#### 2.2.2 Mixture of Experts (MoE)

En una capa de **mezcla de expertos** (*Mixture of Experts* o MoE) tenemos varias FFN, cada una con sus propios parámetros. A cada una de estas redes la llamamos *experto*. Otra red más pequeña, el *router*, recibe el vector de cada token y calcula una puntuación para cada experto.

En el diagrama, el *router* elige a los dos expertos con mayor puntuación (*top-2*). Ambos reciben el mismo vector y lo transforman por separado. La capa combina los dos resultados mediante una **suma ponderada**. Cuanto mayor sea el peso que el *router* asigne a un experto, más contribuirá su resultado a la salida.

En «El gato come», por ejemplo, el *router* de la primera capa podría elegir a los expertos 2 y 6 para procesar «gato». A la siguiente capa llega un vector distinto y **su propio router vuelve a elegir**. Incluso si volviese a elegir al experto 2, sería otra red, con otros parámetros.

??? info "¿En qué se especializa cada experto?"

    Es fácil imaginar un experto en matemáticas, otro en programación y otro en medicina. En modelos como Mixtral, los expertos y los *routers* se entrenan juntos. Al comparar la predicción del modelo con el token que debía predecir, el error se propaga hacia atrás y permite ajustar tanto los *routers* como los expertos que intervinieron en esa predicción.

    La especialización puede surgir durante el entrenamiento. Al analizar qué expertos procesaban textos en inglés, expresiones matemáticas y código Python, los [autores de Mixtral](https://arxiv.org/pdf/2401.04088#page=7) observaron patrones más relacionados con la sintaxis que con la temática del texto.

[*Mixtral 8×7B*](https://mistral.ai/news/mixtral-of-experts/) tiene 32 capas, como Mistral 7B, pero con ocho expertos por capa. En total son **256 redes de expertos** y cada token pasa por 64 de ellas, dos por capa. Así, de los 46.700 millones de parámetros del modelo, se utilizan unos 12.900 millones por token.

**Recursos**

- [Mixture of Experts (MoE), Visually Explained](https://www.youtube.com/watch?v=0QQlYR1r6pQ)

### 2.3 Según las modalidades de procesamiento

El texto, las imágenes, el audio y el vídeo son distintas **modalidades** de información. Un **modelo multimodal** puede combinar dos o más de ellas en un mismo *prompt*.

Imaginemos que tenemos una foto de un gato comiendo pescado. Para que un **modelo de solo texto** pueda responder a «¿Qué come el gato?», tendremos que describirle la escena. A un modelo multimodal con capacidad de visión podemos pasarle la foto junto con la pregunta.

--8<-- "assets/html/text-multimodal.html:diagram"

#### 2.3.1 Codificación de las modalidades

Al igual que una frase, una imagen puede representarse como una **secuencia de vectores**. Lo que cambia según la modalidad es cómo dividimos la entrada y qué información recoge cada vector.

| Modalidad | Ejemplos de unidades de procesamiento |
|---|---|
| Texto | Tokens |
| Imagen | Parches de píxeles (*patches*) |
| Audio | Segmentos de la señal de audio |
| Vídeo | Fotogramas o bloques espaciotemporales (*tubelets*) |

Si dividimos la foto del gato en una cuadrícula de 14 × 14, obtenemos 196 parches. El *encoder* visual puede convertir cada parche en un vector e incorporar información sobre su posición en la imagen. Mediante la atención, puede relacionar, por ejemplo, los parches donde aparece la boca del gato con los que contienen el pescado.

De forma similar, un *encoder* de audio puede generar una secuencia de vectores que sigue el orden temporal de la grabación.

#### 2.3.2 Espacio vectorial compartido

Si la foto del gato mide 224 × 224 píxeles, cada uno de los 196 parches contiene 16 × 16 píxeles. Con tres valores por píxel (rojo, verde y azul), tenemos 768 valores por parche.

Supongamos que el *encoder* visual representa cada parche mediante un vector de 1.024 dimensiones y que los *embeddings* de texto tienen 4.096. Añadir ceros a los vectores visuales igualaría su longitud, pero el modelo de lenguaje seguiría sin saber cómo interpretarlos.

Una **capa de proyección** aprende a transformar cada vector visual en otro de la misma dimensión que los *embeddings* de texto. En la [primera fase del entrenamiento de LLaVA](https://arxiv.org/pdf/2304.08485#page=5), por ejemplo, el modelo aprende a generar descripciones de imágenes. El error al predecir cada token de la descripción se utiliza para ajustar únicamente los parámetros de la capa de proyección.

--8<-- "assets/html/shared-vector-space.html:diagram"

En este **espacio vectorial compartido**, los vectores de la foto y los de la pregunta forman una sola secuencia. Al generar la respuesta a «¿Qué come el gato?», el *decoder* puede prestar atención a los parches donde aparece el pescado.

#### 2.3.3 Multimodalidad nativa

En la primera versión de [LLaVA](https://arxiv.org/pdf/2304.08485#page=4), sus autores partieron de dos modelos que ya se habían entrenado por separado. Utilizaron el *encoder* visual de CLIP para procesar las imágenes y Vicuna como modelo de lenguaje. Después, conectaron ambos mediante la capa de proyección que acabamos de ver.

Hablamos de **multimodalidad nativa** cuando el modelo aprende a relacionar distintas modalidades desde el inicio de su preentrenamiento. En 2023, Google presentó [Gemini](https://blog.google/innovation-and-ai/technology/ai/google-gemini-ai/) como un ejemplo de este enfoque.

Si volvemos a la foto del gato, ambos modelos podrían responder «pescado» a la misma pregunta. En LLaVA, Vicuna ya había aprendido a generar texto cuando empezó a recibir vectores de imágenes. En un modelo nativamente multimodal, la información visual puede intervenir desde que el modelo empieza a aprender a generar texto.

#### 2.3.4 Modalidades de entrada y salida (Any-to-Any)

En el ejemplo de la foto del gato tenemos dos modalidades de entrada, imagen y texto, y una sola de salida, texto. Aunque la primera versión de LLaVA podía describir la fotografía, no podía generar otra imagen a partir de esa descripción.

En un sistema **Any-to-Any** podemos combinar las modalidades que admite tanto a la entrada como a la salida. Podríamos, por ejemplo, pasarle la foto del gato junto con la instrucción «Haz que el gato levante la cabeza y maúlle» y obtener un vídeo del movimiento y un audio del maullido.

En 2023, los autores de [NExT-GPT](https://arxiv.org/abs/2309.05519) presentaron un sistema de este tipo. Conectaron un modelo de lenguaje con distintos *decoders* especializados en generar imágenes, vídeo y audio.

#### 2.3.5 Razonamiento temporal

Imaginemos que grabamos al gato mientras se acerca al plato de pescado. Si reproducimos el vídeo al revés, vemos al gato alejarse del plato. Los fotogramas son exactamente los mismos. Lo único que ha cambiado es el orden en el que aparecen.

Podemos imaginar un fragmento del vídeo como un **cuboide** formado al apilar ocho fotogramas consecutivos. El ancho y el alto corresponden a las dimensiones de la imagen y la profundidad representa el tiempo.

Si tomamos la misma región de 16 × 16 píxeles en dos fotogramas consecutivos, obtenemos un bloque de 16 × 16 × 2, un *tubelet*. Una de las técnicas que proponen los autores de [ViViT](https://arxiv.org/pdf/2103.15691#page=3) consiste en convertir cada uno de estos bloques en un vector.

--8<-- "assets/html/video-tubelets.html:diagram"

Al relacionar la información de estos bloques y su posición en el tiempo, el modelo puede seguir cómo cambia la distancia entre el gato y el plato. Este es un ejemplo de **razonamiento temporal** (*temporal reasoning*).

**Recursos**

- [What is Multimodal AI? How LLMs Process Text, Images, and More — IBM Technology](https://www.youtube.com/watch?v=J51oZYcNvP8)
- [How Vision-Language Models Process Images: Encoders, Projection, and Cross-Attention Explained](https://www.youtube.com/watch?v=FYZDW2CVBU4)

---

## 3. Cómo se representa la información

??? note "Recordatorio temporal · Tres preguntas sobre la posición de un token"

    Imaginemos que en «El gato come» cada palabra ocupa un token.

    1. **¿Qué posición representamos?** «Gato» ocupa el segundo lugar de la secuencia (*posición absoluta*) y está justo antes de «come» (*posición relativa*).
    2. **¿De dónde salen los números?** Podemos guardar un vector para la segunda posición en una tabla. Sus valores pueden calcularse con una fórmula fija de senos y cosenos o ajustarse durante el entrenamiento. En ambos casos puede estar listo antes de recibir la frase.
    3. **¿Cómo incorporamos la posición?** Podemos sumar un vector al *embedding* de «gato», ajustar la puntuación de atención entre «gato» y «come» o rotar las consultas y las claves antes de compararlas, como hace RoPE.

**Recursos**

- [Why Transformers Need Positional Encoding — Visual AI](https://www.youtube.com/watch?v=42y3XeOnH78)

---

## 4. Arquitectura Transformer

---

## 5. Ciclo de vida y entrenamiento

---

## 6. Inferencia y generación

---

## 7. Adaptación y conocimiento

Un ejemplo de adaptación es **reutilizar BERT como base preentrenada para distintas tareas**, como análisis de sentimientos o respuesta a preguntas, mediante **ajuste fino**: entrenamiento adicional con ejemplos de la tarea y pocos cambios en la arquitectura. Podemos imaginarlo como una base de propósito general de la que salen modelos adaptados a cada necesidad. El [aprendizaje por transferencia ya tenía antecedentes](https://aclanthology.org/P18-1031/); BERT consolidó esta forma de trabajar con encoders Transformer bidireccionales, sin convertirlos en un modelo que resolviera cualquier tarea directamente.

---

## 8. Razonamiento y uso de herramientas

---

## 9. Arquitecturas de aplicaciones con LLM

### 9.1 El asistente conversacional como sistema

#### 9.1.1 Anatomía y tamaño de un modelo conversacional

Para entender de qué se compone un modelo de lenguaje, tomemos como ejemplo **Llama 2 70B**, desarrollado por Meta, y fijémonos en dos piezas necesarias para ejecutarlo: el **código de inferencia**, que puede escribirse en C y define las operaciones para generar predicciones, y los **parámetros o pesos**, cuyos aproximadamente 70.000 millones dan nombre al modelo.

![Código de inferencia y parámetros de Llama 2 70B](../../assets/images/resources/llm-thesis-model-size.svg)

El **código de inferencia** contiene las instrucciones para ejecutar el modelo: toma los tokens de entrada, aplica las operaciones del transformer utilizando los pesos y calcula las puntuaciones para el siguiente token. El ejemplo de la imagen utiliza una implementación sencilla en C; otras implementaciones pueden tener un tamaño diferente.

Los **parámetros o pesos** son los valores numéricos que el modelo ajusta durante el entrenamiento y que utiliza después para hacer predicciones. Están organizados en matrices y otros componentes: entre ellos, los embeddings de entrada, las capas del transformer y la proyección de salida.

Para calcular los 70.000 millones de parámetros de Llama 2 70B, sumamos el número de valores de cada componente. El vocabulario tiene 32.000 tokens, las representaciones tienen 8.192 dimensiones y el transformer tiene 80 capas. Su dimensión intermedia es 28.672 y sus claves y valores tienen 1.024 dimensiones. Estos datos proceden de la [configuración del modelo](https://huggingface.co/NousResearch/Llama-2-70b-hf/blob/main/config.json).

| Componente | Operación | Parámetros |
| --- | --- | ---: |
| **Embeddings de entrada** | $32.000 \times 8.192$ | 262.144.000 |
| **Atención** en las 80 capas | $80 \times (2 \times 8.192^2 + 2 \times 8.192 \times 1.024)$ | 12.079.595.520 |
| **Redes internas** en las 80 capas | $80 \times 3 \times 8.192 \times 28.672$ | 56.371.445.760 |
| **Normalización** | $(2 \times 80 + 1) \times 8.192$ | 1.318.912 |
| **Proyección de salida** | $32.000 \times 8.192$ | 262.144.000 |
| **Total** | Suma de todos los componentes | **68.976.648.192** |

Así llegamos a unos **69.000 millones de parámetros**, redondeados a **70B** en el nombre. Por ejemplo, la matriz de embeddings contiene una fila por cada token del vocabulario y 8.192 valores por fila; las capas del transformer aportan la mayor parte del total. Profundizaremos en el papel de estas dimensiones y componentes más adelante.

---

## 10. Conclusiones y evolución

---

## 11. Terminología

---

## 12. Discovery roadmap

---

## 13. Referencias

Arnab, A., Dehghani, M., Heigold, G., Sun, C., Lučić, M., & Schmid, C. (2021). *ViViT: A video vision transformer* [Prepublicación]. arXiv. [https://doi.org/10.48550/arXiv.2103.15691](https://doi.org/10.48550/arXiv.2103.15691)

Bahdanau, D., Cho, K., & Bengio, Y. (2014). *Neural machine translation by jointly learning to align and translate* [Prepublicación]. arXiv. [https://doi.org/10.48550/arXiv.1409.0473](https://doi.org/10.48550/arXiv.1409.0473)

Devlin, J., Chang, M.-W., Lee, K., & Toutanova, K. (2019). BERT: Pre-training of deep bidirectional transformers for language understanding. En J. Burstein, C. Doran, & T. Solorio (Eds.), *Proceedings of the 2019 Conference of the North American Chapter of the Association for Computational Linguistics: Human Language Technologies, Volume 1 (Long and Short Papers)* (pp. 4171–4186). Association for Computational Linguistics. [https://doi.org/10.18653/v1/N19-1423](https://doi.org/10.18653/v1/N19-1423)

FBenjr123. (2022, 15 de febrero). *Cat eating fish 01* [Fotografía]. Wikimedia Commons. [https://commons.wikimedia.org/wiki/File:Cat_eating_fish_01.jpg](https://commons.wikimedia.org/wiki/File:Cat_eating_fish_01.jpg)

Howard, J., & Ruder, S. (2018). Universal language model fine-tuning for text classification. En I. Gurevych & Y. Miyao (Eds.), *Proceedings of the 56th Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers)* (pp. 328–339). Association for Computational Linguistics. [https://doi.org/10.18653/v1/P18-1031](https://doi.org/10.18653/v1/P18-1031)

Huang, J.-B. [Jia-Bin Huang]. (2026, 8 de febrero). *Mixture of experts (MoE), visually explained* [Vídeo]. YouTube. [https://www.youtube.com/watch?v=0QQlYR1r6pQ](https://www.youtube.com/watch?v=0QQlYR1r6pQ)

IBM Technology. (2026, 6 de abril). *What is multimodal AI? How LLMs process text, images, and more* [Vídeo]. YouTube. [https://www.youtube.com/watch?v=J51oZYcNvP8](https://www.youtube.com/watch?v=J51oZYcNvP8)

Jiang, A. Q., Sablayrolles, A., Mensch, A., Bamford, C., Chaplot, D. S., de las Casas, D., Bressand, F., Lengyel, G., Lample, G., Saulnier, L., Renard Lavaud, L., Lachaux, M.-A., Stock, P., Le Scao, T., Lavril, T., Wang, T., Lacroix, T., & El Sayed, W. (2023). *Mistral 7B* [Prepublicación]. arXiv. [https://doi.org/10.48550/arXiv.2310.06825](https://doi.org/10.48550/arXiv.2310.06825)

Jiang, A. Q., Sablayrolles, A., Roux, A., Mensch, A., Savary, B., Bamford, C., Chaplot, D. S., de las Casas, D., Bou Hanna, E., Bressand, F., Lengyel, G., Bour, G., Lample, G., Renard Lavaud, L., Saulnier, L., Lachaux, M.-A., Stock, P., Subramanian, S., Yang, S., … El Sayed, W. (2024). *Mixtral of experts* [Prepublicación]. arXiv. [https://doi.org/10.48550/arXiv.2401.04088](https://doi.org/10.48550/arXiv.2401.04088)

Liu, H., Li, C., Wu, Q., & Lee, Y. J. (2023). *Visual instruction tuning* [Prepublicación]. arXiv. [https://doi.org/10.48550/arXiv.2304.08485](https://doi.org/10.48550/arXiv.2304.08485)

MartinHanderPhD. (2026, 25 de octubre). *How vision-language models process images: Encoders, projection, and cross-attention explained* [Vídeo]. YouTube. [https://www.youtube.com/watch?v=FYZDW2CVBU4](https://www.youtube.com/watch?v=FYZDW2CVBU4)

Mistral AI. (2023, 11 de diciembre). *Mixtral of experts*. [https://mistral.ai/news/mixtral-of-experts/](https://mistral.ai/news/mixtral-of-experts/)

The ML Tech Lead! (2026, 20 de septiembre). *Encoder-only vs decoder-only vs encoder-decoder transformers* [Vídeo]. YouTube. [https://www.youtube.com/watch?v=YlZtPdrtJL4](https://www.youtube.com/watch?v=YlZtPdrtJL4)

NousResearch. (2023). *Llama-2-70b-hf: config.json* [Archivo de configuración]. Hugging Face. [https://huggingface.co/NousResearch/Llama-2-70b-hf/blob/main/config.json](https://huggingface.co/NousResearch/Llama-2-70b-hf/blob/main/config.json)

Pichai, S., & Hassabis, D. (2023, 6 de diciembre). *Introducing Gemini: Our largest and most capable AI model*. Google. [https://blog.google/innovation-and-ai/technology/ai/google-gemini-ai/](https://blog.google/innovation-and-ai/technology/ai/google-gemini-ai/)

Qwen. (2025a). *Qwen3-30B-A3B* [Ficha de modelo]. Hugging Face. [https://huggingface.co/Qwen/Qwen3-30B-A3B](https://huggingface.co/Qwen/Qwen3-30B-A3B)

Qwen. (2025b). *Qwen3-32B* [Ficha de modelo]. Hugging Face. [https://huggingface.co/Qwen/Qwen3-32B](https://huggingface.co/Qwen/Qwen3-32B)

Qwen Team. (2025, 29 de abril). *Qwen3: Think deeper, act faster*. Qwen. [https://qwenlm.github.io/blog/qwen3/](https://qwenlm.github.io/blog/qwen3/)

Radford, A., Narasimhan, K., Salimans, T., & Sutskever, I. (2018). *Improving language understanding by generative pre-training*. OpenAI. [https://cdn.openai.com/research-covers/language-unsupervised/language_understanding_paper.pdf](https://cdn.openai.com/research-covers/language-unsupervised/language_understanding_paper.pdf)

Raffel, C., Shazeer, N., Roberts, A., Lee, K., Narang, S., Matena, M., Zhou, Y., Li, W., & Liu, P. J. (2020). Exploring the limits of transfer learning with a unified text-to-text transformer. *Journal of Machine Learning Research, 21*(140), 1–67. [https://jmlr.org/papers/v21/20-074.html](https://jmlr.org/papers/v21/20-074.html)

Sanderson, G. [3Blue1Brown]. (2024, 31 de agosto). *How might LLMs store facts | Deep learning chapter 7* [Vídeo]. YouTube. [https://www.youtube.com/watch?v=9-Jl0dxWQs8](https://www.youtube.com/watch?v=9-Jl0dxWQs8)

Stanford Online. (2024, 11 de junio). *Stanford CS25: V4 | Hyung Won Chung of OpenAI* [Vídeo]. YouTube. [https://www.youtube.com/watch?v=orDKvo8h71o](https://www.youtube.com/watch?v=orDKvo8h71o)

Starmer, J. [StatQuest with Josh Starmer]. (2023, 23 de julio). *Transformer neural networks, ChatGPT's foundation, clearly explained!!!* [Vídeo]. YouTube. [https://www.youtube.com/watch?v=zxQyTK8quyY](https://www.youtube.com/watch?v=zxQyTK8quyY)

Vaswani, A., Shazeer, N., Parmar, N., Uszkoreit, J., Jones, L., Gomez, A. N., Kaiser, Ł., & Polosukhin, I. (2017). Attention is all you need. En I. Guyon, U. von Luxburg, S. Bengio, H. Wallach, R. Fergus, S. Vishwanathan, & R. Garnett (Eds.), *Advances in neural information processing systems* (Vol. 30, pp. 5998–6008). Curran Associates, Inc. [https://proceedings.neurips.cc/paper_files/paper/2017/hash/3f5ee243547dee91fbd053c1c4a845aa-Abstract.html](https://proceedings.neurips.cc/paper_files/paper/2017/hash/3f5ee243547dee91fbd053c1c4a845aa-Abstract.html)

Visual AI. (2026, 17 de mayo). *Why transformers need positional encoding | Sin & cos explained visually* [Vídeo]. YouTube. [https://www.youtube.com/watch?v=42y3XeOnH78](https://www.youtube.com/watch?v=42y3XeOnH78)

Wu, S., Fei, H., Qu, L., Ji, W., & Chua, T.-S. (2023). *NExT-GPT: Any-to-any multimodal LLM* [Prepublicación]. arXiv. [https://doi.org/10.48550/arXiv.2309.05519](https://doi.org/10.48550/arXiv.2309.05519)

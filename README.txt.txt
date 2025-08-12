Readme.txt
El sistema implementa filtrado colaborativo basado en usuarios mediante reducción de dimensionalidad con SVD. Primero se construye la matriz usuario-libro a partir de las calificaciones disponibles. Luego se aplica TruncatedSVD (scikit-learn) para reducir dimensiones manteniendo la información esencial
. A partir de los vectores latentes resultantes, se calcula la similitud del coseno entre usuarios reducidos, identificando así vecinos con gustos similares
. Finalmente, las recomendaciones se generan promediando las calificaciones de los usuarios más parecidos para los libros no valorados por el usuario objetivo. Motivación del enfoque: La descomposición en valores singulares (SVD) es conocida por mejorar sistemas de recomendación al reducir el ruido y la escasez en datos dispersos
. En especial, TruncatedSVD de scikit-learn opera directamente sobre matrices dispersas sin centrado previo, lo que facilita el manejo eficiente de la matriz usuario-libro. Además, la similitud del coseno es adecuada para datos dispersos, ya que capta relaciones según patrones de interacción en lugar de valores absolutos
. Este enfoque (SVD + filtrado colaborativo) fue seleccionado por su eficiencia y por su capacidad para extraer características latentes que mejoran la personalización de las recomendaciones. 

Qué se logró:
. Se obtuvieron listas de recomendaciones plausibles para usuarios con historial activo, basadas en usuarios similares.
El sistema ofrece recomendaciones personalizadas y coherentes: por ejemplo, usuarios con preferencias parecidas recibieron títulos en géneros comunes.
Se logró procesar la matriz dispersa de forma eficiente gracias a SVD.

Qué no se logró / Limitaciones:
. Arranque en frío: No se pueden recomendar libros a usuarios o libros sin suficiente historial; SVD no soluciona nuevos usuarios/items fácilmente.
. Matrices dinámicas: La SVD asume una matriz estática, por lo que cambios frecuentes en datos requerirían reentrenar el modelo (el modelo no se actualiza en línea)
. Calidad del ranking: Elegir el número óptimo de componentes de SVD es crítico; muy bajo puede perder información relevante y muy alto puede ajustar ruido.
. Cobertura limitada: Al basarse solo en filtrado colaborativo, no se aprovechan metadatos de libros; recomendaciones pueden quedarse cortas si los patrones de interés no están reflejados en las calificaciones.

Dificultades y aprendizajes:
. Preparar y filtrar los datasets fue complejo: debimos decidir umbrales mínimos de actividad para usuarios/libros para evitar ruido. Este proceso reveló la importancia de la limpieza de datos.
. Implementar la matriz dispersa usuario-libro con pivot_table de pandas y luego aplicar TruncatedSVD exigió entender bien la forma de las matrices resultantes. Aprendimos a manejar transformaciones sobre scipy.sparse y a interpretar los vectores resultantes de SVD.
. El cálculo de similitud (usando la librería sklearn.metrics.pairwise.cosine_similarity) sobre matrices grandes resultó costoso; tuvimos que optimizar loops y manejar memoria.
En general, el proyecto reforzó conceptos de filtrado colaborativo y factorización matricial, así como la familiarización con scikit-learn y el flujo completo de generación de recomendaciones.

1. Usuario 213141
Recomendaciones generadas:

American Pastoral – Philip Roth (1998)

White Teeth: A Novel – Zadie Smith (2001)

The Human Stain: A Novel – Philip Roth (2001)

Shrub: The Short but Happy Political Life of George W. Bush – Molly Ivins (2000)

Pride and Prejudice – Jane Austen (1994, edición Penguin Popular Classics)

Justificación:
Este usuario tiene un perfil de lectura centrado en literatura contemporánea de alta calidad, con énfasis en narrativa reflexiva y crítica social. Las recomendaciones incluyen obras de Philip Roth, autor ya valorado positivamente por el usuario, lo que refuerza la coherencia del sistema. White Teeth, de Zadie Smith, es otra novela premiada con temáticas similares (identidad, sociedad). Pride and Prejudice ofrece una alternativa clásica que lectores con gusto por la prosa cuidada también suelen disfrutar. Las sugerencias reflejan patrones comunes con otros usuarios similares, lo que respalda la personalización efectiva.

2. Usuario 37989
Recomendaciones generadas:

Nights in Rodanthe – Nicholas Sparks (2002)

Five Quarters of the Orange – Joanne Harris (2002)

Lucky: A Memoir – Alice Sebold (2002)

The Autobiography of Malcolm X – Malcolm X (1989)

More Than You Know: A Novel – Beth Gutcheon (2001)

Justificación:
Las recomendaciones aquí se enfocan en novelas dramáticas y memorias personales, lo cual encaja con los intereses previos del usuario. Lucky y Nights in Rodanthe exploran experiencias humanas intensas y emotivas. La autobiografía de Malcolm X aporta una opción de no-ficción histórica con fuerte carga emocional y social, que suele interesar a lectores con afinidad por relatos de vida. Estas obras también fueron muy bien valoradas por usuarios con gustos similares, lo que indica coherencia en la estrategia colaborativa.

3. Usuario 9747
Recomendaciones generadas:

The Tao of Pooh – Benjamin Hoff (1983)

East of Eden (Oprah’s Book Club) – John Steinbeck (2003)

Suzanne’s Diary for Nicholas – James Patterson (2002)

On the Road – Jack Kerouac (1991)

The Blue Day Book: A Lesson in Cheering Yourself Up – Bradley Trevor Greive (Año no disponible)

Justificación:
Este usuario muestra interés por obras que mezclan introspección, filosofía práctica y literatura estadounidense clásica. The Tao of Pooh y The Blue Day Book son textos ligeros pero reflexivos, mientras que East of Eden y On the Road representan obras canónicas de la narrativa estadounidense con profundidad emocional. La inclusión de Suzanne’s Diary for Nicholas, una novela romántica con tono sentimental, se alinea con las valoraciones previas del usuario y las de perfiles parecidos. Es un conjunto coherente que equilibra profundidad y accesibilidad.

4. Usuario 246156
Recomendaciones generadas:

Seduced By Moonlight – Laurell K. Hamilton (2004)

Ramona and Her Father – Beverly Cleary (1999)

Mortal Prey – John Sandford (2003)

On the Banks of Plum Creek – Laura Ingalls Wilder (1953)

Ramona and Her Mother – Beverly Cleary (1980)

Justificación:
Las recomendaciones para este usuario combinan fantasía, misterio y literatura infantil. Seduced By Moonlight encaja perfectamente con los gustos por fantasía urbana. La presencia de dos libros de la saga Ramona sugiere afinidad con literatura juvenil o familiar, lo que puede estar relacionado con valoraciones previas o perfiles similares. Mortal Prey, de Sandford, añade un toque de suspenso adulto. La selección parece captar dos áreas de interés diferenciadas (ficción juvenil y thriller), presentes también en usuarios vecinos. Esto refleja una personalización efectiva del sistema.

5. Usuario 92498
Recomendaciones generadas:

Mrs Dalloway – Virginia Woolf (1990)

Sophie’s World – Jostein Gaarder (1996)

Utopia (Penguin Classics) – Thomas More (1965)

The Rebel Angels – Robertson Davies (1983)

Justificación:
Este perfil revela una fuerte inclinación hacia la filosofía, la literatura clásica y la narrativa introspectiva. Sophie’s World combina filosofía con ficción, ideal para este lector. Mrs Dalloway y The Rebel Angels son novelas con alto contenido psicológico, bien valoradas por usuarios similares. Utopia introduce un texto político-filosófico clásico que se ajusta al nivel intelectual del resto del conjunto. Las recomendaciones están alineadas temáticamente con el historial de calificación y los patrones detectados entre usuarios afines.
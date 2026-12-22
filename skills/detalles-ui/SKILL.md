---
name: detalles-ui
description: Pule interfaces y landing pages con atención al texto, los badges, la iconografía, el ritmo visual y las microinteracciones. Úsala al construir o revisar una UI cuando el objetivo sea mejorar su acabado y evitar patrones visuales genéricos.
---

# Detalles de UI

Aplica estos criterios a la interfaz que estás construyendo o revisando. Usa los componentes y tokens existentes para resolver los detalles de forma coherente en toda la página.

## Composición y contenido

- **Badge Danger.** Evita los badges tipo píldora encima de los títulos. Úsalos si el usuario los pide o si aportan un dato concreto y relevante para la página, como las estrellas reales de GitHub o la valoración en la App Store. Omite rótulos que solo repiten el título o calificativos genéricos como «Innovador».
- **Iconos independientes.** Colócalos directamente sobre el fondo de la interfaz, sin cápsulas, círculos, cuadrados, bordes ni sombras decorativas alrededor. Si el icono acciona un control, conserva su área de interacción y su foco visible.
- **Títulos de una línea y etiquetas cortas.** Edita el texto para que quepa en una línea al ancho previsto. Si el espacio se reduce, permite que el título y las etiquetas se envuelvan de forma natural. Mantén visibles las palabras necesarias para entender la acción.
- **Espaciado parejo.** Dentro de cada sección, usa el mismo intervalo entre elementos equivalentes y aplica el mismo relleno a lados equivalentes. Mantén una diferencia clara entre la separación de elementos relacionados y la separación de grupos.
- **Texto contenido.** Deja que el componente crezca cuando el texto ocupe más líneas. En flex o grid, permite que la zona de texto se encoja y se envuelva. Comprueba que las etiquetas largas, las traducciones y el texto ampliado queden dentro del componente sin superponerse con iconos, botones u otros textos.
- **Estilo de carta coherente.** Cuando uses tarjetas, comparte el lenguaje de bordes, radios, relleno y elevación entre sus variantes y estados. Mantén esa coherencia aunque cambien el color, el contenido o la jerarquía de las tarjetas.
- **Recortes del mismo tamaño.** Dentro de una serie, da a las imágenes marcos de la misma proporción y dimensiones equivalentes en cada breakpoint. Recorta sin deformar y ajusta el punto focal si se corta el sujeto.

## Microinteracciones

Escoge unos pocos controles donde el movimiento ayude a reconocer una acción, un cambio de estado o un destino. Elige el efecto según lo que debe comunicar:

| Contexto | Opciones |
| --- | --- |
| Enlaces y llamadas a la acción | **Arrow relay** para relevar una flecha con otra al desplazarlas, **letter roll** para hacer rodar las letras hacia su siguiente posición, **pen underline** para dibujar un subrayado. |
| Borde o superficie interactiva | **Square fill** para expandir un relleno cuadrado, **tracing line** para recorrer un borde, **brackets** para acercar corchetes al objetivo, **lift and tilt** para elevar e inclinar ligeramente una tarjeta interactiva. |
| Cambios de estado | **To sent** para transformar el botón tras confirmarse un envío, **selection hop** para mover el indicador a la opción seleccionada, **plus to cross** para convertir el símbolo de abrir en el de cerrar. |
| Interacción con puntero | **Cursor rings** o **custom cursor** en una superficie donde el puntero comunique una acción concreta, como arrastrar, explorar o ampliar. Limita el efecto a punteros precisos y conserva el comportamiento nativo en el resto de la interfaz. |

Mantén la posición y el área clicable del control estables. Revisa teclado y táctil para que la acción y su estado se entiendan también sin hover. Permite interrumpir o revertir la transición desde donde está al cambiar de estado.

## Hero de landing page

Cuando haya un hero, dale algún movimiento, aunque sea una entrada breve o un desplazamiento sutil de la imagen. En una landing page, presta especial atención a cómo aparece y cómo da paso a la siguiente sección. Mantén el título y la acción principal disponibles desde el inicio.

- **Expanding hero reveal.** Una animación corta del logo acompaña la apertura de un marco pequeño que se expande hasta ocupar el hero. Deja que el usuario interactúe mientras ocurre.
- **Shrinking hero.** Reduce ligeramente la escala del hero o de su superficie visual al bajar con scroll, conservando un ancla clara y evitando saltos del contenido siguiente.

Respeta la preferencia de movimiento reducido con una transición mínima o una composición estática que mantenga la misma información. Comprueba la entrada, el scroll y el CTA en móvil.

## Principios de UX y animación

Usa estos principios como criterios recurrentes. Aplica cada técnica donde su propósito se corresponda con la interacción.

| Decisión | Principios |
| --- | --- |
| Hacer legible un cambio | **Rolling numbers** al cambiar una métrica, con dígitos de ancho fijo. **Staggering** para guiar la lectura de un grupo. **Exaggeration** en un gesto breve que necesite énfasis. **Von Restorff** para distinguir un elemento importante de sus pares. **Change blindness** para señalar cambios relevantes que podrían pasar inadvertidos. |
| Conservar la orientación | **Shared element transitions** para seguir el mismo objeto entre vistas. **Origin awareness** para que un panel nazca desde su control. **Morph** cuando una forma cambie de estado conservando su identidad. |
| Dar sensación física | **Anticipation** para anunciar la dirección de un gesto. **Squash and stretch** cuando la deformación ayuda a expresar peso o impacto. **Rubber banding** para indicar un límite elástico. **Fling** para continuar un arrastre con su velocidad y dirección. **Interruptible motion** para devolver el control durante el movimiento. |
| Guiar gestos y navegación | **Scroll snap** en secuencias discretas donde ayuda a alinear la siguiente parada. **Ley de Fitts** para dar tamaño y acceso fácil a los objetivos importantes, incluido el espacio pulsable de un icono. |
| Dar respuesta durante la espera | **Doherty threshold** como criterio de respuesta perceptiblemente rápida. **Skeleton screens** para anticipar una estructura de contenido conocida. **Labor illusion** para hacer visible el trabajo durante una espera real, con estados honestos y sin agregar demoras. |
| Cuidar el cierre | **Peak-end rule** para dar una resolución clara a momentos importantes, como completar un envío, guardar cambios o terminar una compra. |

## Revisión final

Comprueba la interfaz en ancho amplio y estrecho, con etiquetas largas, teclado, táctil y movimiento reducido. Recorre al menos una vez el hero y los controles animados en sus estados principales. Corrige los solapamientos, los cambios de tamaño al interactuar y los recortes que ocultan información.

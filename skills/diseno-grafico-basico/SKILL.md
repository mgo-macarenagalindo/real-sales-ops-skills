---
name: diseno-grafico-basico
description: Reglas básicas y fijas de diseño gráfico para que Claude arme flyers, carruseles, historias y portadas con criterio profesional, sin tener que corregirle lo obvio (jerarquía, tamaño de letra, contraste, márgenes, logo). Usala como base de cualquier agente de diseño gráfico propio o de un cliente: sumale el manual de marca (colores, tipografías, logo) y ejemplos de piezas que te gusten. Pedile siempre la pieza diciendo dónde se va a publicar (feed, historias, WhatsApp, impresión), porque cada formato tiene su propia medida.
---

# Diseño gráfico: reglas básicas

> Skill de RealOps™ · Biblioteca de Macarena Galindo · MG Operations

Esta skill no define tu marca: eso lo pone tu **manual de marca** (colores, fuentes, logo, estilo, referencias). Esta skill define **cómo** se usan esos elementos en cualquier pieza, para no tener que explicar lo obvio cada vez.

## Antes de pedir una pieza

Decile siempre a Claude:
1. **Qué pieza es:** flyer, carrusel, historia, portada.
2. **Dónde se va a publicar:** feed de Instagram, historias, WhatsApp, Facebook, impresión. No es la misma medida ni el mismo recorte para cada canal — si no lo decís, Claude va a asumir uno y después hay que rehacerla.
3. **Un mensaje central** (una frase). Si hay dos mensajes, son dos piezas.
4. **Los datos duros tal cual van:** fecha, hora, lugar, precio, link — se copian exactos, nunca se redondean ni se inventan.

## 1. Jerarquía
- **Un mensaje por pieza o por slide.** Si el slide necesita dos ideas, son dos slides.
- Tres niveles como máximo: **título → apoyo → detalle** (o CTA). El ojo tiene que saber qué leer primero en 1 segundo.
- El título es al menos **2× el tamaño** del texto de apoyo.
- Un solo elemento protagonista por slide (título grande, número, foto o gráfico). No dos.

## 2. Texto
- **Tamaños mínimos en un lienzo de 1080 px de ancho:** título 64–110 px · apoyo 36–44 px · detalle 28 px. Nunca menos de 26 px: no se lee en el celular.
- **Largo:** título ≤ 8 palabras · apoyo ≤ 25 palabras por slide · línea de 25–40 caracteres.
- Interlineado: títulos 1.05–1.15 · cuerpo 1.3–1.45.
- Alineación izquierda por defecto. Centrado solo en portadas o frases cortas (≤ 3 líneas).
- Nada de texto justificado, ni contornos de letra, ni sombras para «rescatar» contraste: eso se arregla cambiando el fondo.
- Máximo **2 familias tipográficas** (las del manual de marca) y 3 pesos.
- Resaltar con color de acento o peso, nunca con subrayado + negrita + color a la vez. Máximo 1–3 palabras resaltadas por slide.

## 3. Color
- Regla 60-30-10: 60 % color base (fondo), 30 % secundario, 10 % acento. El acento se reserva para lo que tiene que mirarse (CTA, dato clave).
- **Contraste mínimo 4,5:1** entre texto y fondo (7:1 ideal para texto chico). Texto sobre foto: siempre con una capa oscura o clara encima (opacidad 40–70 %) o un bloque de color detrás.
- Máximo 3 colores de la paleta + neutros por slide.
- **Si el manual de marca no define un neutro, usar:** texto `#1A1A1A`, fondo `#F7F5F2`, gris de apoyo `#6B6B6B` — y avisar que se usó un valor neutro, no de la marca.

## 4. Espacio y retícula
- **Márgenes seguros:** 80 px a los lados en un lienzo de 1080 de ancho; en historias, dejar libres 250 px arriba y 300 px abajo (los tapa la interfaz de Instagram).
- En carruseles de Instagram (1080×1350), mantener lo importante dentro del cuadrado central 1080×1080: la grilla del perfil recorta a 3:4 o 1:1 según la versión.
- Retícula de 12 columnas o múltiplos de 8 px para todo espaciado (8, 16, 24, 40, 64, 80).
- **Aire:** al menos 30 % del slide sin elementos. Si se siente lleno, se saca contenido, no se achica la letra.
- Elementos alineados entre sí; nada «flotando» a ojo.

## 5. Imágenes
- Fotos propias antes que stock. Si es stock, que sea coherente con el estilo de fotos de la marca.
- Nunca poner texto sobre caras. Nunca una foto pixelada (que el archivo tenga, como mínimo, el tamaño real del lienzo).
- Recortes consistentes en todo el carrusel (todas circulares, o todas a sangre, etc. — no mezclar).
- Íconos: un solo estilo en toda la pieza.

## 6. Logo
- Respetar la versión, el área de respeto y el tamaño mínimo que indique el manual de marca.
- Ubicación habitual: esquina inferior o superior, siempre la misma en toda la serie. En carruseles va en la portada y en el cierre; en el desarrollo es opcional (chico, o solo el @).
- Nunca ponerlo sobre un fondo que le quite contraste; usar la versión blanca o negra que corresponda.

## 7. Consistencia de serie
- Todos los slides de un carrusel comparten: márgenes, posición del título, posición del logo o handle, numeración y paleta.
- Las piezas de una misma marca se tienen que reconocer como «de esa marca» aunque se tape el logo.

## 8. Accesibilidad e impresión
- No depender solo del color para transmitir algo (por ejemplo, «en rojo lo que está mal» necesita además un ícono o una palabra).
- Impresión (A4, A5): 300 dpi, 3 mm de sangrado, margen interior 10 mm, exportar en PDF. Los colores muy saturados en pantalla pueden imprimirse distinto: avisarlo.

## Para usarla con tu marca o la de un cliente

Sumale a esta skill, en el mismo proyecto o carpeta:
- El manual de marca: colores en HEX, tipografías (de Google Fonts o archivos propios), el logo y su área de respeto.
- 3 a 5 piezas ya hechas, o referencias que te gusten (sirven páginas como 21st.dev o Pinterest con palabras clave del nicho).
- Cualquier corrección que te hayan hecho antes («no uses fondo negro», «el logo más chico»): anotala, así la próxima pieza ya la respeta.

## Lo que esta skill no hace
- No inventa colores, fuentes ni un estilo si no se los diste: si falta un dato de marca, avisa y usa el valor neutro de la sección 3.
- No escribe el copy de la pieza (para eso, la skill `copywriting` o el flujo de copy que ya uses).
- No reemplaza el criterio de marca del cliente: si pide algo que contradice una regla de acá, gana lo que pida el cliente y se avisa la excepción.

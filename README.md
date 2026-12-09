# BocaPez

Plantillas de boca de pez (*tube coping / fish mouth*) para tubos redondos y rectangulares: se imprimen a escala 1:1, se enrollan sobre el tubo, se marcan y se corta.

- Web (PC, iPhone, Android): https://matiasacc.github.io/bocapez/ — se puede instalar como app desde el navegador y funciona sin conexión.
- APK Android: en *Releases*.

## Qué hace

- Nodo con un tubo principal y N tubos que llegan a él, redondos o rectangulares, cada uno con su unidad de sección (in / mm).
- **Orden de montaje**: cada tubo se corta contra la unión de los tubos ya colocados (nodos tipo cluster).
- Ubicación de cada tubo: posición `x` sobre el principal, ángulo `θ` con el principal, lado `ψ` alrededor del principal, descentrado `e`, largo `L`, giro propio (rectangulares).
- Intersección calculada con la sección interior del tubo cortado (pared fina) o la exterior; desarrollo sobre el perímetro exterior.
- Vista 3D con zoom, desplazamiento, vistas fijas y visibilidad por tubo.
- Plantillas con referencia 0, marcas cada 90° (redondo) o caras A-B-C-D y aristas (rectangular), solapa, barras de control de escala (50 mm y 2 in).
- Proyectos: autoguardado en el dispositivo; Guardar / Abrir en archivo `.bocapez.json`.

## Convenciones

- Tubo principal según +X, centrado en el origen. Unidades internas: mm.
- Redondo: 0° = generatriz del tubo cortado más cercana a +X. Rectangular: 0 = centro de la cara A (lado `b` hacia +X con giro 0).
- Largos medidos sobre el eje desde el extremo libre (corte recto): "punta" (máx.) y "talón" (mín.).

## Método

Para cada punto del perímetro del tubo cortado se toma la generatriz y se busca la primera entrada (menor recorrido axial) en el sólido exterior de los tubos ya colocados: cilindro (ecuación cuadrática) o prisma rectangular (método de *slabs*). Un impacto sobre un tubo previo vale solo si cae sobre material real de ese tubo (dentro de su propia boca de pez). La curva se muestrea con paso ≤ 0,5 mm sobre el perímetro y se refina donde la interpolación lineal se aparta más de 0,01 mm o donde cambia el tubo contra el que se corta.

Para un tubo redondo contra otro redondo coincide con la expresión cerrada (deducción geométrica propia):

    s(φ) = [ √(R² − (r·sinφ + e)²) + r·cosφ·cosθ ] / sinθ      (r + |e| ≤ R)

## Verificación

| Caso | Referencia | Error máx. |
|---|---|---|
| Redondo / redondo, θ = 90°, 60°, 45°, e = 0 y 3 mm | expresión cerrada | ~1e-13 mm |
| Redondo sobre cara plana, 90° y 60° | ley del plano | ~1e-14 mm |
| Rectangular sobre cara plana, 60° | ley del plano | ~1e-14 mm |
| Curva poligonal vs. curva exacta (ejemplo cluster) | 20 000 puntos | < 0,02 mm |
| Escala de impresión (PDF A4) | barra de 50 mm | 50,0 mm |

Los nodos con varios tubos y los casos rectangular/redondo no tienen solución cerrada: **sin validar con plantilla física**.

## Limitaciones

- Rectangulares con aristas vivas (sin radio de esquina).
- No considera espesor del papel ni luz de soldadura.
- Un nodo por proyecto; principal recto.
- Imprimir al 100 % (sin "ajustar a página") y verificar la barra de 50 mm antes de cortar.

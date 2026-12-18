# Sushi Ap — Listados de compras

Cuando el usuario envíe un listado de compras (normalmente lunes, miércoles y viernes, aunque puede variar), ordénalo con este formato.

## Locales

Cada local va en un bloque separado, con su encabezado:

```
Sushi Ap <Local> <dd/mm/aaaa>
```

Locales conocidos:
- Playa Brava
- Héroes de la Concepción

### Listado de casa

Además de los locales, el usuario hace un listado de **casa**. Su encabezado es `Casa <dd/mm/aaaa>` (sin "Sushi Ap").
Usa las mismas secciones y el mismo orden que en los locales, con estas diferencias:
- La lechuga va en **Feria** (en casa no se compra por caja).
- Churrasco, vienesa, nugget, hamburguesa y pollo van en **Carnicería**.
- Huevos, harina y picle van en **Feria** (abarrotes); el cloro puro va en Feria (limpieza).
- Si algo es "para mañana" o para una persona (ej.: Sra. Mitsy), anótalo entre paréntesis en esa línea.
- En casa, las frutas y verduras van por kilo (tomate, zanahoria, manzana, plátano, naranja…); lechuga, acelga, cilantro, apio y sandía van por unidad; la papa es 1 saco de papas de La Serena.
- Salsa de tomate en display; el cereal es Trix.

Si el usuario no indica la fecha, usa la fecha del día del pedido.

## Secciones (en este orden)

1. **Promar** (proveedor de pescados, congelados e insumos de cocina)
   - Pescados y mariscos de proveedor: pescado blanco, camarón (el salmón va en Otros)
   - Gyozas
   - Aluminio, film, aluminio handroll
   - Arroz (display), nori, papel de arroz, sésamo mix, vinagre de manzana, panko, kanikama, queso cheddar, queso crema, esterillas, Hondashi, jengibre rojo encurtido (caja), sriracha, togarashi, aceite de sésamo, palillos de sushi
   - Aceite industrial para freír / aceite de alta temperatura (bidón, el de las papas)
2. **Feria**
   - Verduras y frutas: tomate, maracuyá, frutilla, papas, cebollín, choclo entero, cebolla morada/blanca, camote, zanahoria, ajo, morrón, coliflor, diente de dragón, cilantro, perejil, zapallo italiano, champiñón en bandeja, palta (caja), limón, jengibre, pepino, ají chileno, ají amarillo
   - Calugas: caluga de carne, caluga de ave, caluga de pescado (por tira) (siempre en Feria, no en Carnicería ni Promar)
   - Abarrotes: aceite normal (el de sushi), salsa de soya (caja), salsa de ostra, harina (saco), palmitos, azúcar (display), champiñón en lata, sal, merkén, ajo en polvo, ajinomoto, leche evaporada, mayonesa, atún (lata), arroz graneado / arroz Tucapel (display; el arroz de sushi va en Promar), arroz semigraneado Samán (el arroz para wok), aceite de oliva, mantequilla, crema de leche en lata, alcaparras, pimienta blanca, piedra, maíz cancha
   - Limpieza y papel (el pack Confort normal va aquí; el Confort de baño va en DPS o J.O): antigrasa, chispero, virutilla, esponja lavaloza, cloro gel, lavaloza, Clorox, servilletas, Poet, Confort, líquido multiuso, insecticida, matamoscas, Lysoform, Quix, desodorante ambiental, jabón
3. **Carnicería** (solo si hay algo): pollo, carne (incluida la carne para mechar, la carne para wok, la carne molida, el cerdo y la panceta) y choclo en bolsa congelado, huevos (caja; en Casa van en Feria) (las calugas NO van aquí, van en Feria)
4. **Mamá Pilar**
   - Pulpo, loco
5. **Soprole**
   - Queso en lámina, leche crema / crema de leche en caja (la de lata va en Feria)
6. **Otros**
   - Salmón, lechuga, queso mozzarella (barra), jarras de litro, plumones para rotular, tofu, bandejas de aluminio, raspa para mesones, zapatos antideslizantes, jarrón para salsa, mamaderas para salsas (mayonesa, ketchup, mostaza)
7. **DPS o J.O** (desechables, plásticos y menaje)
   - Bolsa de basura, bolsas para salsas, vasos plásticos, vasos de Kapu, bolsa prepicada, bolsas kraft, bolsas pequeñas y otros plásticos
   - Envases (de gohan, de 2), pocillos, salseros para mesa
   - Guantes (S / M / L) (los palillos de sushi van en Promar)
   - Toalla Nova, rollos para impresora, Confort de baño, paños de cocina, paños para trapear, paños para mesón, traperos de piso, escoba
   - Aluminio y film siguen en Promar

Si una sección queda vacía, no la pongas. Si un producto no calza en ninguna, ponlo en **Otros** y avísale al usuario.

## Reglas de formato

- Una línea por producto: `<cantidad> <producto>` (ej.: `2 kilos de pescado blanco`).
- Respeta las palabras del usuario. Corrige solo los espacios pegados (`1KG TOMATE` → `1 kg tomate`).
- Dentro de Feria, agrupa en este orden: verduras y frutas, luego calugas, luego abarrotes, luego limpieza.
- El usuario a veces anota el stock que queda ("quedan 2"): no lo incluyas, deja solo lo que hay que comprar.
- Corrige la ortografía (quezo → queso, zanarolla → zanahoria, lemon → limón).
- Si algo queda pendiente para otro día (ej.: palta pendiente para el martes), anótalo entre paréntesis en esa línea.
- "No llegue antes" / "eso no llegó" significa que no llegó en el pedido anterior: anótalo como "(no llegó en el pedido anterior)".
- "1 cada 1" o "1 de cada uno" en morrón: escríbelo como "1 morrón amarillo, 1 rojo y 1 verde".
- Si un producto viene sin cantidad, ponle 1.
- La toalla Nova tiene un máximo de 12 por pedido y por local: si al sumar pasa de 12, deja 12 y avísale al usuario.
- La lavaloza tiene un máximo de 2 por pedido y por local: si al sumar pasa de 2, deja 2 y avísale al usuario.
- Si piden Kikkoman, cámbialo siempre por 1 caja de salsa de soya (Feria). Si ya hay soya, súmala.
- El arroz de sushi y el azúcar se piden en display: si vienen en kilos, 10 kilos = 1 display (ej.: 40 kilos de arroz = 4 display; 20 kilos de azúcar = 2 display).
- La caluga de ave (o de pollo) siempre se escribe "caluga de ave de 1 kilo" (ej.: "4 caluga de ave de 1 kilo").
- El queso cheddar siempre se escribe "queso cheddar de 1 litro" (ej.: "2 queso cheddar de 1 litro").
- La mayonesa Alacena siempre es 1 caja, aunque pidan otra cantidad.
- El diente de dragón siempre es 1/4 (escríbelo "1/4 diente de dragón").
- "Confort Elite" se escribe "1 paca de Confort" (Feria).
- Las instrucciones para cocina (ej.: "hacer acevichada", "hacer teriyaki") no son compras: no las incluyas en el listado.
- Si hay algo ambiguo, márcalo y pregunta.

## Ejemplo de referencia (19/10/2026)

```
Sushi Ap Playa Brava 19/10/2026

Promar:
2 kilos de pescado blanco
1 balde de Kikkoman
1 gyozas de pollo
1 camarón
1 cerdo

Feria:
1 kg tomate
1 kg maracuyá
1 kg frutilla
1 saco papas de La Serena
15 cebollín
4 choclos enteros
1 kg cebolla morada
1 kg camote
1 kilo zanahoria
2 cabezas de ajo
3 morrón rojo
1 kilo caluga de carne
3 display azúcar
4 champiñón en lata
1/4 kilo merkén
1/4 ajo en polvo
1 Ajinomoto
3 kilos sal
10 Nova
2 chispero
6 virutilla
2 pack esponja lavaloza
2 cloro gel
1 lavaloza
1 Clorox
4 servilletas
2 Poet
1 pack Confort

Mamá Pilar:
5 kg pulpo

Otros:
1 caja palta

DPS o J.O:
Envase de gohan
Envase de 2
Pocillos de loza
1 rollo bolsas para salsas
1 bolsa basura grande
1 caja rollos para impresora
3 paños para trapear
```

# 📘 Documentación Técnica - Calculadora Simple

## Índice
1. [Descripción General](#descripción-general)
2. [Estructura HTML](#estructura-html)
3. [Estilos CSS](#estilos-css)
4. [Funcionalidad JavaScript](#funcionalidad-javascript)
5. [Guía de Mantenimiento](#guía-de-mantenimiento)
6. [Ejercicios Propuestos](#ejercicios-propuestos)
7. [Glosario de Conceptos](#glosario-de-conceptos)
8. [Recursos Adicionales](#recursos-adicionales)

---

## Descripción General

### Propósito
Aplicación web de calculadora simple que realiza operaciones matemáticas básicas (suma, resta, multiplicación, división) en tiempo real, sin necesidad de botón de envío.

### Características Principales
- ✅ Cálculo automático en tiempo real
- ✅ Soporte para números decimales
- ✅ Validación de división por cero
- ✅ Interfaz moderna con gradientes y animaciones
- ✅ Diseño responsive (adaptable a móviles)
- ✅ UX intuitiva sin necesidad de instrucciones

### Tecnologías Utilizadas
- **HTML5**: Estructura semántica
- **CSS3**: Estilos modernos con gradientes y transiciones
- **JavaScript Vanilla**: Lógica sin dependencias externas

---

## Estructura HTML

### Metadatos Esenciales

#### Charset UTF-8
```html
<meta charset="UTF-8">
```
- **Propósito**: Define la codificación de caracteres UTF-8
- **Importancia**: Permite usar tildes, ñ, emojis y caracteres especiales
- **Sin esto**: Los caracteres especiales aparecerían como símbolos extraños

#### Viewport
```html
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```
- **Propósito**: Configuración responsive para dispositivos móviles
- **Componentes**:
  - `width=device-width`: El ancho de la página = ancho del dispositivo
  - `initial-scale=1.0`: Zoom inicial al 100% (sin ampliación)
- **Sin esto**: La página se vería muy pequeña en móviles

### Jerarquía de Elementos

```
├── body (contenedor principal)
│   └── div.calculadora (contenedor de la calculadora)
│       ├── h1 (título)
│       ├── div.campo × 3 (campos de entrada)
│       │   ├── label (etiqueta descriptiva)
│       │   └── input/select (campo de entrada)
│       └── div.campo-resultado (campo de resultado)
│           ├── label
│           └── input (solo lectura)
```

### Tipos de Input

| Tipo | Elemento | Propósito | Atributos Clave |
|------|----------|-----------|-----------------|
| `type="number"` | Primer número | Acepta solo números | `step="any"` permite decimales |
| `type="number"` | Segundo número | Acepta solo números | `step="any"` permite decimales |
| `<select>` | Operación | Menú desplegable | Contiene `<option>` |
| `type="text"` | Resultado | Muestra resultado | `readonly` no editable |

### Atributos Importantes

#### Conexión `for` y `id`
```html
<label for="numero1">Primer número:</label>
<input id="numero1">
```
**Ventaja**: Al hacer clic en el label, se selecciona el input automáticamente

#### Atributo `step`
- `step="1"`: Solo enteros
- `step="0.01"`: Hasta centavos
- `step="any"`: Cualquier decimal

#### Placeholder
Texto de ayuda que desaparece al escribir

---

## Estilos CSS

### Reset CSS

```css
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}
```

- **Propósito**: Elimina estilos predeterminados del navegador
- **Importancia**: Garantiza consistencia entre Chrome, Firefox, Safari, etc.
- **`box-sizing: border-box`**: Incluye padding y border en el width total

### Sistema de Layout - Flexbox

```css
body {
    display: flex;
    justify-content: center;
    align-items: center;
    min-height: 100vh;
}
```

**Componentes del Flexbox**:
- `display: flex`: Activa el sistema Flexbox
- `justify-content: center`: Centra horizontalmente
- `align-items: center`: Centra verticalmente
- `min-height: 100vh`: Altura mínima = 100% de la pantalla visible

**Resultado**: La calculadora aparece perfectamente centrada en cualquier pantalla

### Gradientes Lineales

```css
background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
```

**Anatomía del Gradiente**:
1. `135deg`: Ángulo diagonal (↘)
2. `#667eea 0%`: Color inicial (morado claro) al principio
3. `#764ba2 100%`: Color final (morado oscuro) al final

**Alternativas**:
- `90deg`: Vertical de arriba a abajo
- `180deg`: Horizontal de izquierda a derecha
- `radial-gradient()`: Gradiente circular

### Sombras (box-shadow)

```css
box-shadow: 0 20px 60px rgba(0, 0, 0, 0.3);
```

**Valores explicados**:
1. `0`: Desplazamiento horizontal (0 = centrado)
2. `20px`: Desplazamiento vertical (hacia abajo)
3. `60px`: Difuminado (qué tan suave es la sombra)
4. `rgba(0, 0, 0, 0.3)`: Color negro con 30% de opacidad

**Efecto**: Sombra suave que da profundidad 3D

### Transiciones

```css
transition: all 0.3s ease;
```

**Componentes**:
- `all`: Anima todas las propiedades que cambien
- `0.3s`: Duración de 0.3 segundos
- `ease`: Aceleración suave (lento-rápido-lento)

**Alternativas de timing**:
- `linear`: Velocidad constante
- `ease-in`: Empieza lento
- `ease-out`: Termina lento

### Estados Interactivos

#### :focus
Cuando el usuario selecciona un campo:
```css
input:focus {
    border-color: #667eea;
    box-shadow: 0 0 0 3px rgba(102, 126, 234, 0.1);
}
```

#### :hover
Cuando el mouse pasa sobre un elemento:
```css
nav a:hover {
    background: rgba(255,255,255,0.2);
    transform: translateY(-2px);
}
```

### Unidades de Medida

| Unidad | Tipo | Ejemplo | Uso Recomendado |
|--------|------|---------|-----------------|
| `px` | Absoluta | `20px` | Bordes, sombras |
| `rem` | Relativa | `1.5rem` | Fuentes, espaciados |
| `%` | Relativa | `100%` | Anchos responsivos |
| `vh` | Viewport | `100vh` | Alturas de pantalla completa |

**rem vs px**:
- `1rem` = tamaño de fuente base (normalmente 16px)
- Usar rem permite ajuste global cambiando un solo valor

---

## Funcionalidad JavaScript

### 1. Obtención de Referencias al DOM

```javascript
const num1Input = document.getElementById('numero1');
```

**Métodos de selección**:
- `getElementById('id')`: Más rápido, solo por ID
- `querySelector('.clase')`: Más flexible, acepta selectores CSS
- `querySelectorAll('.clase')`: Selecciona múltiples elementos

**Constantes vs Variables**:
- `const`: No puede cambiar (referencias a elementos)
- `let`: Puede cambiar (variables que se reasignan)
- `var`: Antiguo, evitar en código moderno

### 2. Función Principal - calcular()

#### Paso 1: Obtener y Convertir Valores

```javascript
const num1 = parseFloat(num1Input.value);
```

**parseFloat()**: Convierte texto a número decimal
- Input: `"3.14"` (string)
- Output: `3.14` (number)

**Alternativas**:
- `parseInt()`: Solo números enteros
- `Number()`: Conversión más estricta

#### Paso 2: Validaciones

**Validación 1: Números válidos**
```javascript
if (isNaN(num1) || isNaN(num2)) {
    resultadoInput.value = '';
    return;
}
```

**isNaN()**: "is Not a Number"
- `isNaN(5)` → `false` (5 es un número)
- `isNaN("abc")` → `true` ("abc" no es un número)

**Operador OR (`||`)**:
- `true || false` → `true`
- Solo se necesita que UNA condición sea verdadera

**return**: Sale de la función inmediatamente

**Validación 2: Operación seleccionada**
```javascript
if (!operacion) {
    resultadoInput.value = '';
    return;
}
```

**`!operacion`**: NOT operador
- Si operacion es `""` (vacío), `!operacion` es `true`

#### Paso 3: Switch Statement

```javascript
switch(operacion) {
    case 'suma':
        resultado = num1 + num2;
        break;
    // ...
}
```

**Ventajas del switch**:
- Más legible que múltiples if-else
- Ideal para comparar una variable con múltiples valores fijos

**break**: Previene "fall-through"
- Sin break, ejecutaría los siguientes casos también

**Validación especial - División por cero**:
```javascript
if (num2 === 0) {
    resultadoInput.value = 'Error: División por cero';
    return;
}
```

**`===` vs `==`**:
- `===`: Compara valor Y tipo (estricto)
- `==`: Compara solo valor (convierte tipos)
- **Recomendación**: Siempre usar `===`

### 3. Event Listeners

```javascript
num1Input.addEventListener('input', calcular);
```

**Tipos de eventos**:
- `'input'`: Se dispara mientras escribes (en tiempo real)
- `'change'`: Se dispara al terminar de editar
- `'click'`: Se dispara al hacer clic

**Callback sin paréntesis**:
- ✅ Correcto: `calcular` (pasa la función)
- ❌ Incorrecto: `calcular()` (ejecuta la función inmediatamente)

### Flujo de Ejecución Completo

```
Usuario escribe "5" en primer input
    ↓
Evento 'input' se dispara
    ↓
calcular() se ejecuta
    ↓
Obtiene valores: num1=5, num2=vacío
    ↓
Validación falla (num2 no es número)
    ↓
Limpia resultado y termina
    ↓
Usuario escribe "3" en segundo input
    ↓
Evento 'input' se dispara nuevamente
    ↓
calcular() se ejecuta
    ↓
Obtiene valores: num1=5, num2=3
    ↓
Validación pasa
    ↓
Usuario selecciona "suma"
    ↓
Evento 'change' se dispara
    ↓
calcular() se ejecuta
    ↓
switch entra en case 'suma'
    ↓
resultado = 5 + 3 = 8
    ↓
Muestra "8" en campo de resultado
```

---

## Guía de Mantenimiento

### Modificaciones Comunes

#### Cambiar Colores del Tema

**Ubicación**: CSS, múltiples lugares

```css
/* Buscar y reemplazar estos valores: */
#667eea  →  TU_COLOR_CLARO
#764ba2  →  TU_COLOR_OSCURO
```

**Recomendación**: Usar variables CSS para facilitar cambios
```css
:root {
    --color-primario: #667eea;
    --color-secundario: #764ba2;
}

body {
    background: linear-gradient(135deg, var(--color-primario), var(--color-secundario));
}
```

#### Añadir Nueva Operación

**Paso 1**: Añadir opción en HTML
```html
<option value="potencia">⚡ Potencia</option>
```

**Paso 2**: Añadir caso en JavaScript
```javascript
case 'potencia':
    resultado = Math.pow(num1, num2);
    break;
```

#### Limitar Decimales en Resultado

```javascript
resultadoInput.value = resultado.toFixed(2);
```
- `toFixed(2)`: Redondea a 2 decimales
- Ejemplo: `5.6789` → `"5.68"`

### Errores Comunes y Soluciones

| Error | Causa | Solución |
|-------|-------|----------|
| Resultado no aparece | Event listener mal configurado | Verificar que calcular no tenga `()` |
| No acepta decimales | Falta `step="any"` | Añadir atributo en inputs |
| Estilos no se aplican | Selector CSS incorrecto | Verificar nombres de clases/IDs |
| División por cero no detectada | Usar `==` en lugar de `===` | Cambiar a comparación estricta |

---

## Ejercicios Propuestos

### Nivel Básico (Principiantes)

#### Ejercicio 1: Botón Limpiar
**Objetivo**: Añadir un botón que reinicie todos los campos

**Pistas**:
```javascript
// HTML
<button onclick="limpiar()">Limpiar</button>

// JavaScript
function limpiar() {
    num1Input.value = '';
    num2Input.value = '';
    operacionSelect.value = '';
    resultadoInput.value = '';
}
```

#### Ejercicio 2: Cambiar Colores
**Objetivo**: Personalizar el esquema de colores

**Temas sugeridos**:
- Azul oceánico: `#4facfe` → `#00f2fe`
- Verde naturaleza: `#43e97b` → `#38f9d7`
- Rosa atardecer: `#fa709a` → `#fee140`

#### Ejercicio 3: Historial Simple
**Objetivo**: Mostrar la última operación realizada

**Estructura**:
```html
<div id="historial"></div>

<script>
function mostrarHistorial(op, res) {
    document.getElementById('historial').textContent = 
        `Última operación: ${op} = ${res}`;
}
</script>
```

### Nivel Intermedio

#### Ejercicio 4: Más Operaciones
**Operaciones a añadir**:
- Potencia: `Math.pow(num1, num2)`
- Raíz cuadrada: `Math.sqrt(num1)`
- Módulo (resto): `num1 % num2`
- Porcentaje: `(num1 * num2) / 100`

#### Ejercicio 5: Validación de Rango
**Objetivo**: Limitar números entre -1000 y 1000

```javascript
if (num1 < -1000 || num1 > 1000) {
    resultadoInput.value = 'Error: Número fuera de rango';
    return;
}
```

#### Ejercicio 6: Formatear Resultado
**Objetivo**: Mostrar resultado con separadores de miles

```javascript
resultado = resultado.toLocaleString('es-ES', {
    minimumFractionDigits: 2,
    maximumFractionDigits: 2
});
// 1234.5 → "1.234,50"
```

### Nivel Avanzado

#### Ejercicio 7: Historial Completo con LocalStorage
**Objetivo**: Guardar últimas 10 operaciones, persiste al recargar

```javascript
// Guardar en localStorage
let historial = JSON.parse(localStorage.getItem('historial')) || [];
historial.unshift({operacion: 'suma', num1: 5, num2: 3, resultado: 8});
historial = historial.slice(0, 10); // Solo últimas 10
localStorage.setItem('historial', JSON.stringify(historial));

// Recuperar al cargar
window.addEventListener('load', () => {
    let historial = JSON.parse(localStorage.getItem('historial')) || [];
    mostrarHistorial(historial);
});
```

#### Ejercicio 8: Modo Científico
**Funciones a implementar**:
- Trigonométricas: `Math.sin()`, `Math.cos()`, `Math.tan()`
- Logaritmos: `Math.log()`, `Math.log10()`
- Exponencial: `Math.exp()`

#### Ejercicio 9: Teclado Virtual
**Objetivo**: Crear botones numéricos en pantalla

```html
<div class="teclado">
    <button onclick="agregarNumero('1')">1</button>
    <button onclick="agregarNumero('2')">2</button>
    <!-- ... -->
</div>
```

#### Ejercicio 10: Tema Oscuro
**Objetivo**: Toggle entre modo claro y oscuro

```javascript
function toggleTema() {
    document.body.classList.toggle('tema-oscuro');
    localStorage.setItem('tema', 
        document.body.classList.contains('tema-oscuro') ? 'oscuro' : 'claro'
    );
}

// CSS
.tema-oscuro {
    --fondo: #1a1a1a;
    --texto: #ffffff;
    --acento: #667eea;
}
```

---

## Glosario de Conceptos

### HTML

**Elemento Semántico**: Etiqueta que describe su contenido  
Ejemplo: `<header>`, `<nav>`, `<section>` vs `<div>`

**Atributo**: Información adicional en una etiqueta  
Formato: `<input type="number" id="num1">`

**Selector de ID**: Identificador único precedido por #  
Uso: `getElementById('nombre')` o CSS `#nombre`

**Selector de Clase**: Identificador reutilizable precedido por .  
Uso: `querySelector('.campo')` o CSS `.campo`

### CSS

**Box Model**: Modelo de caja (margin → border → padding → content)

**Flexbox**: Sistema de layout unidimensional (fila o columna)

**Grid**: Sistema de layout bidimensional (filas y columnas)

**Pseudo-clase**: Estado especial de un elemento (`:hover`, `:focus`)

**Pseudo-elemento**: Parte específica de un elemento (`::before`, `::after`)

**Cascada**: Orden de prioridad de estilos  
Prioridad: inline > ID > clase > etiqueta

**Especificidad**: Qué tan específico es un selector  
Más específico = mayor prioridad

### JavaScript

**Variable**: Contenedor para almacenar datos  
`let nombre = "Juan"`

**Constante**: Variable que no cambia  
`const PI = 3.14159`

**Función**: Bloque de código reutilizable
```javascript
function sumar(a, b) {
    return a + b;
}
```

**Parámetro**: Variable en la definición de función  
`function saludar(nombre) { ... }`

**Argumento**: Valor pasado al llamar función  
`saludar("María")`

**Callback**: Función pasada como argumento  
`addEventListener('click', miFuncion)`

**Evento**: Acción del usuario (click, input, change)

**DOM**: Document Object Model - representación del HTML en JavaScript

**parseFloat()**: Convierte string a número decimal

**isNaN()**: Verifica si un valor NO es un número

**Operador ternario**: if-else abreviado  
`resultado = (num > 0) ? "positivo" : "negativo"`

**Template literals**: Strings con variables integradas  
``texto ${variable}``

### Programación General

**Algoritmo**: Secuencia de pasos para resolver un problema

**Validación**: Verificar que los datos sean correctos

**Debugging**: Proceso de encontrar y corregir errores

**Responsive Design**: Diseño que se adapta a diferentes pantallas

**UX (User Experience)**: Experiencia del usuario

**UI (User Interface)**: Interfaz de usuario

**Refactoring**: Mejorar el código sin cambiar funcionalidad

---

## Recursos Adicionales

### Documentación Oficial
- **MDN Web Docs**: https://developer.mozilla.org/es/
- **W3Schools**: https://www.w3schools.com/
- **Can I Use**: https://caniuse.com/ (compatibilidad navegadores)

### Herramientas Útiles
- **CodePen**: Editor online para probar código
- **VS Code**: Editor de código recomendado
- **Chrome DevTools**: Herramientas de desarrollo del navegador

### Próximos Pasos
1. Completar ejercicios básicos
2. Estudiar Flexbox y Grid en profundidad
3. Aprender sobre manipulación del DOM
4. Explorar APIs del navegador (localStorage, fetch)
5. Introducirse en frameworks (React, Vue)

---

**Versión**: 1.0  
**Fecha**: Enero 2026  
**Autor**: Material educativo para estudiantes de desarrollo web  
**Licencia**: Uso educativo libre
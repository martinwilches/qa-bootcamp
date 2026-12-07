# Fundamentos teoricos de las pruebas de software

## Que es Quality Assurance (QA)

(Aseguramiento de la calidad) es el conjunto de actividades y procesos orientados a prevenir problemas y asegurar que el desarrollo de un producto cumpla los estandares y requisitos de calidad establecidos.

QA busca que la calidad se construya durante el proceso de desarrollo, no solamente cuando el producto esta terminado.

## Que es Quality Control (QC)

(Control de calidad) consiste en evaluar el producto para comprobar si cumple los requisitos de calidad.

Ejemplo:

El equipo recibe una aplicacion terminada y verifica:

- Si permite iniciar sesion
- Si registra usuarios correctamente
- Si calcula correctamente los precios
- Si muestra los mensajes de error adecuados

QC se concentra en evaluar el producto y detectar problemas.

## Que es software testing

(Pruebas de software) es el proceso de evaluar un sistema, aplicacion o componente para comprobar su comportamiento, identificar defectos y obtener informacion sobre su calidad.

Ejemplo:

Se esta probando un formulario de registro en el cual se introduce:

| Campo | Valor |
| ----- | ----- |
| Nombre | Carlos |
| Correo | carlos@gmail.com |
| Contrasena | Test1234 |
| Confirmar contrasena | Test1234 |

Se presiona el boton de registro.

__Resultado esperado:__ El sistema crea la cuenta y muestra una confirmacion

__Resultado obtenido:__ La aplicacion muestra un error inesperado

Se ha encontrado un posible defecto que se debe investigar y documentar.

```
QA - Mejorar procesos y evitar defectos
QC - Evaluar si el producto cumple lo esperado
Testing - Ejecutar pruebas e investigar resultados
```

### Porque es importante realizar pruebas

Una aplicacion de comercio electronico tiene un error de calculo de los precios.

Un producto cuesta $ 10.000 y tiene un descuento del 20%.

El resultado correcto es: 100.000 - (100.000 *  0.20) = 80.000

Si la aplicacion muestra un valor distinto

- El cliente podria abandonar la compra
- La empresa podria perder dinero
- Podrian generarse reclamaciones
- La reputacion de la empresa podria verse afectada

El testing ayudar a identificar estos problemas antes de que afecten a los usuarios.

### QA Engineer

QA significa _Quality Assurance_ o aseguramiento de la calidad.

Un QA engineer participa en actividades destinadas a prevenir defectos y mejorar la calidad del software durante su desarrollo.

Un QA debe:

- Comprender los requisitos
- Identificar riesgos
- Analizar comportamientos esperados
- Disenar pruebas
- Ejecutar pruebas
- Documentar resultados
- Reportar defectos
- Verificar correcciones
- Evaluar posibles impactos
- Colaborar con desarrolladores y otros integrantes del equipo

#### Ejemplo de trabajo real

Una empresa desarrolla una funcionalidad de inicio de sesion

```
# Requerimiento

El usuario debe poder iniciar sesion utilizando un correo electronico y contrasena validos.

# Trabajo del QA

1. Analizar el requerimiento y sus condiciones
2. Identificar escenarios positivos y negativos
3. Disenas casos de prueba
4. Ejecutar las pruebas
5. Documentar los resultados
6. Reportar defectos encontrados
7. Verificar las correcciones
```

### Diferencias entre QA, QC y testing

| Concepto | Significado | Enfoque |
| -------- | ----------- | ------- |
| QA | Quality Assurance | Prevenir defectos |
| QA | Quality Control | Evaluar la calidad del producto |
| Testing | Pruebas de software | Ejecutar pruebas para encontrar errores


### Porque es importante el testing

Una aplicacion bancaria permite transferir dinero.

Que sucederia si:

- Se transfiere el doble de dinero
- Se descuenta el dinero pero no llega al destinatario
- Se permite transferir dinero sin autorizacion
- Se procesa 2 veces una misma transferencia
- Se pierde el historial de transacciones

El testing no es una etapa decorativa en el desarrollo, es una actividad escencial para reducir riesgos.

### Los 7 principios fundamentales del testing

#### 01 Las pruebas muestran la presencia de defectos

Testing puede demostrar que existen errores, pero no garantizar que no quede ninguno. _Ejemplo:_ probar 100 operaciones exitosas no demuestra que todas las operaciones posibles funcionen.

#### 02 Las pruebas exhaustivas son imposibles

No podemos probar todas las combinaciones posibles de entradas, usuarios y condiciones. _Ejemplo:_ una aplicacion con miles de combinaciones de busqueda requiere priorizar pruebas.

#### 03 Las pruebas tempranas ahorran tiempo y dinero

Detectar un defecto durante el analisis puede ser mucho mas barato que encontrarlo despues de produccion.

#### 04 Agrupacion de defectos

Una pequena cantidad de modulos suele concentrar una proporcion importante de defectos. _Ejemplo:_ el modulo de pagos puede presentar mas problemas que una seccion informativa.

#### 05 Paradoja del pesticida

Repetir exactamente las mismas pruebas puede dejar de encontrar defectos nuevos. Es necesario revisar y ampliar escenarios.

#### 06 Las pruebas dependen del contexto

No se prueba igual una calculadora que una aplicacion bancaria o un software medico.

#### 07 Falacia de ausencia de errores

Un software sin defectos conocidos puede ser inutil si no se resuelve las necesidades del usuario.

> Un buen QA no busca solamente que el software no tenga errores, busca que el software haga correctamente lo que necesita hacer el usuario.

### Que habilidades necesita un QA Junior

__Habilidades tecnicas__

- Fundamentos de testing
- Diseno de casos de prueba
- Documentacion
- SQL
- API Testing
- Jira
- Navegadores y DevTools
- Conocimientos basicos de programacion

__Habilidades no tecnicas__

- Pensamiento analitico
- Atencion al detalle
- Comunicacion
- Capacidad de investigacion
- Organizacion
- Resolucion de problemas
- Trabajo en equipo

### Pruebas exploratorias

Una prueba exploratoria consiste en investigar una aplicacion mientras se aprende su comportamiento y se disenan nuevas pruebas.
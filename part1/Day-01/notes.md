# Software testing

## Que es software testing

Proceso de evaluar un sistema, aplicacion o componente para comprobar si cumple con los requisitos establecidos y detectar posibles defectos.

Por ejemplo, en una empresa que desarrolla una tienda virtual, el usuario deberia poder:

- Registrarse
- Iniciar sesion
- Consultar productos
- Agregar productos al carrito
- Realizar compras
- Consultar sus pedidos

El desarrollador construye esas funcionalidades, el QA evalua que funcionen correctamente, si cumplen con las expectativas y si existenm problemas que puedan afectar a los usuarios.

Por ejemplo:

__Un usuario agrega un producto que cuesta $ 100.000 al carrito de compras__

El sistema deberia mostrar:

- Precio del producto: $ 100.000
- Cantidad: 1
- Subtotal: $ 100.000

Si el sistema muestra $ 10.000, existe un comportamiento incorrecto que debe investigarse y documentarse.

La funcion del testing es encontrar problemas antes de que afecten a los usuarios finales.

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
# Taller de TDD - Pruebas Unitarias

Este taller complementa el trabajo realizado en Docker, pero ahora enfocado en la **calidad del código** mediante **Pruebas Unitarias** y **Desarrollo Guiado por Pruebas (TDD)** sobre una arquitectura de tipo **Clean Architecture**.

El objetivo principal es garantizar que las **reglas de negocio** del dominio estén bien definidas, probadas y documentadas, sin depender de frameworks ni de infraestructura externa.

---

## Objetivos del taller

- Diseñar pruebas unitarias que validen el **comportamiento del dominio** (reglas de negocio).
- Aplicar el ciclo **TDD (Red → Green → Refactor)** de manera disciplinada.
- Usar el patrón **AAA (Arrange – Act – Assert)** para que las pruebas sean claras y legibles.
- Definir **clases de equivalencia** y **valores límite** para cubrir casos válidos, inválidos y de borde.
- Expresar las pruebas en lenguaje cercano al negocio usando **Given – When – Then (BDD)**.
- Medir la calidad de las pruebas mediante **cobertura de código** (JaCoCo).

---

## Creación del proyecto y configuración de pruebas

El taller inicia creando un proyecto Java con **Maven**, utilizando un arquetipo sencillo.  
Sobre este proyecto se realiza:

- Configuración del `pom.xml` para:
  - Usar una versión específica de Java (por ejemplo 8).
  - Incluir **JUnit 4** como framework de pruebas.
  - Agregar el plugin **Surefire**, que es el encargado de ejecutar las pruebas unitarias.

Una vez configurado el proyecto, se comprueba que todo está correcto ejecutando los comandos de Maven para compilar y correr las pruebas.  
Cuando la configuración es correcta, Maven muestra un **“BUILD SUCCESS”** y las pruebas de ejemplo se ejecutan sin errores.

> 🖼️ **Aquí debes insertar la captura de pantalla de la tarea realizada**  
> Es la imagen donde se ve:
> - el proyecto en Visual Studio Code,
> - el archivo `pom.xml` abierto,
> - y en la terminal el comando `mvn clean test` finalizando en verde con el mensaje “BUILD SUCCESS”.
>
> En Markdown podría verse así (adaptado al nombre y ruta que uses):
>
> `![Ejecución de pruebas con Maven](images/tdd-mvn-clean-test.png)`

---

## Estructura de la aplicación (Arquitectura Limpia simplificada)

El proyecto se organiza separando claramente el **dominio** de las **pruebas**:

- En la parte de **dominio** se encuentran:
  - Los modelos básicos (persona, género, resultado del registro).
  - El servicio central de la registraduría, responsable de decidir si una persona puede o no ser registrada como votante.

- En la parte de **pruebas** se concentran:
  - Las clases de prueba que verifican el comportamiento del servicio principal.
  - Cada prueba representa una regla de negocio o escenario concreto.

Esta separación permite que las reglas de negocio se puedan probar sin necesidad de base de datos, ni servicios externos, ni dependencias innecesarias.

---

## Caso de estudio: “Registraduría”

El dominio del taller gira en torno a la **registraduría**, encargada de registrar votantes para unas elecciones.  
A partir de este contexto se definen varias reglas:

- Solo se registran **votantes válidos**.
- Una persona se identifica por un **número de documento** y no puede haber duplicados.
- Personas **muertas** no pueden votar.
- La **edad** también influye: hay límites para menores y edades inválidas.

Sobre estas reglas se construyen tanto el código del dominio como las pruebas unitarias.

---

## Ciclo TDD: Red → Green → Refactor

El taller sigue explícitamente el ciclo clásico de TDD:

1. **Red (Rojo)**  
   - Se escribe primero una **prueba unitaria nueva** que describe una regla de negocio.  
   - Como la lógica aún no existe (o está incompleta), la prueba **falla**.

2. **Green (Verde)**  
   - Se implementa la **mínima lógica necesaria** para que la prueba pase.  
   - El objetivo no es que el código quede perfecto, sino que sea correcto para ese caso.

3. **Refactor**  
   - Con todas las pruebas en verde, se **mejora el código**:  
     - Se eliminan duplicaciones.  
     - Se mejoran nombres.  
     - Se ordenan condiciones y se extraen constantes.  
   - Durante el refactor es clave que las pruebas sigan pasando, lo que da confianza en los cambios.

Este ciclo se repite varias veces: cada nueva regla (por ejemplo, “rechazar personas muertas”, “rechazar menores de edad”, “detectar duplicados”) comienza con una prueba nueva en rojo.

---

## Patrón AAA (Arrange – Act – Assert)

Todas las pruebas se escriben con el patrón **AAA**, que divide el método de prueba en tres partes claras:

- **Arrange (Preparar)**  
  Se crean los objetos necesarios (por ejemplo, una persona con cierta edad y estado) y se configura el servicio que se quiere probar.

- **Act (Actuar)**  
  Se invoca el método que estamos probando (el registro de votantes).

- **Assert (Afirmar)**  
  Se verifica que el resultado devuelto coincide con lo esperado (por ejemplo, “válido”, “muerto”, “menor de edad”, etc.).

Este patrón ayuda a que cualquiera que lea la prueba pueda entender rápidamente:
- qué contexto se está simulando,
- qué acción se está realizando,
- y qué comportamiento se está comprobando.

---

## Clases de equivalencia y valores límite

Antes de escribir todas las pruebas, se analizan las **entradas posibles** al sistema y se agrupan en **clases de equivalencia**:

- Rangos de **edad**:
  - Edades claramente inválidas (negativas o demasiado grandes).
  - Menores de edad.
  - Adultos válidos.
- Estados de **vida**:
  - Personas vivas.
  - Personas muertas.
- Estados del **documento de identidad**:
  - Identificadores no válidos (cero, negativos).
  - Identificadores duplicados.
  - Identificadores únicos.

Para cada clase se eligen uno o pocos **valores representativos**, poniendo atención en los **bordes** (por ejemplo, edad 17, 18, 120, 121).  
Estos valores límite son donde más errores suelen aparecer y por eso se prueban explícitamente.

---

## BDD y redacción de escenarios

Las pruebas no solo se expresan en términos técnicos, sino que también se describen en forma de **escenarios** usando la estructura:

- **Given (Dado)**: situación inicial del dominio (por ejemplo, “Dado que existe una persona viva de 17 años…”).
- **When (Cuando)**: la acción que se realiza (“Cuando intento registrarla…”).
- **Then (Entonces)**: el resultado esperado (“Entonces el resultado debe ser ‘menor de edad’”).

Esta forma de escribir los casos aproxima el lenguaje de los tests al **lenguaje de negocio**, facilitando la comunicación entre desarrolladores, docentes y compañeros.

---

## Cobertura de código y JaCoCo

Como parte del taller se incorpora una herramienta de **cobertura de código** (JaCoCo):

- Se configura como plugin de Maven.
- Tras ejecutar las pruebas, se genera un reporte HTML.
- El reporte indica qué partes del código del dominio están siendo ejercitadas por las pruebas y cuáles no.

El objetivo acordado es alcanzar un porcentaje de cobertura alto (por ejemplo, **≥ 80%**), especialmente en el paquete que contiene la lógica de registro.

---

## Resumen del Taller de TDD

En este taller se aplicaron de forma integrada:

- **TDD** para guiar la construcción del código a partir de pruebas.
- **AAA** para dar claridad y estructura a cada prueba unitaria.
- **Clases de Equivalencia y Valores Límite** para diseñar casos robustos sin explotar en número de pruebas.
- **BDD (Given–When–Then)** para conectar las reglas de negocio con la validación automatizada.
- **Cobertura de código** como métrica objetiva para evaluar el alcance de las pruebas.

Todo esto orientado a desarrollar un dominio más **confiable**, **entendible** y **fácil de mantener**.
<img width="1600" height="888" alt="image" src="https://github.com/user-attachments/assets/9a150427-3c55-457c-adcc-36d795a033bd" />

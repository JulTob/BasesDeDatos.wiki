
# FUNDAMENTOS DE BASES DE DATOS

Los datos, por sí solos, no dicen nada. Son apuntes sueltos, números, símbolos, registros aislados. La información aparece solo cuando esos datos se organizan, se relacionan y se interpretan dentro de un contexto. 

Un mismo dato puede ser irrelevante o crucial según cómo se conecte con otros y para qué pregunta se utilice. Por eso, una base de datos no trata simplemente de “guardar cosas”, sino de transformar datos dispersos en información coherente, consistente y útil a lo largo del tiempo. 

Sin estructura, reglas y relaciones, los datos existen. Pero con ellas, empiezan a significar algo.

Un programa puede empezar guardando datos en archivos, variables o estructuras internas, y funcionar bien al principio. Pero en cuanto crece (más usuarios, más datos, más tiempo...) aparecen los problemas: 
- incoherencias, 
- duplicados, 
- errores difíciles de rastrear 
- y cambios que rompen todo lo anterior. 

Sin una base de datos, los programas no pueden **mantenerlos coherentes, consistentes y fiables a lo largo del tiempo**. 

La base de datos es la memoria organizada que permite que un sistema crezca sin perder el control.


# Base de Datos

Una base de datos es un sistema diseñado para gestionar grandes volúmenes de datos de forma organizada y eficiente. 

### Permite operaciones sobre los datos.
Proporciona mecanismos para crear la información, modificarla, consultarla y proteger su coherencia a lo largo del tiempo. 

### Recupera y presenta la información
Gracias a una estructura bien definida y a reglas claras de acceso e integridad, una base de datos permite que múltiples aplicaciones y usuarios trabajen sobre los mismos datos sin conflictos, asegurando que la información sea fiable, consistente y accesible cuando se necesita.


| <h3>Base de datos</h3> |
|-------------|
| Colección estructurada de datos.|
| Representa una parte del mundo real (el *minimundo*) |
| Permanece en el tiempo (*persistencia*) |
| Puede ser consultada y modificada de forma controlada y automática |
| Es independiente de las aplicaciones que la usan. |



# Funciones sobre los datos

Todo sistema de información, y en particular toda base de datos, existe para **realizar operaciones sobre los datos**. 

Estas funciones no son exclusivas de las bases de datos modernas. Lo que hace una base de datos es **formalizarlas, automatizarlas y garantizar que se realicen de forma coherente y fiable**.

## **Funciones mínimas:**

####  **⎆ Recogida**  
> Es el punto de entrada de los datos al sistema. Consiste en capturar información del mundo real: formularios, sensores, registros manuales, ficheros externos, APIs, etc.  
> En esta fase los datos suelen ser **crudos**, incompletos o incluso incorrectos. La base de datos no “entiende” todavía su significado, pero sí debe asegurar que llegan con un formato mínimo aceptable.

#### **⚙︎ Procesamiento (transformación)**  
> Una vez recogidos, los datos rara vez se almacenan tal cual. Se transforman: se limpian, se validan, se normalizan, se calculan nuevos valores o se relacionan con datos ya existentes.  
> Aquí es donde los datos empiezan a adquirir **estructura y coherencia**, y donde se imponen reglas que reflejan el modelo del mundo que queremos representar.

#### **⌂ Almacenamiento**  
> Es la función de persistencia. Los datos procesados se guardan de forma estable para que sobrevivan al tiempo, a cierres del sistema o a fallos.  
> El almacenamiento no es solo “guardar”: implica decidir **cómo** se organizan los datos, qué relaciones existen entre ellos y qué restricciones deben cumplirse para que sigan siendo válidos en el futuro.

#### **⏏︎ Recuperación**  
> Consiste en acceder a los datos almacenados cuando se necesitan. Puede ser una consulta simple o una búsqueda compleja que combine múltiples tablas, filtros y condiciones.  
> Una base de datos debe permitir recuperar la información **de forma eficiente, precisa y consistente**, incluso cuando el volumen de datos es grande o hay muchos usuarios accediendo a la vez.

#### **⎙ Presentación**  
> Es la fase final del ciclo. Los datos recuperados se transforman en información comprensible: tablas, informes, gráficos, respuestas a aplicaciones o servicios externos.  
> Aquí los datos vuelven a “salir” del sistema, ya organizados y con significado, listos para apoyar una decisión, mostrar un estado o alimentar otro proceso.

En conjunto, estas funciones describen el **ciclo completo de vida del dato** dentro de un sistema. Una base de datos no se define solo por almacenar información, sino por **coordinar todas estas etapas de manera segura, estructurada y repetible**.
	

| <h3>Minimundo:</h3> |
|----------------------|
| Representación parcial y simplificada del mundo real que nos interesa modelar.
Una abstracción intencionada: se seleccionan solo los objetos, propiedades y relaciones que son relevantes para el problema que se quiere resolver. 
Por ejemplo, en una base de datos de una universidad, el minimundo puede incluir estudiantes, asignaturas y matrículas, pero no el color de las paredes del aula.
Marca qué datos existen, qué significan y qué reglas deben cumplir, y sirve como puente entre la realidad que observamos y el modelo lógico que construiremos en la base de datos. |

| <h3>**Persistencia**</h3> |
|------|
| Capacidad de los datos para mantenerse más allá de la ejecución de los programas. |

Los datos no desaparecen cuando se cierra una aplicación.
Este requisito obliga a introducir mecanismos de control, integridad y consistencia.

#  Software de Gestión de Bases de Datos
> SGBD

Un Sistema de Gestión de Bases de Datos (SGBD) es el software que actúa como intermediario entre los datos y los usuarios o aplicaciones, imponiendo orden, reglas y garantías allí donde el acceso directo sería caótico.

Su funcionamiento puede entenderse como un ciclo básico: 
1. La definición de la estructura de los datos (Lenguaje de Definición de Datos, LDD), donde se decide qué existe, cómo se organiza y qué significado tiene.
2. La manipulación (Lenguaje de Manipulación de Datos, LMD), que permite insertar, consultar, actualizar y eliminar información de forma controlada
3. Las restricciones de integridad, que aseguran que los datos sigan siendo coherentes con el modelo del mundo real incluso cuando hay errores, accesos concurrentes o cambios a lo largo del tiempo. 

Este ciclo es lo que convierte a una base de datos en un sistema fiable y no en un simple almacén de información.


```mermaid
---
config:
  theme: 'base'
  themeVariables:
    background: '#fff'
---
graph LR
  subgraph Sistema
    direction TB
    app[Aplicación de Usuario]
    subgraph Software
       direction TB
       consulta[Sistema de Gestión de Consultas de Aplicaciones]
       acceso[Sistema de Acceso a los Datos]
       end
    def[(Definiciones)]
    data[(Datos)]
    end

    app <--> Software
    Software <--> def
    Software <--> data

    app:::rojo
    consulta:::azul
    acceso:::azul
    Software:::azul
    def:::verde
    data:::amarillo

    classDef rojo color:#800, stroke:#f00, stroke-width:4px, fill:#FAA
    classDef azul color:#008, stroke:#00f, stroke-width:4px, fill:#AAF
    classDef verde color:#080, stroke:#0f0, stroke-width:4px, fill:#AFA
    classDef amarillo color:#880, stroke:#ff0, stroke-width:4px, fill:#FFA
```


# **Tablas de Datos**

| Tabla |
| ---- |
| Conjunto conexo de Información del mismo tipo. |
> |  **Registros** |
> | ---- |
> | Unidad Elemental de Información de una Tabla. |
> > |  **Campo** |
> > | ---- |
> > | Unidad Elemental de Información del Registro. |
> > > | **Atributo** |
> > > | ---- |
> > > | Cada entrada con campos específicos.  |







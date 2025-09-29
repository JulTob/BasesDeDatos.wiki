
# FUNDAMENTOS DE BASES DE DATOS

# Base de Datos
Una Base de Datos es un sistema de Gestión para Grandes Volúmenes de Datos.
- Permite operaciones sobre los datos.
. Recupera y presenta la información

| Colección estructurada de datos a los que accedemos de forma automática e independiente de las aplicaciones. |
|-------------|


#  Funciones sobre Datos
Mínimas:
- ⪢ Recogida
- ♺ Procesamiento (transformación)
- ⌂ Almacenamiento
- ⪡ Recuperación
- ⎙ Presentación
	

| <h3>Minimundo:</h3> |
|----------------------|
| Representación de una parte del mundo real. |


| <h3>Persistencia:</h3>  |
|-------------------------|
| Datos que permanecen en el tiempo. |


#  Software de Gestión de Bases de Datos
> SGBD

###  Ciclo básico:
1. Definición (LDD)
2. Manipulación (LMD)
3. Restricciones (Integridad)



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






# Diagramas
```mermaid
---
config:
  theme: 'base'
  themeVariables:
    background: '#fff'
---
graph LR
  subgraph Entidad
    direction TB
    ent[Entidad]
    dev[[Entidad Devil]]
    end

  subgraph Relación
    rel{Relación}
    vin{Vinculo}
    end
 


  subgraph Atributos
    direction LR
    atr([Atributo])
    katr([Atributo Clave])
    pkatr([Atributo Clave Parcial])
    atrM(Atributo Multivaluado)
    atrD(Atributo Derivado)
    end


    dev:::weak
    vin:::weak
    ent:::strong
    rel:::strong
    atr:::strong
    katr:::key
    pkatr:::weak
    pkatr:::key
    atrM:::weak
    atrD:::der

    classDef weak color:#30f, stroke:#00f, stroke-width:2px, stroke-dasharray: 1 1
    classDef strong color:#000, stroke:#000, stroke-width:4px, 
    classDef key color:#330, stroke:#880, stroke-width:4px, 
    classDef der color:#033, stroke:#088, stroke-width:3px, stroke-dasharray: 5 5
```


```mermaid
---
config:
  theme: 'base'
  themeVariables:
    background: '#fff'
---
graph LR
  subgraph Entidad
    direction LR
    ent[Entidad]
    rel{Relación}

    ent---|min..max|rel

    end

    ent:::strong
    rel:::strong


    classDef weak color:#30f, stroke:#00f, stroke-width:2px, stroke-dasharray: 1 1
    classDef strong color:#000, stroke:#000, stroke-width:4px, 
    classDef key color:#330, stroke:#880, stroke-width:4px, 
    classDef der color:#033, stroke:#088, stroke-width:3px, stroke-dasharray: 5 5
```




```mermaid
---
config:
  theme: 'base'
  themeVariables:
    background: '#fff'
---
graph LR
  subgraph Especialización
    d((Disjunción))
    SC[Superclase] 
     sC1[Subclase1]
     sC2[Subclase2]
     sC3[Subclase3]
     SC ---> d ---> sC1 & sC2 & sC3
    end

    SC:::strong
    sC1:::weak
    sC2:::weak
    sC3:::weak


    classDef weak color:#30f, stroke:#00f, stroke-width:2px, stroke-dasharray: 1 1
    classDef strong color:#000, stroke:#000, stroke-width:4px, 
    classDef key color:#330, stroke:#880, stroke-width:4px, 
    classDef der color:#033, stroke:#088, stroke-width:3px, stroke-dasharray: 5 5
```

```mermaid
---
config:
  theme: 'base'
  themeVariables:
    background: '#fff'
---
graph LR
  subgraph Generalización
    s((Solapado))
    SC[Superclase] 
     sC1[Subclase1]
     sC2[Subclase2]
     sC3[Subclase3]
     sC1 & sC2 & sC3 ---> s ---> SC 
    end

    SC:::strong
    sC1:::weak
    sC2:::weak
    sC3:::weak

    classDef weak color:#30f, stroke:#00f, stroke-width:2px, stroke-dasharray: 1 1
    classDef strong color:#000, stroke:#000, stroke-width:4px, 
    classDef key color:#330, stroke:#880, stroke-width:4px, 
    classDef der color:#033, stroke:#088, stroke-width:3px, stroke-dasharray: 5 5
```

# Ejemplo


```mermaid
graph LR
  A[Alumno] ---o|0..N| M{Matrícula} ---o|1..N| S[Asignatura]

```

### Ejemplo de entidad débil
```mermaid
graph LR
  P[Préstamo]:::strong -->|Identifica| Pago:::weak
  Pago --o NumPago([Num. Pago ])
  classDef strong color:#AAA,fill:#000,stroke:#AAA,stroke-width:3px
  classDef weak color:#AAA,fill:#000,stroke:#00f,stroke-width:3px,stroke-dasharray: 3 2
```

```mermaid
graph TD
  SC[Personal]
  SC -->|d, Total| Prof[Profesor]
  SC -->|d, Total| Adm[Administrativo]
  classDef strong stroke:#000,stroke-width:2px

```
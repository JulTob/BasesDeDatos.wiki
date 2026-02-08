## Ejercicio a)
Mostrar el Nombre, Apellidos y número de teléfono de los empleados cuyo trabajo sea de vendedor (es decir que job_id sea IT_PROG).

1. $R_1$ := 𝜎(JOB_ID = "IT_PROG")[EMPLOYEES]
2. $R_2$ := 𝜋(FIRST_NAME, LAST_NAME, PHONE_NUMBER)[$R_1$]

```SQL
SELECT
    first_name   as Nombre,
    last_name    as Apellidos,
    phone_number as Telefono
FROM EMPLOYEES
WHERE JOB_ID = 'IT_PROG'
;
```

Nombre | Apellidos | Telefono
-- | -- | --
Alexander | Hunold | 590.423.4567
Bruce | Ernst | 590.423.4568
David | Austin | 590.423.4569
Valli | Pataballa | 590.423.4560
Diana | Lorentz | 590.423.5567

5x3: 15 data elements


***

## Ejercicio b)
Dar una lista con el Nombre y Apellidos de Empleados que no tengan comisión asignada (COMMISSION_PCT).

1. 𝜎(COMMISSION_PCT is ␀)[EMPLOYEES]
2. 𝜋(FIRST_NAME, LAST_NAME)[1.]

```SQL
SELECT
    first_name as Nombre,
    last_name  as Apellidos
FROM EMPLOYEES
WHERE  COMMISSION_PCT IS NOT 0
    OR COMMISSION_PCT IS NULL
;
```


Nombre | Apellidos
-- | --
Steven | King
Neena | Kochhar
Lex | De Haan
Alexander | Hunold
Bruce | Ernst
... | ...
Pat | Fay
Susan | Mavris
Hermann | Baer
Shelley | Higgins
William | Gietz

72 rows × 2 columns


***


## Ejercicio c)
Obtener una lista donde se indique cuantos empleados tiene comisión y cuantos no.

> Nota: El planteamiento tiene cierta ambiguedad. Por un lado en entorno técnico, entenderíamos que son los valores nulos en comisiones, _peeeero_ en entornos laborales, como en ofimática, esta pregunta solicitaría también aquellos que tienen un valor de 0 en el campo no-nulo. Es interesante investigar ambos planteamientos. Voy a tomar esta ruta dual.

1. E := 𝜌[EMPLOYEE]
2. A := 𝜎(COMISSION is ␀)[E]
2. B := 𝜎(COMISSION is 0)[E]
2. C := 𝜎(COMISSION > 0)[E]
3. ⏎ R := |A| ∪ |B| ∪ |C|

```SQL
SELECT
    COUNT(*) AS TOTAL,
    COUNT(COMMISSION_PCT) AS CON_COMISION,
    COUNT(*) - COUNT(COMMISSION_PCT) AS SIN_COMISION
FROM EMPLOYEES;
```

TOTAL | CON_COMISION | SIN_COMISION
----- | ------------ | ------------
107   | 35           | 72

**Truco**: Se puede hacer un **histograma** analítico de los datos con la función de COUNT aplicada a un GROUP-BY. Esto separa los tipos de la columna, con cada count aplicada a cada grupo en lugar de al total de tabla.

```SQL
SELECT
    COMMISSION_PCT as Comision,
    COUNT(COMMISSION_PCT) as Conteo
FROM EMPLOYEES
GROUP BY COMMISSION_PCT
;
```

Comision | Conteo
-------- | ------
NaN      | 0
0.0      | 35

2x2: 4 data elements

> ⚠️ Esta solución la marco como _Truco_ porque en otros contextos o en valores continuos de Commission_PCT podría potencialmente crear una tabla enorme. Aunque también podríamos extraer la información de esa tabla con `where`.


Alternativamente, la forma más meticulosa sería así:

```SQL
SELECT
    COUNT(COMMISSION_PCT)            as "Known",
    SUM(COMMISSION_PCT IS 0)         as "Comission=0",
    SUM(COMMISSION_PCT IS NOT NULL
        AND COMMISSION_PCT IS NOT 0) as "Comission>0",
    SUM(COMMISSION_PCT IS NULL)      as "Unknown",
    SUM(COMMISSION_PCT)              as "Total Comissions"

FROM EMPLOYEES
;
```

Known | Comission=0 | Comission>0 | Unknown | Total Comissions
----- | ----------- | ----------- | ------- | ----------------
35    | 35          | 0           | 72      | 0.0

1x5: 5 data elements

> Tenemos que usar `SUM(condición)`, donde cada entrada evalua la condición en esa instancia. En caso afirmativo devuelve 1, con lo que se suma al tallaje total.

> PD: Sabemos que solo podemos tener comisiones >0 por lógica del negocio (Bussiness Logic).


***


## Ejercicio d)
Obtener una lista de empleados con el nombre, los apellidos, el email y el salario de cada uno éstos ordenada de menor a mayor salario.

$$
𝜗:=\text{FIRST-NAME},\ \text{LAST-NAME},\ \text{EMAIL},\ \text{SALARY}
$$
$$
R₁ :=
𝜋_{𝜗}
[\text{EMPLOYEES}]
$$
$$
𝜏_{\text{SALARY}↑}[R_1]
$$

```SQL
SELECT
    first_name AS Nombre,
    last_name AS Apellidos,
    email AS Email,
    salary AS Salario
FROM EMPLOYEES
ORDER BY SALARY
;
```

Nombre | Apellidos  | Email    | Salario
------ | ---------- | -------- | -------
TJ     | Olson      | TJOLSON  | 2100
Steven | Markle     | SMARKLE  | 2200
Hazel  | Philtanker | HPHILTAN | 2200
James  | Landry     | JLANDRY  | 2400
Ki     | Gee        | KGEE     | 2400
...    | ...        | ...      | ...
Karen  | Partners   | KPARTNER | 13500
John   | Russell    | JRUSSEL  | 14000
Neena  | Kochhar    | NKOCHHAR | 17000
Lex    | De Haan    | LDEHAAN  | 17000
Steven | King       | SKING    | 24000

107x4: 428 data elements 
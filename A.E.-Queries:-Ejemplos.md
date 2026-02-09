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

## Ejercicio e)
Realizar una lista como la anterior añadiendo además la columna correspondiente al nombre del departamento. ¿Qué se observa respecto al número de filas obtenidas en esta consulta respecto a la anterior? ¿Qué explicación puedes dar al respecto?

$$
E:= 𝛒(EMPLOYEES)
$$

$$
D:= 𝛒(DEPARTMENTS)
$$

$$
a:= E.Department＿ID = D.Department＿ID
$$

$$
ED :=
E \underset{a}{⋈} D
$$

$$
b :=
{
FIRST＿NAME,
LAST＿NAME,
EMAIL,
SALARY,
DEPARTMENT＿NAME
}
$$

$$
R₁ := 𝜋_{(b)}[ED]
$$

$$
R :=
\tau_{\text{SALARY} \uparrow}(R_1)
$$

```SQL
SELECT
    E.first_name      AS Nombre,
    E.last_name       AS Apellidos,
    E.email           AS Email,
    E.salary          AS Salario,
    D.department_name AS Departamento

  FROM EMPLOYEES AS E
      JOIN DEPARTMENTS AS D
          ON E.DEPARTMENT_ID = D.DEPARTMENT_ID

  ORDER BY 
      E.salary
;
```


Nombre | Apellidos  | Email   | Salario | Departamento
------ | ---------- | ------- | ------- | ------------
TJ.    | Olson      | TJOLSON | 2100    | Shipping
Steven | Markle     | SMARKLE | 2200    | Shipping
Hazel  | Philtanker | HPHILTAN | 2200   | Shipping
James  | Landry     | JLANDRY  | 2400   | Shipping
Ki     | Gee        | KGEE     | 2400   | Shipping
...    | ...        | ...      | ...    | ...
Karen  | Partners   | KPARTNER | 13500  | Sales
John   | Russell    | JRUSSEL  | 14000  | Sales
Neena  | Kochhar    | NKOCHHAR | 17000  | Executive
Lex    | De Haan    | LDEHAAN  | 17000  | Executive
Steven | King       | SKING    | 24000  | Executive

106 rows × 5 columns

Hay un miembro menos. El inner join no ha encontrado match

Vamos a verificar cuántos empleados tienen un `DEPARTMENT_ID` nulo, lo cual explicaría por qué no fueron incluidos en el `INNER JOIN`.

```SQL
SELECT
    COUNT(*) AS Employees_Without_Department
FROM
    EMPLOYEES
WHERE
    DEPARTMENT_ID IS NULL;
```

| Employees_Without_Department |
| ----------------------------- |
| 1 |


Efectivamente, la ausencia de este empleado indica un Empleado sin departamento, omitido por el inner join.

Un método sin usar el comando `INNER JOIN` sería usando `FROM-WHERE`

```SQL
SELECT
    EMPLOYEES.first_name,
    EMPLOYEES.Department_ID,
    DEPARTMENTS.Department_ID,
    DEPARTMENTS.Department_Name
FROM
    EMPLOYEES, DEPARTMENTS
WHERE
    EMPLOYEES.Department_ID = DEPARTMENTS.Department_ID
    ;
```

first_name | department_id | department_id | department_name
---------- | ------------- | ------------- | ---------------
Steven     | 90.0          | 90            | Executive
Neena      | 90.0          | 90            | Executive
Lex        | 90.0          | 90            | Executive
Alexander  | 60.0          | 60            | IT
Bruce      | 60.0          | 60            | IT
...        | ...           | ...           | ...
Pat        | 20.0          | 20            | Marketing
Susan      | 40.0          | 40            | Human Resources
Hermann    | 70.0          | 70            | Public Relations
Shelley    | 110.0         | 110           | Accounting
William    | 110.0         | 110           | Accounting

 106x4: 424 data elements


```SQL
SELECT
    EMPLOYEES.first_name AS Nombre,
    EMPLOYEES.last_name  AS Apellidos,
    EMPLOYEES.email      AS Email,
    EMPLOYEES.salary     AS Salario,
    DEPARTMENTS.Department_Name AS Departamento
FROM
    EMPLOYEES, DEPARTMENTS
WHERE
    EMPLOYEES.Department_ID = DEPARTMENTS.Department_ID
    ;
```

Nombre | Apellidos | Email | Salario | Departamento
------ | --------- | ----- | ------- | ------------
Steven | King | SKING | 24000 | Executive
Neena | Kochhar | NKOCHHAR | 17000 | Executive
Lex | De Haan | LDEHAAN | 17000 | Executive
Alexander | Hunold | AHUNOLD | 9000 | IT
Bruce | Ernst | BERNST | 6000 | IT
... | ... | ... | ... | ...
Pat | Fay | PFAY | 6000 | Marketing
Susan | Mavris | SMAVRIS | 6500 | Human Resources
Hermann | Baer | HBAER | 10000 | Public Relations
Shelley | Higgins | SHIGGINS | 12000 | Accounting
William | Gietz | WGIETZ | 8300 | Accounting

106 rows × 5 columns

## Exploración Propia: Contar Empleados por Departamento

Quiero probar a obtener el nombre del departamento y el número de empleados que pertenecen a cada uno. Sería conveniente para entender el funcionamiento de los join.


```SQL
SELECT
    Dep.department_name AS NombreDepartamento,
    COUNT(Emp.employee_id) AS NumeroDeEmpleados
FROM
    DEPARTMENTS AS Dep
INNER JOIN
    EMPLOYEES AS Emp
    ON
        Dep.department_id = Emp.department_id
GROUP BY
    Dep.department_name
ORDER BY
    NumeroDeEmpleados DESC
;
```

NombreDepartamento | NumeroDeEmpleados
-- | --
Shipping | 45
Sales | 34
Purchasing | 6
Finance | 6
IT | 5
Executive | 3
Marketing | 2
Accounting | 2
Public Relations | 1
Human Resources | 1
Administration | 1

11x2: 22 data elements

## Ejercicio f)
Obtener una lista de aquellos apellidos de empleados que no comiencen por la letra e ni terminen por la letra n, pero que contengan la letra t ordenada alfabéticamente por apellido de la A a la Z.

```SQL
SELECT DISTINCT
    last_name AS Apellido
FROM
    EMPLOYEES
WHERE
    last_name NOT LIKE 'E%'
    AND last_name NOT LIKE '%n'
    AND last_name LIKE '%t%'
ORDER BY
    last_name ASC;
```


Apellido
--
Bates
Bissot
Cambrault
Faviet
Gates
Gietz
Grant
Lorentz
Matos
Partners
Pataballa
Patel
Philtanker
Smith
Stiles
Taylor
Tobias
Tucker
Tuvault
Zlotkey

20x1: 20 data elements

## Ejercicio g)
Mostrar Nombre y Apellidos en una única columna con el formato 'Apellidos, Nombre' para todos los empleados cuyo teléfono contenga el prefijo 515.

```SQL
SELECT
    last_name || ', ' || first_name AS "Nombre Completo"
FROM
    EMPLOYEES
WHERE
    phone_number LIKE '515%'
;
```


Nombre Completo
--
King, Steven
Kochhar, Neena
De Haan, Lex
Greenberg, Nancy
Faviet, Daniel
Chen, John
Sciarra, Ismael
Urman, Jose Manuel
Popp, Luis
Raphaely, Den
Khoo, Alexander
Baida, Shelli
Tobias, Sigal
Himuro, Guy
Colmenares, Karen
Whalen, Jennifer
Hartstein, Michael
Mavris, Susan
Baer, Hermann
Higgins, Shelley
Gietz, William

21x1: 21 data elements

## Ejercicio h)
Obtener una lista de aquellos apellidos de empleados que están repetidos y no terminen por la letra h o r, indicando el número de repeticiones.

```SQL```
## Ejercicio a)
Mostrar el Nombre, Apellidos y número de teléfono de los empleados cuyo trabajo sea de vendedor (es decir que job_id sea IT_PROG).

1. $R_1$ := 𝜎(JOB_ID = "IT_PROG")[EMPLOYEES]
2. $R_2$ := 𝜋(FIRST_NAME, LAST_NAME, PHONE_NUMBER)[ $R_1$ ]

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

`5x3: 15 data elements`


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

`72 rows × 2 columns`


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

`2x2: 4 data elements`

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

`1x5: 5 data elements`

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

`107x4: 428 data elements `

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

`106 rows × 5 columns`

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

`106x4: 424 data elements`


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

`106 rows × 5 columns`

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

`11x2: 22 data elements`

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

`20x1: 20 data elements`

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

`21x1: 21 data elements`

## Ejercicio h)
Obtener una lista de aquellos apellidos de empleados que están repetidos y no terminen por la letra h o r, indicando el número de repeticiones.

```SQL
SELECT
    last_name AS Apellidos,
    COUNT(last_name) AS Repeticiones
FROM EMPLOYEES
WHERE
    last_name NOT LIKE '%h'
    AND
    last_name NOT LIKE '%r'
GROUP BY
    last_name
HAVING
    Repeticiones > 1
;
```

Apellidos | Repeticiones
-- | --
Cambrault | 2
Grant | 2
King | 2


`3x2: 6 data elements`

## Ejercicio i)
Obtener una lista con los apellidos, email y nombre del departamento de los empleados directores de departamento ordenada por el nombre del departamento del cual sean director.

$$
A := ｛ Apellidos, Email, Departamento｝
$$
$$
E := 𝛒(EMPLOYEES)
$$
$$
D := 𝛒(DEPARTMENTS)
$$
$$
𝛼 := (E.EMPLOYEE＿ID = D.MANAGER＿ID)
$$
$$
ED :=
  E
  \underset{𝛼 }{⋈}
  D
$$
$$
R₁ :=
𝜋(A)[ED]
$$
$$
𝜏(DEPARTMENT_NAME↑)[R₁]
$$

````SQL
SELECT
    E.LAST_NAME AS Apellidos,
    E.EMAIL     AS Email,
    D.DEPARTMENT_NAME AS Departamento
FROM EMPLOYEES AS E,
    DEPARTMENTS AS D
WHERE
    E.EMPLOYEE_ID = D.MANAGER_ID
ORDER BY
    D.DEPARTMENT_NAME
;
````

Apellidos | Email | Departamento
-- | -- | --
Higgins | SHIGGINS | Accounting
Whalen | JWHALEN | Administration
King | SKING | Executive
Greenberg | NGREENBE | Finance
Mavris | SMAVRIS | Human Resources
Hunold | AHUNOLD | IT
Hartstein | MHARTSTE | Marketing
Baer | HBAER | Public Relations
Raphaely | DRAPHEAL | Purchasing
Russell | JRUSSEL | Sales
Fripp | AFRIPP | Shipping

`11x3: 33 data elements`


## Ejercicio j)
Obtener una lista con los Nombres y Apellidos de los directores de departamento que superen el salario medio de todos los directores de departamento de la empresa, indicando también el nombre de la región dónde el departamento está ubicado.

```SQL
SELECT
    E.FIRST_NAME AS Nombre,
    E.LAST_NAME AS Apellidos,
    D.DEPARTMENT_NAME AS Departamento,
    R.REGION_NAME AS Region
FROM EMPLOYEES AS E,
    DEPARTMENTS AS D,
    LOCATIONS AS L,
    COUNTRIES AS C,
    REGIONS AS R
WHERE
    E.EMPLOYEE_ID = D.MANAGER_ID
    AND
    D.LOCATION_ID = L.LOCATION_ID
    AND
    L.COUNTRY_ID = C.COUNTRY_ID
    AND
    C.REGION_ID = R.REGION_ID
    AND
    E.SALARY > (SELECT AVG(E2.SALARY)
        FROM EMPLOYEES AS E2, DEPARTMENTS AS D2
        WHERE E2.EMPLOYEE_ID = D2.MANAGER_ID)
ORDER BY
    D.DEPARTMENT_NAME
;
```

Nombre | Apellidos | Departamento | Region
-- | -- | -- | --
Shelley | Higgins | Accounting | Americas
Steven | King | Executive | Americas
Nancy | Greenberg | Finance | Americas
Michael | Hartstein | Marketing | Americas
John | Russell | Sales | Europe

`5x4: 20 data elements`


## Ejercicio k)
Obtener una lista con los nombres de los departamentos con las Ciudades, Nombre de País y Nombre de la Región a donde pertenezcan ordenadas alfabéticamente por el nombre del país de la Z a la A.

```SQL
SELECT
    D.Department_Name AS Departamento,
    L.City AS Ciudad,
    C.Country_Name AS Pais,
    R.Region_Name AS Region
FROM
    DEPARTMENTS AS D,
    LOCATIONS AS L,
    COUNTRIES AS C,
    REGIONS AS R
WHERE
    D.Location_ID = L.Location_ID
    AND
    L.Country_ID = C.Country_ID
    AND
    C.Region_ID = R.Region_ID

ORDER BY C.COUNTRY_NAME DESC
;
```

Departamento | Ciudad | Pais | Region
-- | -- | -- | --
Administration | Seattle | United States of America | Americas
Purchasing | Seattle | United States of America | Americas
Shipping | South San Francisco | United States of America | Americas
IT | Southlake | United States of America | Americas
Executive | Seattle | United States of America | Americas
Finance | Seattle | United States of America | Americas
Accounting | Seattle | United States of America | Americas
Treasury | Seattle | United States of America | Americas
Corporate Tax | Seattle | United States of America | Americas
Control And Credit | Seattle | United States of America | Americas
Shareholder Services | Seattle | United States of America | Americas
Benefits | Seattle | United States of America | Americas
Manufacturing | Seattle | United States of America | Americas
Construction | Seattle | United States of America | Americas
Contracting | Seattle | United States of America | Americas
Operations | Seattle | United States of America | Americas
IT Support | Seattle | United States of America | Americas
NOC | Seattle | United States of America | Americas
IT Helpdesk | Seattle | United States of America | Americas
Government Sales | Seattle | United States of America | Americas
Retail Sales | Seattle | United States of America | Americas
Recruiting | Seattle | United States of America | Americas
Payroll | Seattle | United States of America | Americas
Human Resources | London | United Kingdom | Europe
Sales | Oxford | United Kingdom | Europe
Public Relations | Munich | Germany | Europe
Marketing | Toronto | Canada | Americas

`27x4: 108 data elements`


## Ejercicio l)
Obtener una lista con los nombres y apellidos de los empleados, así como el nombre de su categoría laboral (JOB_TITLE) y el salario mínimo de ésta, ordenado de menor a mayor salario mínimo.

1. EJ := E⋈J (E.Job_ID=J.Job_ID)
2. 𝜋(Nombres, Apellidos, Puesto, Salario_Minimo)[EJ]
3. 𝜏 [2.] (Salario_Minimo↑)

```SQL
SELECT
    E.First_Name AS Nombre,
    E.Last_Name AS Apellidos,
    J.Job_Title AS Puesto,
    J.Min_Salary AS "Salario Mínimo"
FROM
    EMPLOYEES AS E,
    JOBS AS J
WHERE E.JOB_ID = J.JOB_ID
ORDER BY J.MIN_SALARY ASC
;
```

Nombre | Apellidos | Puesto | Salario Mínimo
-- | -- | -- | --
Julia | Nayer | Stock Clerk | 2000
Irene | Mikkilineni | Stock Clerk | 2000
James | Landry | Stock Clerk | 2000
Steven | Markle | Stock Clerk | 2000
Laura | Bissot | Stock Clerk | 2000
... | ... | ... | ...
Gerald | Cambrault | Sales Manager | 10000
Eleni | Zlotkey | Sales Manager | 10000
Neena | Kochhar | Administration Vice President | 15000
Lex | De Haan | Administration Vice President | 15000
Steven | King | President | 20000

107 rows × 4 columns

## Ejercicio m)
Obtener una lista de categoría laborales indicando: el nombre, el número de empleados que pertenecen, el mayor salario pagado, el menor salario pagado y el salario medio todo ello referente a la mencionada categoría laboral ordenada de mayor a menor salario medio.

1. E := 𝜌(EMPLOYEES)
2. J := 𝜌(JOBS)
3. EJ := E⋈J(E.JOB_ID=J.JOB_ID)
1. Categorías := 𝛾{J.Job_Title,|E.Job_ID|, J.Max_Salario, J.Min_Salario, AVG(E.Salario)[EJ]}
2. R₁ := 𝜋(Puesto, N_Empleados,  Max_Salario, Min_Salario, Med_Salario)[Categorías]
3. R := 𝜏 (Med_Salario↓)[R₁]

```SQL
SELECT
    J.Job_Title AS Puesto,
    COUNT(E.Job_ID) as "Número de Empleados",
    J.MAX_SALARY AS "Salario Máximo",
    J.MIN_SALARY AS "Salario Mínimo",
    AVG(E.Salary) as "Salario Medio"
FROM
    JOBS AS J,
    EMPLOYEES AS E
WHERE
    J.JOB_ID = E.JOB_ID
GROUP BY
    J.JOB_ID
ORDER BY
    "Salario Medio" DESC
;
```

Puesto | Número de Empleados | Salario Máximo | Salario Mínimo | Salario Medio
-- | -- | -- | -- | --
President | 1 | 40000 | 20000 | 24000.0
Administration Vice President | 2 | 30000 | 15000 | 17000.0
Marketing Manager | 1 | 15000 | 9000 | 13000.0
Sales Manager | 5 | 20000 | 10000 | 12200.0
Finance Manager | 1 | 16000 | 8200 | 12000.0
Accounting Manager | 1 | 16000 | 8200 | 12000.0
Purchasing Manager | 1 | 15000 | 8000 | 11000.0
Public Relations Representative | 1 | 10500 | 4500 | 10000.0
Sales Representative | 30 | 12000 | 6000 | 8350.0
Public Accountant | 1 | 9000 | 4200 | 8300.0
Accountant | 5 | 9000 | 4200 | 7920.0
Stock Manager | 5 | 8500 | 5500 | 7280.0
Human Resources Representative | 1 | 9000 | 4000 | 6500.0
Marketing Representative | 1 | 9000 | 4000 | 6000.0
Programmer | 5 | 10000 | 4000 | 5760.0
Administration Assistant | 1 | 6000 | 3000 | 4400.0
Shipping Clerk | 20 | 5500 | 2500 | 3215.0
Stock Clerk | 20 | 5000 | 2000 | 2785.0
Purchasing Clerk | 5 | 5500 | 2500 | 2780.0

`19x5: 95 data elements`

Me preguntaba también si sería posible hacerlo con los datos reales de max/min en la tabla:

````SQL
SELECT
    J.JOB_TITLE AS Puesto,
    COUNT(E.JOB_ID) AS NumeroEmpleados,
    MAX(E.SALARY) AS SalarioMaximo,
    MIN(E.SALARY) AS SalarioMinimo,
    AVG(E.SALARY) AS SalarioMedio
FROM
    JOBS AS J,
    EMPLOYEES AS E
WHERE
    J.JOB_ID = E.JOB_ID
GROUP BY
    J.JOB_ID, J.JOB_TITLE
ORDER BY
    SalarioMedio DESC;
````

Puesto | NumeroEmpleados | SalarioMaximo | SalarioMinimo | SalarioMedio
-- | -- | -- | -- | --
President | 1 | 24000 | 24000 | 24000.0
Administration Vice President | 2 | 17000 | 17000 | 17000.0
Marketing Manager | 1 | 13000 | 13000 | 13000.0
Sales Manager | 5 | 14000 | 10500 | 12200.0
Accounting Manager | 1 | 12000 | 12000 | 12000.0
Finance Manager | 1 | 12000 | 12000 | 12000.0
Purchasing Manager | 1 | 11000 | 11000 | 11000.0
Public Relations Representative | 1 | 10000 | 10000 | 10000.0
Sales Representative | 30 | 11500 | 6100 | 8350.0
Public Accountant | 1 | 8300 | 8300 | 8300.0
Accountant | 5 | 9000 | 6900 | 7920.0
Stock Manager | 5 | 8200 | 5800 | 7280.0
Human Resources Representative | 1 | 6500 | 6500 | 6500.0
Marketing Representative | 1 | 6000 | 6000 | 6000.0
Programmer | 5 | 9000 | 4200 | 5760.0
Administration Assistant | 1 | 4400 | 4400 | 4400.0
Shipping Clerk | 20 | 4200 | 2500 | 3215.0
Stock Clerk | 20 | 3600 | 2100 | 2785.0
Purchasing Clerk | 5 | 3100 | 2500 | 2780.0

`19x5: 95 data elements`

He visto que funciona igual en `GROUP BY` si se selecciona cualquiera de los `J.JOB_ID, J.JOB_TITLE` o ambos. Me ha parecido interesante porque ambos pueden identificar el Trabajo, pero se podría granular varios modelos de Job_Title similares, o bajo el mismo nombre, pero con descriptivos diferentes. Esto puede ser util si se tiene un grupo de trabajo comercial orientado al público y otro orientado a empresas, por ejemplo.


## Ejercicio n)
Listar los nombres de todos los departamentos y el nombre de su director, incluyendo los departamentos que no tienen director asignado, en este último caso la columna dirá ‘Sin Director Asignado’.

```SQL
* D := 𝜌(DEPARTMENTS)
* E := 𝜌(EMPLOYEES)
* 𝛼 := D.MANAGER_ID = E.EMPLOYEE_ID
* R₁ := D ⋈ E (𝛼)
* P₁ := 𝜋(
    - D.DEPARTMENT_NAME,
    - E.FIRST_NAME,
    - E.LAST_NAME)
    - [R₁]
* S := 𝜎(D.MANAGER_ID = ␀)[P₁]
* P₂ := 𝜋(
    - D.DEPARTMENT_NAME,
    - "Sin Director Asignado",
    - "-")
    - [S]
* R := P₁ ∪ P₂
```

```SQL
SELECT DISTINCT
    D.DEPARTMENT_NAME AS Departamento,
    E.FIRST_NAME AS "Nombre Director",
    E.LAST_NAME AS "Apellidos Director"
FROM DEPARTMENTS AS D,
    EMPLOYEES AS E
WHERE
    D.MANAGER_ID = E.EMPLOYEE_ID
UNION
SELECT
    D2.DEPARTMENT_NAME AS Departamento,
    "Sin Director Asignado" AS "Nombre Director",
    "-" AS "Apellidos Director"
FROM DEPARTMENTS AS D2
WHERE D2.MANAGER_ID IS NULL
ORDER BY "Departamento"
;
```

Departamento | Nombre Director | Apellidos Director
-- | -- | --
Accounting | Shelley | Higgins
Administration | Jennifer | Whalen
Benefits | Sin Director Asignado | -
Construction | Sin Director Asignado | -
Contracting | Sin Director Asignado | -
Control And Credit | Sin Director Asignado | -
Corporate Tax | Sin Director Asignado | -
Executive | Steven | King
Finance | Nancy | Greenberg
Government Sales | Sin Director Asignado | -
Human Resources | Susan | Mavris
IT | Alexander | Hunold
IT Helpdesk | Sin Director Asignado | -
IT Support | Sin Director Asignado | -
Manufacturing | Sin Director Asignado | -
Marketing | Michael | Hartstein
NOC | Sin Director Asignado | -
Operations | Sin Director Asignado | -
Payroll | Sin Director Asignado | -
Public Relations | Hermann | Baer
Purchasing | Den | Raphaely
Recruiting | Sin Director Asignado | -
Retail Sales | Sin Director Asignado | -
Sales | John | Russell
Shareholder Services | Sin Director Asignado | -
Shipping | Adam | Fripp
Treasury | Sin Director Asignado | -

`27x3: 81 data elements`

## Ejercicio o)
Obtener una lista con los nombres y apellidos de los empleados, así como el nombre y apellidos de su supervisor (mánager) ordenada alfabéticamente por el código de la categoría laboral (JOB_ID) de este último.

```SQL
SELECT
    E.First_Name AS Nombre,
    E.Last_Name AS Apellidos,
    M.First_Name AS "Nombre Supervisor",
    M.Last_Name AS "Apellidos Supervisor"
FROM
    EMPLOYEES as E,
    EMPLOYEES as M
WHERE
    E.MANAGER_ID = M.EMPLOYEE_ID
ORDER BY
    M.JOB_ID
;
```


Nombre | Apellidos | Nombre Supervisor | Apellidos Supervisor
-- | -- | -- | --
William | Gietz | Shelley | Higgins
Neena | Kochhar | Steven | King
Lex | De Haan | Steven | King
Den | Raphaely | Steven | King
Matthew | Weiss | Steven | King
... | ... | ... | ...
Vance | Jones | Shanta | Vollman
Alana | Walsh | Kevin | Mourgos
Kevin | Feeney | Kevin | Mourgos
Donald | OConnell | Kevin | Mourgos
Douglas | Grant | Kevin | Mourgos

`106x4: 424 data elements`


## Ejercicio p)
Obtener una lista con los nombres de los departamentos y la ciudad donde éste está ubicado incluyendo el importe total de salarios que ese departamento paga a sus empleados.

```SQL
SELECT
    D.DEPARTMENT_NAME AS Departamento,
    L.CITY AS Ciudad,
    SUM(E.SALARY) AS "Salario Total"
FROM
    DEPARTMENTS AS D,
    LOCATIONS AS L,
    EMPLOYEES AS E
WHERE
    D.LOCATION_ID = L.LOCATION_ID
    AND
    D.DEPARTMENT_ID = E.DEPARTMENT_ID
GROUP BY
    D.DEPARTMENT_ID
```


Departamento | Ciudad | Salario Total
-- | -- | --
Administration | Seattle | 4400
Marketing | Toronto | 19000
Purchasing | Seattle | 24900
Human Resources | London | 6500
Shipping | South San Francisco | 156400
IT | Southlake | 28800
Public Relations | Munich | 10000
Sales | Oxford | 304500
Executive | Seattle | 58000
Finance | Seattle | 51600
Accounting | Seattle | 20300

`11x3: 33 data elements`



## Ejercicio q)
Seleccionar los empleados que no sean supervisores de nadie dando sus Nombre y Apellidos separados por coma, así como el nombre la categoría laboral (JOB_TITLE) a la que pertenecen.

```SQL
SELECT
        DISTINCT E2.MANAGER_ID
        FROM
            EMPLOYEES AS E2
        WHERE
            E2.MANAGER_ID IS NOT NULL

```


manager_id
--
100.0
102.0
103.0
101.0
108.0
114.0
120.0
121.0
122.0
123.0
124.0
145.0
146.0
147.0
148.0
149.0
201.0
205.0

`18x1: 18 data elements`

```SQL
SELECT
    E.Last_Name || ", " || E.First_Name As NombreCompleto,
    J.Job_Title As Puesto
FROM
    EMPLOYEES AS E,
    JOBS AS J
WHERE
    E.JOB_ID = J.JOB_ID
    AND E.EMPLOYEE_ID NOT IN (SELECT
        DISTINCT E2.MANAGER_ID
        FROM
            EMPLOYEES AS E2
        WHERE
            E2.MANAGER_ID IS NOT NULL

        )
;
```

NombreCompleto | Puesto
-- | --
Ernst, Bruce | Programmer
Austin, David | Programmer
Pataballa, Valli | Programmer
Lorentz, Diana | Programmer
Faviet, Daniel | Accountant
... | ...
Whalen, Jennifer | Administration Assistant
Fay, Pat | Marketing Representative
Mavris, Susan | Human Resources Representative
Baer, Hermann | Public Relations Representative
Gietz, William | Public Accountant

`89 rows × 2 columns`


## Ejercicio r)
Obtener una lista con los nombres de departamento, el número de empleados, el salario máximo, el mínimo, así como el promedio de cada uno de estos departamentos, ordenados según el salario medio de menor a mayor.

```SQL
SELECT
    D.DEPARTMENT_NAME AS Departamento,
    COUNT(E.EMPLOYEE_ID) AS "Número de Empleados",
    MAX(E.SALARY) AS "Salario Máximo",
    MIN(E.SALARY) AS "Salario Mínimo",
    ROUND(AVG(E.SALARY),2) AS "Salario Medio"
FROM
    DEPARTMENTS AS D,
    EMPLOYEES AS E
    WHERE
        D.DEPARTMENT_ID = E.DEPARTMENT_ID
    GROUP BY
        D.DEPARTMENT_ID
```

Departamento | Número de Empleados | Salario Máximo | Salario Mínimo | Salario Medio
-- | -- | -- | -- | --
Administration | 1 | 4400 | 4400 | 4400.00
Marketing | 2 | 13000 | 6000 | 9500.00
Purchasing | 6 | 11000 | 2500 | 4150.00
Human Resources | 1 | 6500 | 6500 | 6500.00
Shipping | 45 | 8200 | 2100 | 3475.56
IT | 5 | 9000 | 4200 | 5760.00
Public Relations | 1 | 10000 | 10000 | 10000.00
Sales | 34 | 14000 | 6100 | 8955.88
Executive | 3 | 24000 | 17000 | 19333.33
Finance | 6 | 12000 | 6900 | 8600.00
Accounting | 2 | 12000 | 8300 | 10150.00

`11x5: 55 data elements`


## Ejercicio s)
Obtener el número de empleados contratados entre los años 1995 y 1999 que estén asignados a algún departamento.

```SQL
SELECT
    count(HIRE_DATE) AS "Número de Empleados"
FROM EMPLOYEES
WHERE
    (   HIRE_DATE LIKE("%1999%")
    OR
        HIRE_DATE LIKE("%1998%")
    OR
        HIRE_DATE LIKE("%1997%")
    OR
        HIRE_DATE LIKE("%1996%")
    OR
        HIRE_DATE LIKE("%1995%")
    ) AND
        DEPARTMENT_ID IS NOT NULL
```

Número de Empleados
--
82

`1x1: 1 data elements`


## Ejercicio t)
Obtener el número de ciudades que tiene cada país, indicando el nombre de ésta.

```SQL
SELECT
    C.COUNTRY_NAME AS Pais,
    COUNT(L.CITY) AS "Número de Ciudades"
FROM
    COUNTRIES AS C,
    LOCATIONS AS L
    WHERE
        C.COUNTRY_ID = L.COUNTRY_ID
    GROUP BY
        C.COUNTRY_NAME
    ORDER BY
        "Número de Ciudades" DESC
```

Pais | Número de Ciudades
-- | --
United States of America | 4
United Kingdom | 3
Switzerland | 2
Japan | 2
Italy | 2
Canada | 2
Singapore | 1
Netherlands | 1
Mexico | 1
India | 1
Germany | 1
China | 1
Brazil | 1
Australia | 1


`14x2: 28 data elements`


## Ejercicio u)
Obtener una lista de Ciudades junto al Nombre de País y Nombre de la Región a donde pertenezcan, en la cual se indique el número de departamentos que ésta aloja. La lista ha de estar ordenada de menor a mayor número de departamentos.

```SQL
SELECT
    L.CITY AS Ciudad,
    C.COUNTRY_NAME AS Pais,
    R.REGION_NAME AS Region,
    COUNT(D.DEPARTMENT_ID) AS "Número de Departamentos"
FROM
    LOCATIONS AS L,
    COUNTRIES AS C,
    REGIONS AS R,
    DEPARTMENTS AS D
WHERE
    L.COUNTRY_ID = C.COUNTRY_ID
    AND
    C.REGION_ID = R.REGION_ID
    AND
    L.LOCATION_ID = D.LOCATION_ID
GROUP BY
    L.CITY
ORDER BY
    "Número de Departamentos"
;
```

Ciudad | Pais | Region | Número de Departamentos
-- | -- | -- | --
London | United Kingdom | Europe | 1
Munich | Germany | Europe | 1
Oxford | United Kingdom | Europe | 1
South San Francisco | United States of America | Americas | 1
Southlake | United States of America | Americas | 1
Toronto | Canada | Americas | 1
Seattle | United States of America | Americas | 21

`7x4: 28 data elements`

## Ejercicio v)
Obtener la lista de Ciudades en las que no se aloja ningún departamento de la empresa incluyendo el Nombre de País y Nombre de la Región.

```SQL
SELECT
    L.CITY AS Ciudad,
    C.COUNTRY_NAME AS Pais,
    R.REGION_NAME AS Region
FROM
    LOCATIONS AS L,
    COUNTRIES AS C,
    REGIONS AS R
WHERE
    L.COUNTRY_ID = C.COUNTRY_ID
    AND
    C.REGION_ID = R.REGION_ID
    AND
    L.LOCATION_ID NOT IN (SELECT
        D2.LOCATION_ID
        FROM
            DEPARTMENTS AS D2)
```

Ciudad | Pais | Region
-- | -- | --
Roma | Italy | Europe
Venice | Italy | Europe
Tokyo | Japan | Asia
Hiroshima | Japan | Asia
South Brunswick | United States of America | Americas
Whitehorse | Canada | Americas
Beijing | China | Asia
Bombay | India | Asia
Sydney | Australia | Asia
Singapore | Singapore | Asia
Stretford | United Kingdom | Europe
Sao Paulo | Brazil | Americas
Geneva | Switzerland | Europe
Bern | Switzerland | Europe
Utrecht | Netherlands | Europe
Mexico City | Mexico | Americas

`16x3: 48 data elements`


## Ejercicio w)
Realizar una relación con los nombres de los directores de los departamentos ordenado por apellidos de la Z a la A, esta única columna se llamará Nombre Completo, apareciendo los Apellidos una coma y el Nombre.

```SQL
SELECT
    E.LAST_NAME || ', ' || E.FIRST_NAME AS "Nombre Completo",
    D.DEPARTMENT_NAME AS Departamento
FROM
    EMPLOYEES AS E,
    DEPARTMENTS AS D
WHERE
    E.EMPLOYEE_ID = D.MANAGER_ID
ORDER BY
    E.LAST_NAME DESC
;
```


Nombre Completo | Departamento
-- | --
Whalen, Jennifer | Administration
Russell, John | Sales
Raphaely, Den | Purchasing
Mavris, Susan | Human Resources
King, Steven | Executive
Hunold, Alexander | IT
Higgins, Shelley | Accounting
Hartstein, Michael | Marketing
Greenberg, Nancy | Finance
Fripp, Adam | Shipping
Baer, Hermann | Public Relations

`11x2: 22 data elements`


## Ejercicio x)
Obtener Apellidos, Salario y Nombre del departamento de aquellos empleados que, no siendo jefes de departamento, no superen el salario medio del departamento para el cual trabajan.

```SQL
SELECT
    E.LAST_NAME AS Apellidos,
    E.SALARY AS Salario,
    D.DEPARTMENT_NAME AS Departamento
FROM
    EMPLOYEES AS E,
    DEPARTMENTS AS D
WHERE
    E.DEPARTMENT_ID = D.DEPARTMENT_ID
    AND
    E.EMPLOYEE_ID NOT IN (SELECT
        DISTINCT E2.MANAGER_ID
        FROM
            EMPLOYEES AS E2
        WHERE
            E2.MANAGER_ID IS NOT NULL
        )
    AND
    Salario < (SELECT
        AVG(E3.SALARY)
        FROM EMPLOYEES AS E3
        WHERE E3.DEPARTMENT_ID = E.DEPARTMENT_ID
        )
;
```

Apellidos | Salario | Departamento
-- | -- | --
Austin | 4800 | IT
Pataballa | 4800 | IT
Lorentz | 4200 | IT
Chen | 8200 | Finance
Sciarra | 7700 | Finance
... | ... | ...
Feeney | 3000 | Shipping
OConnell | 2600 | Shipping
Grant | 2600 | Shipping
Fay | 6000 | Marketing
Gietz | 8300 | Accounting

`63 rows × 3 columns`


## Ejercicio y)
Realizar una lista de Nombre de Departamento y Ciudad donde éste se ubica de tal manera que ningún empleado trabaje en ellos y otra que sí tengan algún empleado.

```SQL
SELECT
    D.DEPARTMENT_NAME AS Departamento,
    L.CITY AS Ciudad,
    "Sin Empleados" AS "Empleados?"
FROM
    DEPARTMENTS AS D,
    LOCATIONS AS L
WHERE
    D.LOCATION_ID = L.LOCATION_ID
    AND
    D.DEPARTMENT_ID NOT IN (SELECT
        E.DEPARTMENT_ID
        FROM
            EMPLOYEES AS E)
UNION
SELECT
    D.DEPARTMENT_NAME AS Departamento,
    L.CITY AS Ciudad,
    "Con Empleados" AS "Empleados?"
FROM
    DEPARTMENTS AS D,
    LOCATIONS AS L
WHERE
    D.LOCATION_ID = L.LOCATION_ID
    AND
    D.DEPARTMENT_ID IN (SELECT
        E.DEPARTMENT_ID
        FROM
            EMPLOYEES AS E)

```

Departamento | Ciudad | Empleados?
-- | -- | --
Accounting | Seattle | Con Empleados
Administration | Seattle | Con Empleados
Executive | Seattle | Con Empleados
Finance | Seattle | Con Empleados
Human Resources | London | Con Empleados
IT | Southlake | Con Empleados
Marketing | Toronto | Con Empleados
Public Relations | Munich | Con Empleados
Purchasing | Seattle | Con Empleados
Sales | Oxford | Con Empleados
Shipping | South San Francisco | Con Empleados

`11x3: 33 data elements`


## Ejercicio z)
Obtener Nombre, Apellidos y Salario de los empleados cuyo salario sea mayor que el salario medio de los compañeros que trabajan es su mismo país.

```SQL
SELECT
    E.FIRST_NAME AS Nombre,
    E.LAST_NAME AS Apellidos,
    E.SALARY AS Salario
FROM
    EMPLOYEES AS E,
    EMPLOYEES AS Empleado,
    DEPARTMENTS AS Emp_Dep,
    LOCATIONS AS Emp_Loc,
    COUNTRIES AS Emp_Countr
WHERE
    E.EMPLOYEE_ID = Empleado.EMPLOYEE_ID
    AND
    Empleado.DEPARTMENT_ID = Emp_Dep.DEPARTMENT_ID
    AND
    Emp_Dep.LOCATION_ID = Emp_Loc.LOCATION_ID
    AND
    Emp_Loc.COUNTRY_ID = Emp_Countr.COUNTRY_ID
    AND
    Empleado.SALARY > (SELECT
        AVG(Companeros.SALARY)
        FROM
            EMPLOYEES AS Companeros,
            DEPARTMENTS AS Comp_Dep,
            LOCATIONS AS Comp_Loc,
            COUNTRIES AS Comp_Countr
        WHERE
            Companeros.EMPLOYEE_ID <> Empleado.EMPLOYEE_ID
            AND
            Companeros.DEPARTMENT_ID = Comp_Dep.DEPARTMENT_ID
            AND
            Comp_Dep.LOCATION_ID = Comp_Loc.LOCATION_ID
            AND
            Comp_Loc.COUNTRY_ID = Comp_Countr.COUNTRY_ID
            AND
            Emp_Countr.COUNTRY_ID = Comp_Countr.COUNTRY_ID
        )
;
```

Nombre | Apellidos | Salario
-- | -- | --
Steven | King | 24000
Neena | Kochhar | 17000
Lex | De Haan | 17000
Alexander | Hunold | 9000
Bruce | Ernst | 6000
Nancy | Greenberg | 12000
Daniel | Faviet | 9000
John | Chen | 8200
Ismael | Sciarra | 7700
Jose Manuel | Urman | 7800
Luis | Popp | 6900
Den | Raphaely | 11000
Matthew | Weiss | 8000
Adam | Fripp | 8200
Payam | Kaufling | 7900
Shanta | Vollman | 6500
Kevin | Mourgos | 5800
John | Russell | 14000
Karen | Partners | 13500
Alberto | Errazuriz | 12000
Gerald | Cambrault | 11000
Eleni | Zlotkey | 10500
Peter | Tucker | 10000
David | Bernstein | 9500
Peter | Hall | 9000
Janette | King | 10000
Patrick | Sully | 9500
Allan | McEwen | 9000
Clara | Vishney | 10500
Danielle | Greene | 9500
Lisa | Ozer | 11500
Harrison | Bloom | 10000
Tayler | Fox | 9600
Ellen | Abel | 11000
Michael | Hartstein | 13000
Shelley | Higgins | 12000
William | Gietz | 8300

`37x3: 111 data elements`

## Ejercicio aa)
Obtener por cada tipo de trabajo (JOB_ID), indicando también su nombre (JOB_TITLE), el salario más bajo pagado (es decir cuál es el importe pagado a aquel empleado que menos gana).

```SQL
SELECT
        j.job_id AS "Tipo de Trabajo",
        j.job_title AS "Puesto",
        min(e.salary) AS "Menor Salario"
    From
        JOBS as j,
        EMPLOYEES as e
    where
        j.job_id = e.job_id
    group by j.job_id
```

Tipo de Trabajo | Puesto | Menor Salario
-- | -- | --
AC_ACCOUNT | Public Accountant | 8300
AC_MGR | Accounting Manager | 12000
AD_ASST | Administration Assistant | 4400
AD_PRES | President | 24000
AD_VP | Administration Vice President | 17000
FI_ACCOUNT | Accountant | 6900
FI_MGR | Finance Manager | 12000
HR_REP | Human Resources Representative | 6500
IT_PROG | Programmer | 4200
MK_MAN | Marketing Manager | 13000
MK_REP | Marketing Representative | 6000
PR_REP | Public Relations Representative | 10000
PU_CLERK | Purchasing Clerk | 2500
PU_MAN | Purchasing Manager | 11000
SA_MAN | Sales Manager | 10500
SA_REP | Sales Representative | 6100
SH_CLERK | Shipping Clerk | 2500
ST_CLERK | Stock Clerk | 2100
ST_MAN | Stock Manager | 5800

`19x3: 57 data elements`


## Ejercicio bb)
Listar el nombre, apellidos y salario de los empleados cuyo salario sea mayor que el salario máximo de al menos uno de los departamentos situados en su mismo país.

```SQL
SELECT
    E.first_name  AS Nombre,
    E.last_name   AS Apellidos,
    E.salary      AS Salario
FROM
    EMPLOYEES   AS E,
    DEPARTMENTS AS D,
    LOCATIONS   AS L,
    COUNTRIES   AS C
WHERE
    E.department_id   = D.department_id
    AND D.location_id = L.location_id
    AND L.country_id  = C.country_id

    AND EXISTS (
        SELECT 1
        FROM
            EMPLOYEES   AS E2,
            DEPARTMENTS AS D2,
            LOCATIONS   AS L2,
            COUNTRIES   AS C2
        WHERE
            E2.department_id  = D2.department_id
            AND D2.location_id = L2.location_id
            AND L2.country_id = C2.country_id
            AND C2.country_id = C.country_id
        GROUP BY
            D2.department_id
        HAVING
            MAX(E2.salary) < E.salary
    )
;
```

Nombre | Apellidos | Salario
-- | -- | --
Steven | King | 24000
Neena | Kochhar | 17000
Lex | De Haan | 17000
Alexander | Hunold | 9000
Bruce | Ernst | 6000
David | Austin | 4800
Valli | Pataballa | 4800
Nancy | Greenberg | 12000
Daniel | Faviet | 9000
John | Chen | 8200
Ismael | Sciarra | 7700
Jose Manuel | Urman | 7800
Luis | Popp | 6900
Den | Raphaely | 11000
Matthew | Weiss | 8000
Adam | Fripp | 8200
Payam | Kaufling | 7900
Shanta | Vollman | 6500
Kevin | Mourgos | 5800
John | Russell | 14000
Karen | Partners | 13500
Alberto | Errazuriz | 12000
Gerald | Cambrault | 11000
Eleni | Zlotkey | 10500
Peter | Tucker | 10000
David | Bernstein | 9500
Peter | Hall | 9000
Christopher | Olsen | 8000
Nanette | Cambrault | 7500
Oliver | Tuvault | 7000
Janette | King | 10000
Patrick | Sully | 9500
Allan | McEwen | 9000
Lindsey | Smith | 8000
Louise | Doran | 7500
Sarath | Sewall | 7000
Clara | Vishney | 10500
Danielle | Greene | 9500
Mattea | Marvins | 7200
David | Lee | 6800
Lisa | Ozer | 11500
Harrison | Bloom | 10000
Tayler | Fox | 9600
William | Smith | 7400
Elizabeth | Bates | 7300
Ellen | Abel | 11000
Alyssa | Hutton | 8800
Jonathon | Taylor | 8600
Jack | Livingston | 8400
Shelley | Higgins | 12000
William | Gietz | 8300

`>51x3: 153 data elements`


## Ejercicio cc)
Obtener Nombre, Apellidos, Salario y Nombre del departamento, de aquellos empleados que superen el 75% del salario del jefe de su departamento.

1. Ρ:
    * $E:= ρ_{E}(EMPLOYEES)$
    * $D:= ρ_{D}(DEPARTMENTS)$
    * $S:= ρ_{S}(EMPLOYEES)$
3. $Α := (E.departmentId = D.departmentId)$
4. $Β := (D.managerId = S.employeeId)$
5. $Γ := (E.salary > 0.75 · S.salary)$
7. $(E ⨝_Α D)⨝_Β S$
   1. $R_1 := σ_{(Α ∧ Β)}[E ⨯ D ⨯ S]$
7. $R_2 := σ(Γ)[R_1]$
8. ⬦ $π(E.firstName, E.lastName, E.salary, D.departmentName)[R_2]$

```SQL
SELECT
    e.first_name AS Nombre,
    e.last_name AS Apellidos,
    e.salary AS Salario,
    d.department_name AS Departamento
FROM
    EMPLOYEES AS e,
    DEPARTMENTS AS d,
    EMPLOYEES AS j
WHERE
    e.department_id = d.department_id
    AND
    d.manager_id = j.employee_id
    AND
    e.salary > j.salary * 0.75
```

Nombre | Apellidos | Salario | Departamento
-- | -- | -- | --
Steven | King | 24000 | Executive
Alexander | Hunold | 9000 | IT
Nancy | Greenberg | 12000 | Finance
Den | Raphaely | 11000 | Purchasing
Matthew | Weiss | 8000 | Shipping
Adam | Fripp | 8200 | Shipping
Payam | Kaufling | 7900 | Shipping
Shanta | Vollman | 6500 | Shipping
John | Russell | 14000 | Sales
Karen | Partners | 13500 | Sales
Alberto | Errazuriz | 12000 | Sales
Gerald | Cambrault | 11000 | Sales
Lisa | Ozer | 11500 | Sales
Ellen | Abel | 11000 | Sales
Jennifer | Whalen | 4400 | Administration
Michael | Hartstein | 13000 | Marketing
Susan | Mavris | 6500 | Human Resources
Hermann | Baer | 10000 | Public Relations
Shelley | Higgins | 12000 | Accounting

`19x4: 76 data elements`

## Ejercicio dd)
Obtener Apellidos, Salario y Nombre del departamento de aquellos empleados que trabajen en un departamento alojado en una ciudad en la cual estén alojados otros departamentos de la empresa (lo cual significa que en esa ciudad habrá al menos dos departamentos alojados) y además no superen el salario medio del departamento para el cual trabajan.

```SQL
SELECT
    E.last_name       AS Apellidos,
    E.salary          AS Salario,
    D.department_name AS Departamento
FROM
    EMPLOYEES   AS E,
    DEPARTMENTS AS D,
    LOCATIONS   AS L,
    (
        SELECT
            L2.city AS City
        FROM
            DEPARTMENTS AS D2,
            LOCATIONS   AS L2
        WHERE
            D2.location_id = L2.location_id
        GROUP BY
            L2.city
        HAVING
            COUNT(*) > 1
    ) AS Ciudades_Validas
WHERE
    E.department_id = D.department_id
    AND D.location_id = L.location_id
    AND L.city = Ciudades_Validas.City
    AND E.salary <= (
        SELECT AVG(EmpD.salary)
        FROM EMPLOYEES AS EmpD
        WHERE EmpD.department_id = E.department_id
        )
;
```

Apellidos | Salario | Departamento
-- | -- | --
Kochhar | 17000 | Executive
De Haan | 17000 | Executive
Chen | 8200 | Finance
Sciarra | 7700 | Finance
Urman | 7800 | Finance
Popp | 6900 | Finance
Khoo | 3100 | Purchasing
Baida | 2900 | Purchasing
Tobias | 2800 | Purchasing
Himuro | 2600 | Purchasing
Colmenares | 2500 | Purchasing
Whalen | 4400 | Administration
Gietz | 8300 | Accounting

`13x3: 39 data elements`

## Ejercicio ee)
Obtener una lista de empleados incluyendo una columna con su nombre y apellidos (estos dos campos serán una cadena única estando separados por una coma) y otra con el número de compañeros que tengan el mismo trabajo que éste. Esta lista debe ordenarse alfabéticamente según el nombre de departamento al cual pertenezca, de la “Z” a la “A”. Esta lista solo afectará a empleados asignados a algún departamento.

```SQL
SELECT
    E.LAST_NAME || ', ' || E.FIRST_NAME AS "Nombre Completo",
    (SELECT
        COUNT(*)
        FROM
            EMPLOYEES AS E2
        WHERE
            E2.JOB_ID = E.JOB_ID
            )-1 AS "Número de compañeros"
FROM
    EMPLOYEES AS E,
    DEPARTMENTS AS D
WHERE
    E.DEPARTMENT_ID = D.DEPARTMENT_ID
ORDER BY
    D.DEPARTMENT_NAME DESC
;
```

Nombre Completo | Número de compañeros
-- | --
Weiss, Matthew | 4
Fripp, Adam | 4
Kaufling, Payam | 4
Vollman, Shanta | 4
Mourgos, Kevin | 4
... | ...
Kochhar, Neena | 1
De Haan, Lex | 1
Whalen, Jennifer | 0
Higgins, Shelley | 0
Gietz, William | 0

`106 rows × 2 columns`

## Ejercicio ff)
Dar una lista con el nombre y apellidos de los empleados cuyo trabajo actual tenga un salario máximo menor a 12000 €, incluyendo el nombre y apellidos de su supervisor. Esta lista solo debe incluir a empleados pertenecientes a algún departamento, cuyo salario (del empleado en cuestión) sea menor que el salario promedio de todos sus compañeros de departamento con igual trabajo que éste.

```SQL
SELECT
    E.LAST_NAME AS Apellidos,
    E.FIRST_NAME AS Nombre,
    S.LAST_NAME AS Apellidos_Supervisor,
    S.FIRST_NAME AS Nombre_Supervisor
FROM
    EMPLOYEES AS E,
    EMPLOYEES AS S,
    JOBS AS J
WHERE
    E.MANAGER_ID = S.EMPLOYEE_ID
    AND
    E.JOB_ID = J.JOB_ID
    AND
    J.MAX_SALARY < 12000
    AND
    E.DEPARTMENT_ID IS NOT NULL
    AND
    E.SALARY < ( SELECT
        AVG(C.SALARY)
        FROM EMPLOYEES AS C
        WHERE
            C.DEPARTMENT_ID = E.DEPARTMENT_ID
            AND
            C.JOB_ID = E.JOB_ID
            AND
            E.EMPLOYEE_ID <> C.EMPLOYEE_ID

            )
;
```

Apellidos | Nombre | Apellidos_Supervisor | Nombre_Supervisor
-- | -- | -- | --
Austin | David | Hunold | Alexander
Pataballa | Valli | Hunold | Alexander
Lorentz | Diana | Hunold | Alexander
Sciarra | Ismael | Greenberg | Nancy
Urman | Jose Manuel | Greenberg | Nancy
Popp | Luis | Greenberg | Nancy
Himuro | Guy | Raphaely | Den
Colmenares | Karen | Raphaely | Den
Vollman | Shanta | King | Steven
Mourgos | Kevin | King | Steven
Mikkilineni | Irene | Weiss | Matthew
Landry | James | Weiss | Matthew
Markle | Steven | Weiss | Matthew
Marlow | James | Fripp | Adam
Olson | TJ | Fripp | Adam
Gee | Ki | Kaufling | Payam
Philtanker | Hazel | Kaufling | Payam
Seo | John | Vollman | Shanta
Patel | Joshua | Vollman | Shanta
Matos | Randall | Mourgos | Kevin
Vargas | Peter | Mourgos | Kevin
Taylor | Winston | Weiss | Matthew
Fleaur | Jean | Weiss | Matthew
Sullivan | Martha | Weiss | Matthew
Geoni | Girard | Weiss | Matthew
Cabrio | Anthony | Fripp | Adam
Gates | Timothy | Kaufling | Payam
Perkins | Randall | Kaufling | Payam
McCain | Samuel | Vollman | Shanta
Jones | Vance | Vollman | Shanta
Walsh | Alana | Mourgos | Kevin
Feeney | Kevin | Mourgos | Kevin
OConnell | Donald | Mourgos | Kevin
Grant | Douglas | Mourgos | Kevin

`34x4: 136 data elements`

## Ejercicio gg)
Proveer de una lista de empleados que sean supervisores indicando Nombre y Apellidos de éste que incluya el número de empleados no directores de departamento que dicho supervisor supervisa, el número de empleados directores de departamento que dicho supervisor supervisa. De estas dos últimas columnas se debe excluir empleados que sean supervisores.

> Si vemos el problema por partes, se puede resolver utilizando tablas intermedias. Una de ellas debería de identificar los Subalternos de cada Supervisor. La otra, los directores Supervisados.

```SQL
    /* Subordinados NO directores */
    SELECT
        M.employee_id AS Id,
        COUNT(*)      AS NumSub,
        0             AS NumDir
    FROM
        EMPLOYEES AS M,
        EMPLOYEES AS E
    WHERE
        M.employee_id = E.manager_id
        AND E.employee_id NOT IN (
            SELECT Dep.manager_id
            FROM DEPARTMENTS AS Dep
            WHERE Dep.manager_id IS NOT NULL
        )
    GROUP BY
        M.employee_id

    UNION ALL

    /* Subordinados que SÍ son directores */
    SELECT
        M.employee_id AS Id,
        0             AS NumSub,
        COUNT(*)      AS NumDir
    FROM
        EMPLOYEES AS M,
        EMPLOYEES AS E
    WHERE
        M.employee_id = E.manager_id
        AND E.employee_id IN (
            SELECT Dep.manager_id
            FROM DEPARTMENTS AS Dep
            WHERE Dep.manager_id IS NOT NULL
        )
    GROUP BY
        M.employee_id
```

Id  | NumSub | NumDir
--- | ------ | --
100 | 10 | 0
103 | 4 | 0
108 | 5 | 0
114 | 5 | 0
120 | 8 | 0
121 | 8 | 0
122 | 8 | 0
123 | 8 | 0
124 | 8 | 0
145 | 6 | 0
146 | 6 | 0
147 | 6 | 0
148 | 6 | 0
149 | 6 | 0
201 | 1 | 0
205 | 1 | 0
100 | 0 | 4
101 | 0 | 5
102 | 0 | 1


`19x3: 57 data elements`

```SQL
SELECT
    Super.last_name  AS "Apellido Supervisor",
    Super.first_name AS "Nombre Supervisor",
    SUM(Supervisados.Sub) AS "Nº Subordinados",
    SUM(Supervisados.Dir) AS "Nº Directores Supervisados"
FROM
    EMPLOYEES AS Super,
    (
        SELECT
            M.employee_id AS Id,
            COUNT(*)      AS Sub,
            0             AS Dir
        FROM EMPLOYEES AS M, EMPLOYEES AS E
        WHERE
            M.employee_id = E.manager_id
            AND E.employee_id NOT IN (
                SELECT Dep.manager_id
                FROM DEPARTMENTS AS Dep
                WHERE Dep.manager_id IS NOT NULL
            )
        GROUP BY M.employee_id

        UNION ALL

        SELECT
            M.employee_id AS Id,
            0             AS Sub,
            COUNT(*)      AS Dir
        FROM EMPLOYEES AS M, EMPLOYEES AS E
        WHERE
            M.employee_id = E.manager_id
            AND E.employee_id IN (
                SELECT Dep.manager_id
                FROM DEPARTMENTS AS Dep
                WHERE Dep.manager_id IS NOT NULL
            )
        GROUP BY M.employee_id
    ) AS Supervisados
WHERE
    Super.employee_id = Supervisados.Id
GROUP BY
    Super.employee_id, Super.last_name, Super.first_name
ORDER BY
    Super.last_name, Super.first_name
;
```

Apellido Supervisor | Nombre Supervisor | Nº Subordinados | Nº Directores Supervisados
-- | -- | -- | --
Cambrault | Gerald | 6 | 0
De Haan | Lex | 0 | 1
Errazuriz | Alberto | 6 | 0
Fripp | Adam | 8 | 0
Greenberg | Nancy | 5 | 0
Hartstein | Michael | 1 | 0
Higgins | Shelley | 1 | 0
Hunold | Alexander | 4 | 0
Kaufling | Payam | 8 | 0
King | Steven | 10 | 4
Kochhar | Neena | 0 | 5
Mourgos | Kevin | 8 | 0
Partners | Karen | 6 | 0
Raphaely | Den | 5 | 0
Russell | John | 6 | 0
Vollman | Shanta | 8 | 0
Weiss | Matthew | 8 | 0
Zlotkey | Eleni | 6 | 0


`18x4: 72 data elements`


## Ejercicio hh)
Realizar una lista de directores de departamento con sus nombres y apellidos, incluyendo: el número de empleados pertenecientes al departamento que dirige y que son supervisores, el sueldo medio de todos los empleados de su departamento que no son supervisores. Esta lista sólo debe incluir directores que superen en un 10% el salario promedio del resto de directores de departamento de la empresa que no sean supervisores.

Exploremos como hacerla con tablas intermedias:

### Supervisores
```SQL
SELECT DISTINCT
    E2.MANAGER_ID AS supervisor_id
FROM EMPLOYEES AS E2
WHERE E2.MANAGER_ID IS NOT NULL
;
```

supervisor_id
--
100.0
102.0
103.0
101.0
108.0
114.0
120.0
121.0
122.0
123.0
124.0
145.0
146.0
147.0
148.0
149.0
201.0
205.0

`18x1: 18 data elements`

### Supervisores también directores
````SQL
SELECT
    D.MANAGER_ID   AS director_id,
    COUNT(*)       AS num_supervisores
FROM DEPARTMENTS AS D,
     EMPLOYEES   AS E
WHERE
    D.DEPARTMENT_ID = E.DEPARTMENT_ID
    AND E.EMPLOYEE_ID IN (
        SELECT DISTINCT
            E2.MANAGER_ID
        FROM EMPLOYEES AS E2
        WHERE E2.MANAGER_ID IS NOT NULL
    )
GROUP BY
    D.MANAGER_ID
````

director_id | num_supervisores
-- | --
100.0 | 3
103.0 | 1
108.0 | 1
114.0 | 1
121.0 | 5
145.0 | 5
201.0 | 1
205.0 | 1

`8x2: 16 data elements`

### Directores
```SQL
SELECT
    D.MANAGER_ID   AS director_id,
    D.DEPARTMENT_ID
FROM DEPARTMENTS AS D
WHERE D.MANAGER_ID IS NOT NULL
;
```

director_id | department_id
-- | --
200.0 | 10
201.0 | 20
114.0 | 30
203.0 | 40
121.0 | 50
103.0 | 60
204.0 | 70
145.0 | 80
100.0 | 90
108.0 | 100
205.0 | 110

`11x2: 22 data elements`

Final
````SQL
SELECT
    Dir.first_name,
    Dir.last_name,
    Sup.num_supervisores,
    AvgNS.avg_salary_nosuper
FROM
    EMPLOYEES AS Dir,

    (
        SELECT
            D.MANAGER_ID   AS director_id,
            COUNT(*)       AS num_supervisores
        FROM DEPARTMENTS AS D,
             EMPLOYEES   AS E
        WHERE
            D.DEPARTMENT_ID = E.DEPARTMENT_ID
            AND E.EMPLOYEE_ID IN (
                SELECT DISTINCT
                    E2.MANAGER_ID
                FROM EMPLOYEES AS E2
                WHERE E2.MANAGER_ID IS NOT NULL
            )
        GROUP BY
            D.MANAGER_ID
    ) AS Sup,

    (
        SELECT
            D.MANAGER_ID   AS director_id,
            AVG(E.SALARY)  AS avg_salary_nosuper
        FROM DEPARTMENTS AS D,
             EMPLOYEES   AS E
        WHERE
            D.DEPARTMENT_ID = E.DEPARTMENT_ID
            AND E.EMPLOYEE_ID NOT IN (
                SELECT DISTINCT
                    E2.MANAGER_ID
                FROM EMPLOYEES AS E2
                WHERE E2.MANAGER_ID IS NOT NULL
            )
        GROUP BY
            D.MANAGER_ID
    ) AS AvgNS

WHERE
    Dir.EMPLOYEE_ID = Sup.director_id
    AND Dir.EMPLOYEE_ID = AvgNS.director_id
    AND Dir.SALARY > 1.10 * (
        SELECT
            AVG(E.SALARY)
        FROM EMPLOYEES AS E
        WHERE
            E.EMPLOYEE_ID IN (
                SELECT
                    D.MANAGER_ID
                FROM DEPARTMENTS AS D
                WHERE D.MANAGER_ID IS NOT NULL
            )
            AND E.EMPLOYEE_ID NOT IN (
                SELECT DISTINCT
                    E2.MANAGER_ID
                FROM EMPLOYEES AS E2
                WHERE E2.MANAGER_ID IS NOT NULL
            )
    )
ORDER BY
    Dir.last_name,
    Dir.first_name
;
````

first_name | last_name | num_supervisores | avg_salary_nosuper
-- | -- | -- | --
Adam | Fripp | 5 | 3000.000000
Nancy | Greenberg | 1 | 7920.000000
Michael | Hartstein | 1 | 6000.000000
Shelley | Higgins | 1 | 8300.000000
Alexander | Hunold | 1 | 4950.000000
Den | Raphaely | 1 | 2780.000000
John | Russell | 5 | 8396.551724

`7x4: 28 data elements`


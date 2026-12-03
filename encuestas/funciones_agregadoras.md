# Funciones agregadoras en variables calculadas

Las funciones agregadoras permiten que la expresión de una variable calculada (varcal) use un valor agregado de **varias personas del hogar**: una suma, un máximo, un conteo, etc.

Implementación:

- [reconocer_agregadores](../operaciones_ut2016/funciones_triggers_de_esquema_encu_etoi152.sql): separa la llamada en función, expresión y filtro.
- [reemplazar_agregadores_nueva.sql](reemplazar_agregadores_nueva.sql): genera una función SQL en el esquema `dbx` para cada agregador y reemplaza la llamada por la invocación a esa función. Es la versión vigente. [reemplazar_agregadores.fun](reemplazar_agregadores.fun) es la versión anterior: no incluye `relacion*` ni `maxipd`/`minipd`.

## Sintaxis

```
@(funcion@expresion@filtro)@
```

| Parte       | Obligatoria | Descripción |
|-------------|-------------|-------------|
| `funcion`   | sí | Nombre del agregador (ver tabla abajo). |
| `expresion` | sí | Expresión sobre variables de la persona. Es lo que se suma, cuenta, maximiza, etc. |
| `filtro`    | no | Condición booleana que deben cumplir las personas incluidas. Si se omite, se toman todas. |

Los espacios alrededor de cada parte se ignoran. Las variables se escriben con su nombre normal (`edad`, `i3_x`); internamente se traducen a `pla_<variable>` de las tablas planas.

Ejemplos:

```
t55 > @(sumap@ i3_x + i3_t @ edad>14)@
@(contarc@ edad @ edad>=18)@
@(maxipd@ ioph_neto_imp @ cond_activ=1)@
```

## Expresiones y filtros

Tanto la expresión como el filtro pueden ser **cualquier expresión SQL**, no solo un nombre de variable:

```
@(sumap@ i3_x + i3_t @ edad>14)@
@(maxipd@ coalesce(ing_lab,0) + coalesce(ing_nolab,0) @ cond_activ=1 and edad>=18)@
```

`comun.reemplazar_variables` antepone `pla_` a cada identificador. Respeta las palabras reservadas (`AND`, `OR`, `NOT`, `CASE`, `IS NULL`, `IN`, etc.), los literales y los nombres de funciones (`coalesce(...)`). La expresión se copia tal cual dentro del agregado (`SUM`, `MAX`, `MIN` o `COUNT`) y el filtro va en el `WHERE`.

Restricciones y comportamientos a tener en cuenta:

- **No usar `@`** dentro de la expresión ni del filtro, porque es el separador. Sí se puede terminar la expresión con `)` pegado al `@`, como en `@(maxipd@ coalesce(inglab,0)@ cond_activ=1)@`. Antes de la corrección de 2026-12 esto daba error de sintaxis: el agregador se cortaba en el primer `)@` y a la función generada le faltaba el paréntesis de cierre.
- **Divisiones:** `reemplazar_variables` convierte `/` en `::numeric/`, así que una expresión con división da `numeric`. Con `sumap`, `maxip`, `minip` o `relacion*` (que devuelven enteros), el resultado se redondea. En esos casos, usar `sumapd`, `maxipd` o `minipd`.
- **`/` en el nombre de la función generada:** el nombre de la función `dbx` es el texto de la llamada, pero con cada `/` reemplazado por `:`. Por ejemplo, `@(maxipd@ ingtot/2 @ ...)@` genera `dbx."@(maxipd@ ingtot:2 @ ...)@"`. Esto es necesario porque, después de `reemplazar_agregadores`, los generadores de triggers y vistas aplican `reemplazar_variables` a toda la expresión. Ese paso convertiría el `/` del nombre en `::numeric/`, y la llamada apuntaría a una función inexistente (error "no existe la función…", con la sugerencia de agregar conversiones de tipo). Antes de la corrección de 2026-12 esto fallaba para cualquier agregador con `/`.
- **`sumap` / `sumapd` evalúan la expresión completa:** se genera `SUM(CASE WHEN expr > 0 THEN expr ELSE NULL END)`. Lo que se descarta cuando es ≤ 0 es el resultado de toda la expresión, no cada variable por separado. Por ejemplo, en `i3_x + i3_t`, si `i3_x = -9` (no respuesta) e `i3_t = 20`, se suma `11`. Si hay que excluir códigos negativos de cada variable, hacerlo en la expresión (`CASE WHEN i3_x > 0 THEN i3_x ELSE 0 END + ...`) o en el filtro.
- **Nulos:** si alguna variable de la expresión es nula, la expresión entera da nula y esa persona no aporta al agregado. Usar `coalesce` si corresponde.
- **`contarc` / `contarc_per` cuentan expresiones no nulas:** `COUNT(expresion)` cuenta las personas cuya expresión no es nula, sin mirar su valor. Las condiciones van en el **filtro**, no en la expresión:

  | Escrito                       | Qué cuenta |
  |-------------------------------|------------|
  | `@(contarc@ edad>18)@`        | ❌ Todas las personas con `edad` cargada (`edad>18` da `true` o `false`, ambos no nulos). |
  | `@(contarc@ edad @ edad>18)@` | ✅ Las personas mayores de 18. |

- **Variables de `i1` en `contarc_per`:** para las personas sin formulario individual, las variables de `i1` son nulas. Si la expresión o el filtro usan variables de `i1`, esas personas no se cuentan. Para contarlas, usar variables de `s1p`.

## Funciones disponibles

### Por hogar (se invocan con `(enc,hog)`)

| Función       | Calcula | Tipo de retorno | Notas |
|---------------|---------|-----------------|-------|
| `sumap`       | `SUM` de la expresión | `BIGINT` | Solo suma valores **> 0**; los valores ≤ 0 (p. ej. códigos de no respuesta negativos) se ignoran. |
| `sumapd`      | `SUM` de la expresión | `numeric` | Igual que `sumap`, para variables decimales. |
| `maxip`       | `MAX` de la expresión | `INTEGER` | |
| `minip`       | `MIN` de la expresión | `INTEGER` | |
| `maxipd`      | `MAX` de la expresión | `numeric` | Igual que `maxip`, para variables decimales. |
| `minipd`      | `MIN` de la expresión | `numeric` | Igual que `minip`, para variables decimales. |
| `contarc`     | `COUNT` de la expresión | `BIGINT` | Cuenta las personas con la expresión **no nula**. Recorre `s1p INNER JOIN i1`. |
| `contarc_per` | `COUNT` de la expresión | `BIGINT` | Cuenta personas **tengan o no formulario individual** (`s1p LEFT JOIN i1`). Para que cuente a quienes no tienen individual, la expresión debe usar variables de `s1p` (las de `i1` son nulas para esas personas). Ver *Atención* abajo. |

Las versiones enteras (`maxip`, `minip`, `sumap`) aplicadas a una variable decimal **truncan/redondean** el resultado: para variables decimales usar siempre la versión con sufijo `d`.

Tablas que intervienen: `plana_i1_ i1`, `plana_s1_p s1p` (personas), `plana_s1_ s1` (hogar), `plana_tem_ t` y, si la operación tiene formulario `A1`, `plana_a1_ a1`. Por eso la expresión y el filtro pueden usar variables de cualquiera de esos formularios.

### Por persona (se invocan con `(enc,hog,mie)`)

Agregan sobre las **otras personas del hogar relacionadas con la persona actual**. Se usan en variables calculadas a nivel persona.

| Función          | Calcula | Tipo de retorno |
|------------------|---------|-----------------|
| `relacionmax`    | `MAX` de la expresión | `INTEGER` |
| `relacionmin`    | `MIN` de la expresión | `INTEGER` |
| `relacioncontar` | `COUNT` de la expresión | `INTEGER` |

En el filtro, `p_mie` o `nmiembro` representan el número de miembro de la persona actual. Por ejemplo, la edad máxima de los hijos de la persona (cuando `p6_a` indica el número de miembro de la madre/padre):

```
@(relacionmax@edad@p6_a=nmiembro)@
@(relacionmax@edad@edad>=0 and edad<=24 and p5=8 and p6_a=p_mie)@
```

En la expresión se puede escribir `s1p.<variable>` para referirse explícitamente a la columna de `plana_s1_p`.

## Cómo funciona por dentro

1. `reemplazar_agregadores` busca todas las ocurrencias de `@( ... )@` en la expresión.
2. Para cada una, busca el texto exacto en `dbx.funciones_automaticas`:
   - **Si ya existe**, reutiliza la función generada antes.
   - **Si no existe**, la separa con `reconocer_agregadores`, valida que el nombre de función esté permitido (si no, da el error `No se reconoce la funcion agregada ...`), genera `CREATE FUNCTION dbx."<texto>"(...)`, la ejecuta y la registra en `dbx.funciones_automaticas`.
3. Reemplaza el texto por `dbx."<texto>"(enc,hog)` (o `(enc,hog,mie)` para `relacion*`).

El nombre de la función generada es el propio texto `@(...)@`, con cada `/` reemplazado por `:` (ver *Expresiones y filtros*). Si supera los 56 caracteres, se trunca y se le agrega un sufijo numérico `_0001`, `_0002`, … (límite de 63 caracteres de los identificadores de PostgreSQL).

Se invoca desde `generar_trigger_variables_calculadas`, `generar_vista_variables_calculadas` y `evaluar_varcal_opciones_excluyentes`.

### Consecuencia del cacheo

Como las funciones se reutilizan por texto exacto, **modificar `reemplazar_agregadores` no cambia las funciones ya generadas**: las varcal existentes siguen usando el código viejo. Ver la sección siguiente.

## Modificar una función agregadora existente

Cuando se cambia cómo se genera un agregador (su consulta, tipo de retorno o parámetros), hay que regenerar las funciones `dbx` que ya existen. Estos pasos se hacen **en la base de cada operación** afectada.

1. **Instalar la nueva versión** de `encu.reemplazar_agregadores` (ejecutar `reemplazar_agregadores_nueva.sql`). Si se agregó un nombre de función, también `varcal_dependencias_vw.sql`.

2. **Ver qué funciones generadas hay** de ese agregador. En los ejemplos, el agregador es `contarc_per`; reemplazarlo por el que corresponda.

   ```sql
   SELECT fun_fun, fun_abreviado, fun_codigo
     FROM dbx.funciones_automaticas
    WHERE fun_fun ~ '^@\(\s*contarc_per\s*@';
   ```

3. **Solo si cambia el tipo de retorno o los parámetros**: borrar las funciones en `dbx`. `CREATE OR REPLACE FUNCTION` no puede cambiar el tipo de retorno de una función existente. Si solo cambia el cuerpo de la consulta, este paso no hace falta.

   ```sql
   SELECT format('DROP FUNCTION dbx.%I(%s);', fun_abreviado,
                 CASE WHEN fun_abreviado ~ '^@\(\s*relacion' THEN 'integer, integer, integer'
                      ELSE 'integer, integer' END)
     FROM dbx.funciones_automaticas
    WHERE fun_fun ~ '^@\(\s*contarc_per\s*@';
   ```

   Ejecutar las sentencias `DROP` que devuelve la consulta. Si alguna falla porque otro objeto depende de ella (por ejemplo, la vista de variables calculadas), resolver esa dependencia antes. Usar `CASCADE` borra también el objeto dependiente, que después hay que volver a generar.

4. **Borrar las filas del caché** para que se vuelvan a generar:

   ```sql
   DELETE FROM dbx.funciones_automaticas
    WHERE fun_fun ~ '^@\(\s*contarc_per\s*@';
   ```

5. **Recompilar las variables calculadas** desde la aplicación: menú *procesamiento* → *Compilar (o probar) variables calculadas*, con variable `#todo`. Para que se recalculen y graben los valores ya guardados, tildar *compilar, volver a calcular todas las variables y grabar resultados*. Al compilar, `reemplazar_agregadores` no encuentra las funciones en el caché y las crea de nuevo con el código actual.

6. **Verificar** que `dbx.funciones_automaticas` tenga otra vez las filas, con el `fun_codigo` nuevo (repetir la consulta del paso 2).

Si en el paso 2 no aparece ninguna fila, ninguna varcal de esa operación usa el agregador y alcanza con el paso 1.

## Agregar una función agregadora nueva

1. En `reemplazar_agregadores_nueva.sql`:
   - agregar el nombre a la lista de funciones permitidas (`IF coalesce(v_funcion,'') not in (...)`);
   - agregar o extender la rama `if/elseif` que define `v_return_fun` (tipo de retorno), `v_lista_select` (el agregado) y, si hace falta, `v_from1`/`v_from2` (joins), `v_where` (filtro por encuesta/hogar), `v_param_fun` y `v_param_call`. Si la tabla base del `FROM` no es `i1`, los joins y el `WHERE` no deben depender de columnas de `i1` (ver la rama de `contarc`).
2. En [varcal_dependencias_vw.sql](varcal_dependencias_vw.sql): agregar el nombre a la regex que excluye nombres de funciones. Si no, la vista de dependencias lo toma como si fuera una variable.
3. Agregar un ejemplo de prueba al final de `reemplazar_agregadores_nueva.sql`.
4. `reconocer_agregadores` no necesita cambios: no valida nombres.

## Atención

- **Agregadores con `/` generados antes de la corrección de 2026-12:** quedaron en el caché con `/` en el nombre y siguen fallando hasta regenerarlos. Como el nombre cambia, hay que borrar la función vieja y la fila (pasos 3 y 4 de *Modificar una función agregadora existente*, usando este filtro). Para detectarlos:

  ```sql
  SELECT fun_fun, fun_abreviado
    FROM dbx.funciones_automaticas
   WHERE fun_abreviado LIKE '%/%';
  ```

- **`contarc_per` antes de la corrección de 2026-12:** la versión nueva unía `plana_s1_` y `plana_tem_` y filtraba el `WHERE` por columnas de `i1`. Con el `LEFT JOIN`, las personas sin fila en `plana_i1_` quedaban con `i1.*` nulo y se descartaban, así que no se contaban: se comportaba igual que `contarc`. Ahora esos joins y el `WHERE` van por `s1p`/`s1`, como en la versión anterior (`.fun`). Las funciones `contarc_per` generadas antes de la corrección siguen con el código viejo hasta regenerarlas (ver *Modificar una función agregadora existente*). Para detectarlas:

  ```sql
  SELECT fun_fun, fun_codigo ~ 'WHERE\s+i1\.pla_enc' AS generada_con_error
    FROM dbx.funciones_automaticas
   WHERE fun_fun ~ '^@\(\s*contarc_per\s*@';
  ```

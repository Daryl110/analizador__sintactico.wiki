BNF's del analizador sintáctico
- código completo:<br>
<code>
statement::=(assignment_statement';'
|arrow_function_statement';'
|arrow_function_statement';'
|function_statement';'
|for_statement';'
|until_statement';'
|if_statement';'
|incremental_decremental_operator_statement';'
|invoke_function_statement';' | (assignment_statement';'
|arrow_function_statement';'
|arrow_function_statement';'
|function_statement';'
|for_statement';'
|until_statement';'
|if_statement';'
|incremental_decremental_operator_statement';'
|invoke_function_statement';') statement)
</code><br>
<code>
switch_statement::='switch' '('(logical_expression|expression)')' '{'case_statement ('default'':' (statement)? (('break'|'return'(expression)?)';')?)'}'
case_statement::=('case' (logical_expression|expression) ':' | 'case' logical_expression ':' case_statement) (statement)? (('break'|'return'(expression)?)';')?
while_statement::='while' '('logical_expression')' '{' ((statement)?(('break'|'return'(expression)?)';')?) '}'
foreach_statement::='foreach''('datatype identifier':'identifier')''{' ((statement)?(('break'|'return'(expression)?)';')?) '}'
arrow_function_statement::= '('(parameters)?')''->''{'((statement)('return'(expression)?';')?)'}'
for_statement::= 'for''(''number' identifier';'logical_expression';'identifier incremental_decremental_operator_statement')''{'((statement)?(('break'|'return'(expression)?)';')?)'}'
until_statement::= 'until''('logical_expression')''{'((statement)?(('break'|'return'(expression)?)';')?)'}'
if_statement::= 'if''('logical_expression')''{'((statement)?(('break'|'return'(expression)?)';')?)'}' (else_statement)?
else_statement::='else'(if_statement|'{'((statement)?(('break'|'return'(expression)?)';')?)'}')
incremental_decremental_operator_statement::= identifier ('++'|'--'|'**')
function_statement::= 'function' return_type identifier'('parameters')''{'((statement)?('return'(expression)?';')?)'}'
invoke_function_statement::=identifier'('identifiers')'
</code><br>
<code>
assignment_statement::= simple_assignment|sum_assignment|others_assignment
simple_assignment::=datatype? identifier('=' (expression|invoke_function_statement))?';'
sum_assignment::=identifier '+=' (numeric_expression |character_expression|string_complement)
others_assignment::=identifier ('-='|'*='|'/='|'%=') (numeric_expression)
</code><br>
<code>
expression::=numeric_expression|string_complement|logical_expression|relational_expression|'('expression')'|character_expression|array_value_assignament
logical_expression ::= (("!")?  (relational_expression|"true" | "false")) | (("!")?  (relational_expression|"true" | "false") ("&&" | "||")) (logical_expression|'('logical_expression ')') |'('logical_expression ')'
relational_expression::= ( expression( ">" | "<" | "<=" | ">=" | "==" | "!=" ) expression)
numeric_expression ::= (((( numeric_value( "+"| "-"| "*" | "/" | "%" | "^" ) numeric_expression )|numeric_value)|(( numeric_value( "+"| "-"| "*" | "/" | "%" | "^" ) numeric_value)|numeric_value))|'('numeric_expression')' numeric_expression?  )
character_expression::=char_value
</code><br>
<code>
char_value::=(identifier|char)
numeric_value::=(identifier|number)
string_value::=(identifier|string_complement)
array_value::= (expression | array_value','expression)
array_value_assignament::= '['array_value']'
string_complement::= ( (string|identifier)(( "+" ) (string|identifier))?) | ( (string|identifier)(( "+" ) (string|identifier))?)string_complement
</code><br>
<code>
char::= "'"'\'?."'"
identifiers::= expression| expression',' identifiers
identifier::= (word('_')?|word('_')?(digits|word))(identifier)?
number::= ('+'|'-')? digits('.'digits)?
word::= ([a-z]|[A-Z])|([a-z]|[A-Z]) word
digits::= (digit|digits digit)
digit::= [0-9]
string::= ('"'[^"]*'"'|"'"[^']*"'")
parameters::= (datatype identifier| parameters',' datatype identifier)
return_type::= ('void'|datatype)
datatype::= ('number'|'string'|'char'|'boolean'|'any')
</code><br><code>
array_func_pow::= (identifier|'('array_value_assignament')')'.''pow''('numeric_expression')'';'
array_func_sum::= (identifier|'('array_value_assignament')')'.''sum''('')'';'
array_func_subtract::= (identifier|'('array_value_assignament')')'.''subtract''('')'';'
array_func_proliferation::= (identifier|'('array_value_assignament')')'.''poliferation''('numeric_expression')'';'
array_func_search::= (identifier|'('array_value_assignament')')'.''search''('expression')'';'
array_func_order_by_desc::= (identifier|'('array_value_assignament')')'.''orderByDesc''('')'';'
array_func_order_by_asc::= (identifier|'('array_value_assignament')')'.''orderByAsc''('')'';'
array_func_remove::= (identifier|'('array_value_assignament')')'.''remove''('expression')'';'
array_func_add::= (identifier|'('array_value_assignament')')'.''add''('expression')'';'
array_func_size::= (identifier|'('array_value_assignament')')'.''size''('')'';'
array_func_duplicate::= (identifier|'('array_value_assignament')')'.''duplicate''('')'';'
array_func_pop::= (identifier|'('array_value_assignament')')'.''pop''('')'';'
array_func_reverse::= (identifier|'('array_value_assignament')')'.''reverse''('')'';'
array_func_slicing::= (identifier|'('array_value_assignament')')'.''slicing''('numeric_expression','numeric_expression')'';'
array_func_union::= (identifier|'('array_value_assignament')')'.''union''('array_value_assignament')'';'
array_func_intersection::= (identifier|'('array_value_assignament')')'.''intersection''('array_value_assignament')'';'
array_func_max::= (identifier|'('array_value_assignament')')'.''max''('')'';'
array_func_min::= (identifier|'('array_value_assignament')')'.''min''('')'';'
array_func_strain::= (identifier|'('array_value_assignament')')'.''strain''('arrow_function_statement')'';'
</code><br>

# BNF's Básicos
1. **Tipo de dato**<br>
- BNF Gráfico<br>
![](https://raw.githubusercontent.com/Daryl110/analizador__sintactico/master/src/main/resources/BNF/datatype.png)
- BNF<br>
`datatype::= ('number'|'string'|'char'|'boolean'|'any')`
2. **Tipo de retorno**<br>
- BNF Gráfico<br>
![](https://raw.githubusercontent.com/Daryl110/analizador__sintactico/master/src/main/resources/BNF/return_type.png)
- BNF<br>
`return_type::= ('void'|datatype)`
3. **Parámetros**<br>
- BNF Gráfico<br>
![](https://raw.githubusercontent.com/Daryl110/analizador__sintactico/master/src/main/resources/BNF/parameters.png)
- BNF<br>
`parameters::= (datatype identifier| parameters',' datatype identifier)`
4. **Cadenas**<br>
- BNF Gráfico<br>
![](https://raw.githubusercontent.com/Daryl110/analizador__sintactico/master/src/main/resources/BNF/string.png)
- BNF<br>
`string::= ('"'[^"]*'"'|"'"[^']*"'")`
5. **Dígito**<br>
- BNF Gráfico<br>
![](https://raw.githubusercontent.com/Daryl110/analizador__sintactico/master/src/main/resources/BNF/digit.png)
- BNF<br>
`digit::= [0-9]`
6. **Dígitos**<br>
- BNF Gráfico<br>
![](https://raw.githubusercontent.com/Daryl110/analizador__sintactico/master/src/main/resources/BNF/digits.png)
- BNF<br>
`digits::= (digit|digits digit)`
7. **Palabra**<br>
- BNF Gráfico<br>
![](https://raw.githubusercontent.com/Daryl110/analizador__sintactico/master/src/main/resources/BNF/word.png)
- BNF<br>
`word::= ([a-z]|[A-Z])|([a-z]|[A-Z]) word`
8. **Numero**<br>
- BNF Gráfico<br>
![](https://raw.githubusercontent.com/Daryl110/analizador__sintactico/master/src/main/resources/BNF/number.png)
- BNF<br>
`number::= ('+'|'-')? digits('.'digits)?`
9. **Identificador**<br>
- BNF Gráfico<br>
![](https://raw.githubusercontent.com/Daryl110/analizador__sintactico/master/src/main/resources/BNF/identifier.png)
- BNF<br>
`identifier::= (word('_')?|word('_')?(digits|word))(identifier)?`
10. **Carácter**<br>
- BNF Gráfico<br>
![](https://raw.githubusercontent.com/Daryl110/analizador__sintactico/master/src/main/resources/BNF/char.png)
- BNF<br>
`char::= "'"'\'?."'"`
# Gramáticas
1. **Concatenación de Cadenas**<br>
- Definición Formal<br>
Σ={`ASCII`}, St={`+`}, Snt={`string`,`identifier`}
- BNF Gráfico<br>
![](https://raw.githubusercontent.com/Daryl110/analizador__sintactico/master/src/main/resources/BNF/string_complement.png)
- BNF<br>
`string_complement::= ( (string|identifier)(( "+" ) (string|identifier))?) | ( (string|identifier)(( "+" ) (string|identifier))?)string_complement`
2. **Valor de Array**<br>
- Definición Formal<br>
Σ={`ASCII`}, St={`,`}, Snt={`expression`}
- BNF Gráfico<br>
![](https://raw.githubusercontent.com/Daryl110/analizador__sintactico/master/src/main/resources/BNF/array_value.png)
- BNF<br>
`array_value::= (expression | array_value','expression)`
3. **Asignación de valores para un Array**<br>
- Definición Formal<br>
Σ={`ASCII`}, St={`[`,`]`}, Snt={`array_value`}
- BNF Gráfico<br>
![](https://raw.githubusercontent.com/Daryl110/analizador__sintactico/master/src/main/resources/BNF/array_value_assignament.png)
- BNF<br>
`array_value_assignament::= '['array_value']'`
4. **Valor Cadena**<br>
- Definición Formal<br>
Σ={`ASCII`}, St={}, Snt={`identifier`, `string_complement`}
- BNF Gráfico<br>
![](https://raw.githubusercontent.com/Daryl110/analizador__sintactico/master/src/main/resources/BNF/string_value.png)
- BNF<br>
`string_value::=(identifier|string_complement)`
5. **Valor Numérico**<br>
- Definicion Formal<br>
Σ={`ASCII`}, St={}, Snt={`identifier`, `number`}
- BNF Gráfico<br>
![](https://raw.githubusercontent.com/Daryl110/analizador__sintactico/master/src/main/resources/BNF/numeric_value.png)
- BNF<br>
`numeric_value::=(identifier|number)`
6. **Valor Carácter**<br>
- Definición Formal<br>
Σ={`ASCII`}, St={}, Snt={`identifier`, `char`}
- BNF Gráfico<br>
![](https://raw.githubusercontent.com/Daryl110/analizador__sintactico/master/src/main/resources/BNF/char_value.png)
- BNF<br>
`char_value::=(identifier|char)`
7. **Expresión Carácter**<br>
- Definición Formal<br>
Σ={`ASCII`}, St={}, Snt={`char_value`}
- BNF Gráfico<br>
![](https://raw.githubusercontent.com/Daryl110/analizador__sintactico/master/src/main/resources/BNF/character_expression.png)
- BNF<br>
`character_expression::=char_value`
8. **Expresión Numérica**<br>
- Definición Formal<br>
Σ={`ASCII`}, St={`+`, `-`, `*`, `/`, `%`, `^`, `(`, `)`}, Snt={`numeric_value`, `numeric_expression`}
- BNF Gráfico<br>
![](https://raw.githubusercontent.com/Daryl110/analizador__sintactico/master/src/main/resources/BNF/numeric_expression.png)
- BNF<br>
`numeric_expression::=(((( numeric_value( "+"| "-"| "*" | "/" | "%" | "^" ) numeric_expression )|numeric_value)|(( numeric_value( "+"| "-"| "*" | "/" | "%" | "^" ) numeric_value)|numeric_value))|'('numeric_expression')' numeric_expression?)`
9. **Expresión Relacional**<br>
- Definición Formal<br>
Σ={`ASCII`}, St={`>`, `<`, `>=`, `<=`, `==`, `!=`}, Snt={`expression`}
- BNF Gráfico<br>
![](https://raw.githubusercontent.com/Daryl110/analizador__sintactico/master/src/main/resources/BNF/relational_expression.png)
- BNF<br>
`relational_expression::= ( expression( ">" | "<" | ">=" | "<=" | "==" | "!=" ) expression)`
10. **Expresión Lógica**<br>
- Definición Formal<br>
Σ={`ASCII`}, St={`!`, `true`, `false`, `&&`, `||`, `(`, `)`}, Snt={`relational_expression`, `logical_expression`}
- BNF Gráfico<br>
![](https://raw.githubusercontent.com/Daryl110/analizador__sintactico/master/src/main/resources/BNF/logical_expression.png)
- BNF<br>
`logical_expression ::= (("!")?  (relational_expression|"true" | "false")) | (("!")?  (relational_expression|"true" | "false") ("&&" | "||")) (logical_expression|'('logical_expression ')') |'('logical_expression ')'`
11. **Expresión**<br>
- Definición Formal<br>
Σ={`ASCII`}, St={`(`, `)`}, Snt={`numeric_expression`, `string_complement`, `logical_expression`, `relational_expression`, `expression`, `character_expression`, `array_value_assignament`}
- BNF Gráfico<br>
![](https://raw.githubusercontent.com/Daryl110/analizador__sintactico/master/src/main/resources/BNF/expression.png)
- BNF<br>
`expression::=numeric_expression|string_complement|logical_expression|relational_expression|'('expression')'|character_expression|array_value_assignament
logical_expression ::= (("!")?  (relational_expression|"true" | "false")) | (("!")?  (relational_expression|"true" | "false") ("&&" | "||")) (logical_expression|'('logical_expression ')') |'('logical_expression ')'`
12. **Asignación Simple**<br>
- Definición Formal<br>
Σ={`ASCII`}, St={`=`, `;`}, Snt={`datatype`, `identifier`, `expression`, `array_value`, `invoke_function_statement`}
- BNF Gráfico<br>
![](https://raw.githubusercontent.com/Daryl110/analizador__sintactico/master/src/main/resources/BNF/simple_assignment_1.png)
- BNF<br>
`simple_assignment::=datatype? identifier('=' (expression|array_value|invoke_function_statement))?';'`
13. **Asignación de suma**<br>
- Definición Formal<br>
Σ={`ASCII`}, St={`+=`}, Snt={`identifier`, `numeric_expression`, `character_expression`, `string_complement`}
- BNF Gráfico<br>
![](https://raw.githubusercontent.com/Daryl110/analizador__sintactico/master/src/main/resources/BNF/sum_assignment.png)
- BNF<br>
`sum_assignment::=identifier '+=' (numeric_expression |character_expression|string_complement)`
14. **Otras Asignaciones**<br>
- Definición Formal<br>
Σ={`ASCII`}, St={`-=`, `*=`, `/=`, `%=`}, Snt={`identifier`, `numeric_expression`}
- BNF Gráfico<br>
![](https://raw.githubusercontent.com/Daryl110/analizador__sintactico/master/src/main/resources/BNF/others_assignment.png)
- BNF<br>
`others_assignment::=identifier ('-='|'*='|'/='|'%=') (numeric_expression)`
15. **Sentencia de Asignaciones**<br>
- Definición Formal<br>
Σ={`ASCII`}, St={}, Snt={`simple_assignment`, `sum_assignment`, `others_assignment`}
- BNF Gráfico<br>
![](https://raw.githubusercontent.com/Daryl110/analizador__sintactico/master/src/main/resources/BNF/assignment_statement.png)
- BNF<br>
`assignment_statement::= simple_assignment|sum_assignment|others_assignment`
16. **Sentencia Switch**<br>
- Definición Formal<br>
Σ={`ASCII`}, St={`switch`, `(`, `)`, `{`, `default`, `:`, `break`, `return`, `;`, `}`}, Snt={`logical_expression`, `expression`, `case_statement`, `statement`}
- BNF Gráfico<br>
![](https://raw.githubusercontent.com/Daryl110/analizador__sintactico/master/src/main/resources/BNF/switch_statement.png)
- BNF<br>
`switch_statement::='switch' '('(logical_expression|expression)')' '{'case_statement ('default'':' (statement)? (('break'|'return'(expression)?)';')?)'}'`
17. **Sentencia Case**<br>
- Definición Formal<br>
Σ={`ASCII`}, St={`case`, `:`, `break`, `return`, `;`}, Snt={`logical_expression`, `expression`, `case_statement`, `statement`}
- BNF Gráfico<br>
![](https://raw.githubusercontent.com/Daryl110/analizador__sintactico/master/src/main/resources/BNF/case_statement.png)
- BNF<br>
`case_statement::=('case' (logical_expression|expression) ':' | 'case' logical_expression ':' case_statement) (statement)? (('break'|'return'(expression)?)';')?`
18. **Sentencia While**<br>
- Definición Formal<br>
Σ={`ASCII`}, St={`while`, `(`, `)`, `{`, `break`, `return`, `;`, `}`}, Snt={`logical_expression`, `expression`, `case_statement`, `statement`}
- BNF Gráfico<br>
![](https://raw.githubusercontent.com/Daryl110/analizador__sintactico/master/src/main/resources/BNF/while_statement.png)
- BNF<br>
`while_statement::='while' '('logical_expression')' '{' ((statement)?(('break'|'return'(expression)?)';')?) '}'`
19. **Sentencia Foreach**<br>
- Definición Formal<br>
Σ={`ASCII`}, St={`foreach`, `(`, `:`, `)`, `{`, `break`, `return`, `;`, `}`}, Snt={`datatype`, `identifier`, `expression`, `statement`}
- BNF Gráfico<br>
![](https://raw.githubusercontent.com/Daryl110/analizador__sintactico/master/src/main/resources/BNF/foreach_statement.png)
- BNF<br>
`foreach_statement::='foreach''('datatype identifier':'identifier')''{' ((statement)?(('break'|'return'(expression)?)';')?) '}'`
20. **Sentencia Función Flecha**<br>
- Definición Formal<br>
Σ={`ASCII`}, St={`(`, `)`, `->`, `{`, `return`, `;`, `}`}, Snt={`parameters`, `expression`, `statement`}
- BNF Gráfico<br>
![](https://raw.githubusercontent.com/Daryl110/analizador__sintactico/master/src/main/resources/BNF/arrow_function_statement.png)
- BNF<br>
`arrow_function_statement::= '('(parameters)?')''->''{'((statement)('return'(expression)?';')?)'}'`
21. **Sentencia For**<br>
- Definición Formal<br>
Σ={`ASCII`}, St={`for`, `(`, `number`, `)`, `{`, `return`, `;`, `}`}, Snt={`identifier`, `expression`, `statement`, `incremental_decremental_operator_statement`}
- BNF Gráfico<br>
![](https://raw.githubusercontent.com/Daryl110/analizador__sintactico/master/src/main/resources/BNF/for_statement.png)
- BNF<br>
`for_statement::= 'for''(''number' identifier';'logical_expression';'identifier incremental_decremental_operator_statement')''{'((statement)?(('break'|'return'(expression)?)';')?)'}'`
22. **Sentencia Until**<br>
- Definición Formal<br>
Σ={`ASCII`}, St={`until`, `(`, `)`, `{`, `return`, `break`, `;`, `}`}, Snt={`logical_expression`, `expression`, `statement`}
- BNF Gráfico<br>
![](https://raw.githubusercontent.com/Daryl110/analizador__sintactico/master/src/main/resources/BNF/until_statement.png)
- BNF<br>
`until_statement::= 'until''('logical_expression')''{'((statement)?(('break'|'return'(expression)?)';')?)'}'`
23. **Sentencia If**<br>
- Definición Formal<br>
Σ={`ASCII`}, St={`if`, `(`, `)`, `{`, `return`, `break`, `;`, `}`}, Snt={`logical_expression`, `expression`, `statement`}
- BNF Gráfico<br>
![](https://raw.githubusercontent.com/Daryl110/analizador__sintactico/master/src/main/resources/BNF/if_statement.png)
- BNF<br>
`if_statement::= 'if''('logical_expression')''{'((statement)?(('break'|'return'(expression)?)';')?)'}' (else_statement)?`
24. **Sentencia Else**<br>
- Definición Formal<br>
Σ={`ASCII`}, St={`else`, `{`, `return`, `break`, `;`, `}`}, Snt={`if_statement`, `statement`}
- BNF Gráfico<br>
![](https://raw.githubusercontent.com/Daryl110/analizador__sintactico/master/src/main/resources/BNF/else_statement.png)
- BNF<br>
`else_statement::='else'(if_statement|'{'((statement)?(('break'|'return'(expression)?)';')?)'}')`
25. **Sentencia de operación incremental o decremental**<br>
- Definición Formal<br>
Σ={`ASCII`}, St={`++`, `--`, `**`}, Snt={`identifier`}
- BNF Gráfico<br>
![](https://raw.githubusercontent.com/Daryl110/analizador__sintactico/master/src/main/resources/BNF/incremental_decremental_operator_statement.png)
- BNF<br>
`incremental_decremental_operator_statement::= identifier ('++'|'--'|'**')`
26. **Sentencia Función**<br>
- Definición Formal<br>
Σ={`ASCII`}, St={`function`, `(`, `)`, `{`, `return`, `;`, `}`}, Snt={`return_type`, `identifier`, `parameters`, `statement`, `expression`}
- BNF Gráfico<br>
![](https://raw.githubusercontent.com/Daryl110/analizador__sintactico/master/src/main/resources/BNF/function_statement.png)
- BNF<br>
`function_statement::= 'function' return_type identifier'('parameters')''{'((statement)?('return'(expression)?';')?)'}'`
27. **Sentencia de invocación de función**<br>
- Definición Formal<br>
Σ={`ASCII`}, St={`(`, `)`, `,`}, Snt={`identifier`, `expression`}
- BNF Gráfico<br>
![](https://raw.githubusercontent.com/Daryl110/analizador__sintactico/master/src/main/resources/BNF/invoke_function_statement.png)
- BNF<br>
`invoke_function_statement::=identifier'('identifiers')'`
27. **Sentencia**<br>
- Definición Formal<br>
Σ={`ASCII`}, St={`;`}, Snt={`assignment_statement`, `arrow_function_statement`, `function_statement`, `for_statement`, `until_statement`, `if_statement`, `incremental_decremental_operator_statement`, `invoke_function_statement`}
- BNF Gráfico<br>
![](https://raw.githubusercontent.com/Daryl110/analizador__sintactico/master/src/main/resources/BNF/statement.png)
- BNF<br>
`statement::=(assignment_statement';'
|arrow_function_statement';'
|arrow_function_statement';'
|function_statement';'
|for_statement';'
|until_statement';'
|if_statement';'
|incremental_decremental_operator_statement';'
|invoke_function_statement';' | (assignment_statement';'
|arrow_function_statement';'
|arrow_function_statement';'
|function_statement';'
|for_statement';'
|until_statement';'
|if_statement';'
|incremental_decremental_operator_statement';'
|invoke_function_statement';') statement)`

# Funciones

1. **POW**<br>
![](https://raw.githubusercontent.com/Daryl110/analizador__sintactico/master/src/main/resources/BNF/array_func_pow_1.png)<br>
Descripción: Potenciar los valores del arreglo por un valor enviado como parámetro.
2. **SUM**<br>
![](https://raw.githubusercontent.com/Daryl110/analizador__sintactico/master/src/main/resources/BNF/array_func_sum_1.png)<br>
Descripción: Sumar cada valor del arreglo.
3. **SUBTRACT**<br>
![](https://raw.githubusercontent.com/Daryl110/analizador__sintactico/master/src/main/resources/BNF/array_func_subtract_1.png)<br>
Descripción: Restar cada valor del arreglo.
4. **POLIFERATION**<br>
![](https://raw.githubusercontent.com/Daryl110/analizador__sintactico/master/src/main/resources/BNF/array_func_proliferation_1.png)<br>
Descripción: Multiplicar los valores del arreglo por un valor antes dado.
5. **SEARCH**<br>
![](https://raw.githubusercontent.com/Daryl110/analizador__sintactico/master/src/main/resources/BNF/array_func_search_1.png)<br>
Descripción: Retorna un true si el valor está en el arreglo y si no está retornar un false, no importa si el valor se repite retorna true si encuentra por lo menos una coincidencia.
6. **ORDER_BY_DESC**<br>
![](https://raw.githubusercontent.com/Daryl110/analizador__sintactico/master/src/main/resources/BNF/array_func_order_by_desc_1.png)<br>
Descripción: Ordena el arreglo en orden descendente pero si el arreglo es de cadenas de texto  las ordena en orden del alfabeto descendente.
7. **ORDER_BY_ASC**<br>
![](https://raw.githubusercontent.com/Daryl110/analizador__sintactico/master/src/main/resources/BNF/array_func_order_by_asc_1.png)<br>
Descripción: Ordena el arreglo en orden ascendente pero si el arreglo es de cadenas de texto las ordena en orden del alfabeto ascendente.
8. **REMOVE**<br>
![](https://raw.githubusercontent.com/Daryl110/analizador__sintactico/master/src/main/resources/BNF/array_func_remove_1.png)<br>
Descripción: Elimina un valor del arreglo.
9. **ADD**<br>
![](https://raw.githubusercontent.com/Daryl110/analizador__sintactico/master/src/main/resources/BNF/array_func_add_1.png)<br>
Descripción: Añade un valor al arreglo.
10. **SIZE**<br>
![](https://raw.githubusercontent.com/Daryl110/analizador__sintactico/master/src/main/resources/BNF/array_func_size_1.png)<br>
Descripción: Devuelve el tamaño del arreglo.
11. **DUPLICATE**<br>
![](https://raw.githubusercontent.com/Daryl110/analizador__sintactico/master/src/main/resources/BNF/array_func_duplicate_1.png)<br>
Descripción: copia las características de un arreglo.
12. **POP**<br>
![](https://raw.githubusercontent.com/Daryl110/analizador__sintactico/master/src/main/resources/BNF/array_func_pop_1.png)<br>
Descripción: remueve y devuelve el valor en la posición 0 del array.
13. **REVESE**<br>
![](https://raw.githubusercontent.com/Daryl110/analizador__sintactico/master/src/main/resources/BNF/array_func_reverse_1.png)<br>
Descripción: da la vuelta a los valores del array.
14. **SLICING**<br>
![](https://raw.githubusercontent.com/Daryl110/analizador__sintactico/master/src/main/resources/BNF/array_func_slicing_1.png)<br>
Descripción: extraer copia de los valores de determinada sección del array.
15. **UNION**<br>
![](https://raw.githubusercontent.com/Daryl110/analizador__sintactico/master/src/main/resources/BNF/array_func_union_1.png)<br>
Descripción: une el array que llama a la función con el array enviado por parámetro sin repetir valores, todos los elementos del segundo array son agregados al final del primero.
16. **INTERSECTION**<br>
![](https://raw.githubusercontent.com/Daryl110/analizador__sintactico/master/src/main/resources/BNF/array_func_intersection_1.png)<br>
Descripción: une los elementos que se repiten del array 1 en el array 2 y desecha los demás en otro array.
17. **MAX**<br>
![](https://raw.githubusercontent.com/Daryl110/analizador__sintactico/master/src/main/resources/BNF/array_func_max_1.png)<br>
Descripción: Retorna el valor mayor del arreglo.
18. **MIN**<br>
![](https://raw.githubusercontent.com/Daryl110/analizador__sintactico/master/src/main/resources/BNF/array_func_min_1.png)<br>
Descripción: Retorna el valor menor del arreglo.
18. **STRAIN**<br>
![](https://raw.githubusercontent.com/Daryl110/analizador__sintactico/master/src/main/resources/BNF/array_func_strain_1.png)<br>
Descripción: Filtra los valores de un arreglo de acuerdo a una condición.
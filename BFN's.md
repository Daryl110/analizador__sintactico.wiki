BNF's del analizador sintactico
# BNF's Básicos
1. **Tipo de dato**<br>
- BNF Grafico<br>
![](https://raw.githubusercontent.com/Daryl110/analizador__sintactico/master/src/main/resources/BNF/datatype.png)
- BNF<br>
`datatype::= ('number'|'string'|'char'|'boolean'|'any')`
2. **Tipo de retorno**<br>
- BNF Grafico<br>
![](https://raw.githubusercontent.com/Daryl110/analizador__sintactico/master/src/main/resources/BNF/return_type.png)
- BNF<br>
`return_type::= ('void'|datatype)`
3. **Parametros**<br>
- BNF Grafico<br>
![](https://raw.githubusercontent.com/Daryl110/analizador__sintactico/master/src/main/resources/BNF/parameters.png)
- BNF<br>
`parameters::= (datatype identifier| parameters',' datatype identifier)`
4. **Cadenas**<br>
- BNF Grafico<br>
![](https://raw.githubusercontent.com/Daryl110/analizador__sintactico/master/src/main/resources/BNF/string.png)
- BNF<br>
`string::= ('"'[^"]*'"'|"'"[^']*"'")`
5. **Digito**<br>
- BNF Grafico<br>
![](https://raw.githubusercontent.com/Daryl110/analizador__sintactico/master/src/main/resources/BNF/digit.png)
- BNF<br>
`digit::= [0-9]`
6. **Digitos**<br>
- BNF Grafico<br>
![](https://raw.githubusercontent.com/Daryl110/analizador__sintactico/master/src/main/resources/BNF/digits.png)
- BNF<br>
`digits::= (digit|digits digit)`
7. **Palabra**<br>
- BNF Grafico<br>
![](https://raw.githubusercontent.com/Daryl110/analizador__sintactico/master/src/main/resources/BNF/word.png)
- BNF<br>
`word::= ([a-z]|[A-Z])|([a-z]|[A-Z]) word`
8. **Numero**<br>
- BNF Grafico<br>
![](https://raw.githubusercontent.com/Daryl110/analizador__sintactico/master/src/main/resources/BNF/number.png)
- BNF<br>
`number::= ('+'|'-')? digits('.'digits)?`
9. **Identificador**<br>
- BNF Grafico<br>
![](https://raw.githubusercontent.com/Daryl110/analizador__sintactico/master/src/main/resources/BNF/identifier.png)
- BNF<br>
`identifier::= (word('_')?|word('_')?(digits|word))(identifier)?`
10. **Char**<br>
- BNF Grafico<br>
![](https://raw.githubusercontent.com/Daryl110/analizador__sintactico/master/src/main/resources/BNF/char.png)
- BNF<br>
`char::= "'"'\'?."'"`
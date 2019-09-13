# Gramaticas
1. **Concatenación de Cadenas**<br>
- Definicion Formal<br>
Σ={`ASCII`}, St={`+`}, Snt={`string`,`identifier`}
- BNF Grafico<br>
![](https://raw.githubusercontent.com/Daryl110/analizador__sintactico/master/src/main/resources/BNF/datatype.png)
- BNF<br>
`string_complement::= ( (string|identifier)(( "+" ) (string|identifier))?) | ( (string|identifier)(( "+" ) (string|identifier))?)string_complement`
2. **Valor de Array**<br>
- Definicion Formal<br>
Σ={`ASCII`}, St={`,`}, Snt={`expression`}
- BNF Grafico<br>
![](https://raw.githubusercontent.com/Daryl110/analizador__sintactico/master/src/main/resources/BNF/array_value.png)
- BNF<br>
`array_value::= (expression | array_value','expression)`
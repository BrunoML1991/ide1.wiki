# Lenguaje Markdown

\# Caracter de escape para evitar la funcionalidad del caracter  
Con dos espacios al final de la linea se hace un salto de linea pero hay que hacer un enter 
*Italica* **Negrita** ***Italica y Negrita***  
### Cabeceras  
En funcion de la cantidad de \# son distintas cabeceras  
#### Listas numeradas  
1. lista A
1. lista B 
   1. sub a
   1. sub b
1. lista C
   * sub a
   * sub b  

Listas de tareas:  
- [x] Tarea resuelta
- [ ] Tarea no resuelta  
> Sangría y si se añaden más pues más  

Cabecera de tabla | Cabecera de tabla
--|--
celda 1 | celda 2
celda 3 | celda 4  

Hay que dejar dos saltos para finalizar la tabla  
  
Para lenguajes se hace esto:  
```java
public class Suma {
    public double getSuma(double operando1, double operando2) {
        return operando1 + operando2;
    }
}
```  
```html
<h1 lang='es'>Cabecera</h1>
<p class='clase'>Este es el párrafo</p>
<ul>
  <li> Lista 1</li>
  <li> Lista 2</li>
</ul>
```  

Los enlaces se convierten directamente http://www.google.com/ o se les puede asignar una etiqueta y reusarla [Google](http://www.google.com/)  
Y para usarla de nuevo [Google]()

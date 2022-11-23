## Características
- Versátil (front/back)
- Sintaxe amigável (scripting)
- Baixo requisito para rodar
- Interpretada
- Coletor de lixo
- Manipular eventos
- Dados compostos (objetos)
- Tipagem dinâmica
- Programação assíncrona
- Protótipos e classes

<br>

## Funcionalidades recentes

### Operador de coalescência nula
Sem [Nullish coalescing operator (??)](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Nullish_coalescing_operator)
```javascript
function addTax(price, taxes, description) {
  // 10% or 0.1 is default tax  
  taxes = taxes || 0.1;
  // What if taxes are 0%, that could be a problem.
  const total = price * (1 + taxes);
  console.log(
    `%c${description} with tax, totals to: ${total}`,
    "font-weight: bold; color: blue"
  );
}

addTax(100, 0.3, "An item");
addTax(100, undefined, "Default tax");
addTax(100, 0, "Zero tax");
```
Utilizando o operador ??
```javascript
  taxes = taxes ?? 0.1;
```


### Rest/Spread

### Destruct

<br>

## References
- https://www.interviewbit.com/blog/javascript-features


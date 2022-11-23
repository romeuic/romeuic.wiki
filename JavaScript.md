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

Sem o operador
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
Utilizando [Nullish coalescing operator (??)](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Nullish_coalescing_operator)
```javascript
  taxes = taxes ?? 0.1;
```
O valor será `0.1` caso `taxes` seja `null` ou `undefined`.

<br>

### Atribuição de coalescência nula
Com [Nullish coalescing assignment (??=)](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Nullish_coalescing_assignment)
```javascript
  taxes ??= 0.1;
```
O valor será `0.1` caso `taxes` seja `null` ou `undefined`.

<br>

### Parâmetro padrão
Com [Default parameters](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/Default_parameters)
```javascript
function addTax(price, taxes = 0.1, description) {
```
O valor será `0.1` caso o parâmetro `taxes` não seja informado ou seja `undefined`.

<br>

### Inicialização de Objeto
Definindo entradas de objetos a partir de variáveis externas sem abreviação
```javascript
const nome = 'Romeu';

const pessoa = {
  nome: nome,
  idade: 30
};
```
Com abreviação
```javascript
const nome = 'Romeu';

const pessoa = {
  nome,
  idade: 30
};
```
Caso as chaves do objeto tenham o mesmo nome da variável, pode-se omitir a repetição e os dois pontos.
[Object Initializer](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Object_initializer)

<br>

### Optional chaining

<br>

### Rest/Spread

<br>

### Destruct

<br>

### Styling Console Log

<br>

## References
- https://www.interviewbit.com/blog/javascript-features


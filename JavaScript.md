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

## Funcionalidades
Particularmente interessantes na minha opinião ^_^

<br>

### Ponto e vírgula é "opcional"
[Grammar and types](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Grammar_and_types)

<br>

### Literais de modelo
[Template literals (Template strings)](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Template_literals)
```javascript
"string"; // aspas duplas 
'string'; // aspas simples
`string`; // crases (template literals)
```

<br>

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

### Encadeamento Opcional
Acessamos valores dentro de variáveis compostas através de chaining
```javascript
const cubo = {
  dimensoes: [16, 10, 8],
  coordenadas: { x: 3, y: 4, z: 2 },
  calculaVolume() {
    return this.dimensoes.reduce((acc, val) => acc * val, 1)
  }
};

cubo.dimensoes[0];    // 16
cubo.coordenadas.x;   // 3
cubo.calculaVolume(); // 1280

cubo.dimensions[0];   // TypeError: cubo.dimensions is undefined
cubo.coords.x;        // TypeError: cubo.coords is undefined
cubo.calcVolume();    // TypeError: cubo.calcVolume is not a function
```
Caso alguma de suas entradas não estejam definidas o acesso através de encadeamento resultará em erros.   
Acessando valores com [Optional chaining (?.)](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Optional_chaining)
```javascript
cubo.dimensoes?.[0];    // 16
cubo.coordenadas?.x;    // 3
cubo.calculaVolume?.(); // 1280

// na possibilidade de `cubo` não ser um objeto
cubo?.dimensions?.[0];   // undefined
cubo?.coords?.x;         // undefined
cubo?.calcVolume?.();    // undefined
```
Ao infinito e além
```javascript
cubo.itens?.[4]?.calcula?.()?.total?.volume; // etc
```
Normalmente utilizado em par com Nullish coalescing operator (??)
```javascript
const x = cubo?.coordenadas?.x ?? 0;
```

<br>

### Operador ternário condicional
Sem operador ternário condicional
```javascript
function verificaParOuImpar(numero) {
  if (numero % 2) {
    return 'impar';
  } else {
    return 'par';
  }
}
```
Com [Conditional (ternary) operator](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Conditional_Operator)
```javascript
function verificaParOuImpar(numero) {
  return numero % 2 ? 'impar' : 'par';
}
```

<br>

### Funções de seta
Implementação anterior com [Arrow function expression](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/Arrow_functions)
```javascript
(numero) => {
  return numero % 2 ? 'impar' : 'par';
}
```
Anônima por natureza, precisa de uma variável para ser reutilizada
```javascript
const verificaParOuImpar = (numero) => {
  return numero % 2 ? 'impar' : 'par';
}
```
Caso tenha apenas um parâmetro, podemos omitir os parêntesis
```javascript
const verificaParOuImpar = numero => {
  return numero % 2 ? 'impar' : 'par';
}
```
Caso tenha apenas uma operação (inclusive encadeada) e o resultado dela é retornado, podemos omitir as chaves e o `return`
```javascript
const verificaParOuImpar = numero => numero % 2 ? 'impar' : 'par';
```

<br>

### Índice negativo com (.at)
[Array.prototype.at()](https://developer.mozilla.org/pt-BR/docs/Web/JavaScript/Reference/Global_Objects/Array/at)
```javascript
const bla = ['A', 'B', 'C', 'D', 'E'];

bla[0];   // 'A'
bla[1];   // 'B'
bla[-1];  // undefined
bla[-2];  // undefined

bla.at(0);   // 'A'
bla.at(1);   // 'B'
bla.at(-1);  // 'E'
bla.at(-2);  // 'D'

// pegando último elemento antes de at
bla[bla.length - 1]; // 'E'
```

### Rest/Spread/Destruct
- [Rest parameters](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/rest_parameters)
- [Spread syntax (...)](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Spread_syntax)
- [Destructuring assignment](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Destructuring_assignment)

<br>

### Modular
[Módulos JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Modules)

<br>

### Promises e Funções Assíncronas
- [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)
- [async function](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/async_function)

<br>

### Classes
[Classes JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Classes)
- Permite criação de classes
- Atributos e métodos públicos ou privados
- Getters e Setters
- Atributos e métodos estáticos ou não estáticos
- Suporta subclasses, com herança e polimorfismo

<br>

### Carregamento Defer/Async
[<script>: The Script element](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/script)  
Caso o script dependa do HTML carregado, é comum vê-lo ao final do documento
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Document</title>
</head>
<body>
  <h1>Title</h1>
  <!-- script carregado por último -->
  <script src="app.js"></script>
</body>
</html>
```
Efeito semelhante pode ser obtido usando atributo `defer`
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Document</title>
  <!-- script executado após o carregamento do HTML -->
  <script src="app.js" defer></script>
</head>
<body>
  <h1>Title</h1>
</body>
</html>
```
Caso pretenda-se utilizar funcionalidades de módulo, precisamos definir o atributo `type="module"`
```html
  <!-- scripts do tipo module automaticamente sofrem defer -->
  <script src="app.js" type="module"></script>
```
Caso o script não tenha dependências e pode ser rodado a qualquer momento
```html
  <!-- scripts do tipo async são carregados e executados assim que disponíveis -->
  <script src="app.js" async></script>
```

<br>

## References
- https://www.interviewbit.com/blog/javascript-features
- https://www.infoworld.com/article/3665748/8-new-javascript-features-to-start-using-today.html

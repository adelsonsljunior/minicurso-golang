# Lista de Exercícios — Golang na Prática

Resolva as 10 questões abaixo no **[Go Playground](https://go.dev/play/)**.

- Todos os exercícios usam valores direto no código (variáveis ou parâmetros de função), sem precisar ler do teclado.
- Teste mudando os valores de entrada para ter certeza de que sua lógica funciona em outros casos.

---

## Variáveis e tipos

### Questão 1 — Cartão de apresentação
Crie variáveis para armazenar seu `nome` (`string`), `idade` (`int`), `altura` (`float64`) e `estudaGo` (`bool`).
Use `fmt.Printf` para exibir tudo em uma única linha, mostrando a altura com 2 casas decimais.

**Exemplo de saída esperada:**
```text
Nome: Ana | Idade: 17 | Altura: 1.65m | Estuda Go: true
```

---

### Questão 2 — Conversor de temperatura
Declare uma variável `celsius := 25.0` e calcule o equivalente em Fahrenheit usando a fórmula:

```text
F = C * 1.8 + 32
```

Imprima o resultado formatado com 1 casa decimal.

**Saída esperada para `25.0`:**
```text
25.0°C equivalem a 77.0°F
```

---

## Condicionais

### Questão 3 — Maior de dois números
Declare duas variáveis inteiras `a` e `b` (por exemplo, `a := 15` e `b := 22`).
Use `if` / `else if` / `else` para imprimir qual número é maior, ou `"Os números são iguais"` caso tenham o mesmo valor.

**Saída esperada para `15` e `22`:**
```text
O maior número é: 22
```

---

### Questão 4 — Classificação por conceito (`switch`)
Declare `nota := 8.2` e use um `switch` (sem variável na frente do `switch`) para imprimir o conceito:
- `>= 9.0` → `Conceito A`
- `>= 7.0` → `Conceito B`
- `>= 5.0` → `Conceito C`
- menor que `5.0` → `Conceito D`

**Saída esperada para `8.2`:**
```text
Conceito B
```

---

## Laços de repetição

### Questão 5 — Soma de 1 até N
Declare `n := 100`. Use um `for` clássico para somar todos os números inteiros de `1` até `n` e imprima o total.

**Saída esperada para `100`:**
```text
Soma de 1 até 100 = 5050
```

---

### Questão 6 — Contagem regressiva
Declare `segundos := 5`. Use um `for` estilo `while` (`for segundos > 0`) para imprimir a contagem regressiva até `1` e, ao terminar o laço, imprima `"Decolar!"`.

**Saída esperada:**
```text
5
4
3
2
1
Decolar!
```

---

## Funções

### Questão 7 — Calculadora de desconto
Crie uma função `aplicarDesconto(preco, percentual float64) float64` que recebe o preço original e o percentual de desconto e retorna o preço final.
No `main`, teste com `preco = 200.0` e `percentual = 15.0`, imprimindo o resultado com 2 casas decimais.

**Saída esperada:**
```text
Preço final: R$ 170.00
```

---

### Questão 8 — Quociente e resto (múltiplos retornos)
Crie uma função `divisaoInteira(a, b int) (int, int)` que retorna dois valores: o quociente (`a / b`) e o resto (`a % b`).
No `main`, chame a função passando `17` e `5` e imprima ambos os valores.

**Saída esperada:**
```text
Quociente: 3 | Resto: 2
```

---

## Desafios integrados

### Questão 9 — Número primo
Crie uma função `ehPrimo(n int) bool` que retorna `true` se `n` for primo e `false` caso contrário.
*(Dica: números menores que 2 não são primos; para os demais, teste divisores de `2` até `n-1` com `for`.)*

No `main`, teste a função com os números `1`, `7`, `12` e `29`.

**Saída esperada:**
```text
1 é primo? false
7 é primo? true
12 é primo? false
29 é primo? true
```

---

### Questão 10 — FizzBuzz
Crie uma função `fizzBuzz(limite int)` que percorre os números de `1` até `limite` e imprime:
- `"FizzBuzz"` se o número for divisível por 3 **e** por 5
- `"Fizz"` se for divisível apenas por 3
- `"Buzz"` se for divisível apenas por 5
- o próprio número nos demais casos

No `main`, chame `fizzBuzz(15)`.

**Saída esperada:**
```text
1
2
Fizz
4
Buzz
Fizz
7
8
Fizz
Buzz
11
Fizz
13
14
FizzBuzz
```

---

[← 05 — Funções](./05-funcoes.md) | [Índice](./README.md) | [Gabarito comentado →](./gabarito.md)

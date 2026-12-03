# Gabarito Comentado — Golang na Prática

Soluções de referência para as 10 questões de [`exercicios.md`](./exercicios.md). Todas rodam direto no [Go Playground](https://go.dev/play/).

---

## Questão 1 — Cartão de apresentação

```go
package main

import "fmt"

func main() {
	nome := "Ana"
	idade := 17
	altura := 1.65
	estudaGo := true

	fmt.Printf("Nome: %s | Idade: %d | Altura: %.2fm | Estuda Go: %t\n", nome, idade, altura, estudaGo)
}
```

---

## Questão 2 — Conversor de temperatura

```go
package main

import "fmt"

func main() {
	celsius := 25.0
	fahrenheit := celsius*1.8 + 32

	fmt.Printf("%.1f°C equivalem a %.1f°F\n", celsius, fahrenheit)
}
```

---

## Questão 3 — Maior de dois números

```go
package main

import "fmt"

func main() {
	a := 15
	b := 22

	if a > b {
		fmt.Println("O maior número é:", a)
	} else if b > a {
		fmt.Println("O maior número é:", b)
	} else {
		fmt.Println("Os números são iguais")
	}
}
```

---

## Questão 4 — Classificação por conceito

```go
package main

import "fmt"

func main() {
	nota := 8.2

	switch {
	case nota >= 9.0:
		fmt.Println("Conceito A")
	case nota >= 7.0:
		fmt.Println("Conceito B")
	case nota >= 5.0:
		fmt.Println("Conceito C")
	default:
		fmt.Println("Conceito D")
	}
}
```

---

## Questão 5 — Soma de 1 até N

```go
package main

import "fmt"

func main() {
	n := 100
	soma := 0

	for i := 1; i <= n; i++ {
		soma += i
	}

	fmt.Printf("Soma de 1 até %d = %d\n", n, soma)
}
```

---

## Questão 6 — Contagem regressiva

```go
package main

import "fmt"

func main() {
	segundos := 5

	for segundos > 0 {
		fmt.Println(segundos)
		segundos--
	}

	fmt.Println("Decolar!")
}
```

---

## Questão 7 — Calculadora de desconto

```go
package main

import "fmt"

func aplicarDesconto(preco, percentual float64) float64 {
	desconto := preco * (percentual / 100)
	return preco - desconto
}

func main() {
	final := aplicarDesconto(200.0, 15.0)
	fmt.Printf("Preço final: R$ %.2f\n", final)
}
```

---

## Questão 8 — Quociente e resto

```go
package main

import "fmt"

func divisaoInteira(a, b int) (int, int) {
	return a / b, a % b
}

func main() {
	quociente, resto := divisaoInteira(17, 5)
	fmt.Printf("Quociente: %d | Resto: %d\n", quociente, resto)
}
```

---

## Questão 9 — Número primo

```go
package main

import "fmt"

func ehPrimo(n int) bool {
	if n < 2 {
		return false
	}

	for i := 2; i < n; i++ {
		if n%i == 0 {
			return false
		}
	}

	return true
}

func main() {
	fmt.Println("1 é primo?", ehPrimo(1))
	fmt.Println("7 é primo?", ehPrimo(7))
	fmt.Println("12 é primo?", ehPrimo(12))
	fmt.Println("29 é primo?", ehPrimo(29))
}
```

---

## Questão 10 — FizzBuzz

```go
package main

import "fmt"

func fizzBuzz(limite int) {
	for i := 1; i <= limite; i++ {
		switch {
		case i%3 == 0 && i%5 == 0:
			fmt.Println("FizzBuzz")
		case i%3 == 0:
			fmt.Println("Fizz")
		case i%5 == 0:
			fmt.Println("Buzz")
		default:
			fmt.Println(i)
		}
	}
}

func main() {
	fizzBuzz(15)
}
```

---

[← Lista de exercícios](./exercicios.md) | [Índice](./README.md)

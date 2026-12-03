# 04 — Laços de repetição (`for`)

**Tempo estimado:** 10 minutos

---

## Em Go só existe `for`

Seguindo a filosofia de simplicidade, Go **não tem `while` nem `do-while`**. A palavra-chave `for` cobre todos os casos.

---

## 1. `for` clássico (com contador)

Igual ao `for` de C/Java/JS, mas **sem parênteses**:

```go
package main

import "fmt"

func main() {
	// Tabuada do 5
	for i := 1; i <= 10; i++ {
		fmt.Printf("5 x %d = %d\n", i, 5*i)
	}
}
```

> Note: em Go existe `i++`, mas ele é uma instrução (não pode ser usado dentro de expressões como `x = i++`).

---

## 2. `for` estilo `while` (apenas condição)

Basta escrever `for` seguido só da condição:

```go
package main

import "fmt"

func main() {
	bateria := 100

	for bateria > 0 {
		fmt.Printf("Bateria em %d%%\n", bateria)
		bateria -= 25
	}

	fmt.Println("Celular desligou!")
}
```

---

## 3. `for` infinito com `continue` e `break`

- `continue` pula para a próxima repetição.
- `break` encerra o laço imediatamente.

```go
package main

import "fmt"

func main() {
	numero := 0

	for {
		numero++

		if numero == 3 {
			continue // pula o número 3
		}

		fmt.Println("Número:", numero)

		if numero == 5 {
			break // para o laço ao chegar em 5
		}
	}
}
```

---

[← 03 — Condicionais](./03-condicionais.md) | [Índice](./README.md) | [Próximo: 05 — Funções →](./05-funcoes.md)

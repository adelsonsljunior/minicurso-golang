# 03 — Condicionais (`if` e `switch`)

**Tempo estimado:** 10 minutos

---

## 1. `if`, `else if` e `else`

A lógica é a mesma que você já conhece, mas repare nos detalhes da sintaxe do Go:

- **Sem parênteses** ao redor da condição.
- **Chaves `{}` são obrigatórias**, mesmo quando há só uma linha.
- A chave `{` precisa abrir **na mesma linha** do `if` (e `else` precisa ficar na mesma linha do `}` anterior).

```go
package main

import "fmt"

func main() {
	nota := 6.5

	if nota >= 7.0 {
		fmt.Println("Aprovado")
	} else if nota >= 5.0 {
		fmt.Println("Recuperação")
	} else {
		fmt.Println("Reprovado")
	}
}
```

Operadores que você pode combinar nas condições:
- Comparação: `==`, `!=`, `<`, `<=`, `>`, `>=`
- Lógicos: `&&` (E), `||` (OU), `!` (NÃO)

---

## 2. `if` com declaração curta (jeito Go)

Você pode criar uma variável **antes da condição**, separada por `;`. Ela existe **somente dentro** do bloco `if`/`else`:

```go
package main

import "fmt"

func main() {
	numero := 14

	if resto := numero % 2; resto == 0 {
		fmt.Println(numero, "é par")
	} else {
		fmt.Println(numero, "é ímpar (resto:", resto, ")")
	}
}
```

---

## 3. `switch`

O `switch` em Go é mais limpo que em C/Java/JS:
- **Não precisa de `break`** — ele para automaticamente no primeiro `case` que bater.
- Um mesmo `case` aceita **vários valores separados por vírgula**.

```go
package main

import "fmt"

func main() {
	dia := "sábado"

	switch dia {
	case "segunda", "terça", "quarta", "quinta", "sexta":
		fmt.Println("Dia de aula")
	case "sábado", "domingo":
		fmt.Println("Fim de semana")
	default:
		fmt.Println("Dia inválido")
	}
}
```

### Bônus: `switch` sem variável (substitui vários `else if`)

```go
package main

import "fmt"

func main() {
	idade := 16

	switch {
	case idade < 12:
		fmt.Println("Criança")
	case idade < 18:
		fmt.Println("Adolescente")
	default:
		fmt.Println("Adulto")
	}
}
```

---

[← 02 — Variáveis e tipos](./02-variaveis-e-tipos.md) | [Índice](./README.md) | [Próximo: 04 — Laços de repetição →](./04-lacos.md)

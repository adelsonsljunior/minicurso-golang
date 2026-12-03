# 05 — Funções

**Tempo estimado:** 13 minutos

---

## 1. Sintaxe básica

Em Go, o **tipo vem depois do nome** do parâmetro, e o tipo de retorno vem depois dos parênteses:

```go
func nomeDaFuncao(parametro tipo) tipoDeRetorno {
	return valor
}
```

Quando dois ou mais parâmetros seguidos têm o mesmo tipo, você pode declarar o tipo uma só vez (`a, b int`).

### Exemplo: função sem retorno e função com retorno

```go
package main

import "fmt"

func saudar(nome string) {
	fmt.Println("Olá,", nome)
}

func somar(a, b int) int {
	return a + b
}

func main() {
	saudar("Turma")

	resultado := somar(12, 8)
	fmt.Println("Soma:", resultado)
}
```

---

## 2. Múltiplos retornos (marca registrada do Go)

Diferente de muitas linguagens, uma função em Go pode retornar **mais de um valor** ao mesmo tempo. Isso é muito usado para devolver um resultado junto com um aviso de sucesso ou erro.

```go
package main

import "fmt"

func dividir(a, b float64) (float64, bool) {
	if b == 0 {
		return 0, false
	}
	return a / b, true
}

func main() {
	resultado, ok := dividir(10, 2)
	if ok {
		fmt.Printf("10 / 2 = %.1f\n", resultado)
	}

	_, ok2 := dividir(10, 0)
	if !ok2 {
		fmt.Println("Não é possível dividir por zero")
	}
}
```

> **Dica:** o sublinhado `_` (*blank identifier*) serve para **descartar um valor** retornado que você não vai usar — lembrando que Go não permite variáveis sem uso.

---

## 3. Exemplo integrando tudo (variáveis + `if` + `for` + função)

```go
package main

import "fmt"

func ehPar(n int) bool {
	return n%2 == 0
}

func main() {
	pares := 0

	for i := 1; i <= 10; i++ {
		if ehPar(i) {
			fmt.Println(i, "é par")
			pares++
		}
	}

	fmt.Println("Total de pares de 1 a 10:", pares)
}
```

---

## Hora de praticar!

Agora é a sua vez: abra o **[Go Playground](https://go.dev/play/)** e resolva a lista de 10 questões.

---

[← 04 — Laços de repetição](./04-lacos.md) | [Índice](./README.md) | [Ir para as 10 questões →](./exercicios.md)

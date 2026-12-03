# 02 — Primeiros passos, variáveis e tipos

**Tempo estimado:** 12 minutos

---

## 1. Estrutura mínima de um programa Go

Todo programa executável em Go tem três partes básicas:

```go
package main

import "fmt"

func main() {
	fmt.Println("Olá, Golang!")
}
```

Pontos de atenção na sintaxe:
- `package main` indica que este arquivo gera um programa executável.
- `import "fmt"` traz o pacote padrão de formatação e impressão no terminal.
- `func main()` é o ponto de entrada do programa.
- **Não precisa de ponto e vírgula (`;`)** no final das linhas.
- **Regra rígida do Go:** qualquer `import` ou variável declarada e **não usada** impede o código de compilar.

---

## 2. Declarando variáveis

Em Go, você pode declarar variáveis de três formas:

```go
package main

import "fmt"

func main() {
	// 1. Forma explícita (nome + tipo + valor)
	var nome string = "Ana"

	// 2. Inferência de tipo com var
	var idade = 17

	// 3. Declaração curta := (mais usada dentro de funções)
	curso := "Técnico em Informática"

	// Alterando o valor depois (usa =, não :=)
	idade = 18

	fmt.Println(nome, idade, curso)
}
```

> **Dica:** `:=` **cria** a variável. Para **alterar** o valor de uma variável que já existe, use `=`.

---

## 3. Tipos básicos, valores zero e constantes

Go é **fortemente tipada** (o tipo da variável não muda depois de criada). Os quatro tipos que vamos mais usar hoje:

| Tipo | Para que serve | Valor zero (padrão) | Exemplo |
| --- | --- | --- | --- |
| `string` | Texto (sempre aspas duplas) | `""` | `"Go"` |
| `int` | Número inteiro | `0` | `42` |
| `float64` | Número decimal | `0.0` | `8.5` |
| `bool` | Verdadeiro ou falso | `false` | `true` |

> Em Go, uma variável declarada sem valor inicial nunca fica "indefinida" ou com lixo de memória — ela recebe automaticamente seu **valor zero**.

### Exemplo prático com tipos, `const` e `fmt.Printf`

```go
package main

import "fmt"

func main() {
	const escola = "IF - Curso Técnico"

	aluno := "Lucas"
	nota1 := 7.5
	nota2 := 8.5
	media := (nota1 + nota2) / 2
	aprovado := media >= 7.0

	var faltas int // começa automaticamente com 0

	fmt.Printf("Escola: %s\n", escola)
	fmt.Printf("Aluno: %s | Média: %.1f | Faltas: %d | Aprovado: %t\n", aluno, media, faltas, aprovado)
}
```

Verbos mais úteis do `fmt.Printf`:
- `%s` → `string`
- `%d` → inteiro (`int`)
- `%.1f` ou `%.2f` → decimal (`float64`) com 1 ou 2 casas
- `%t` → booleano (`true`/`false`)
- `\n` → quebra de linha

---

[← 01 — História](./01-historia.md) | [Índice](./README.md) | [Próximo: 03 — Condicionais →](./03-condicionais.md)

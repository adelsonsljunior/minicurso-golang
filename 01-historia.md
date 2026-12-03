# 01 — História e contexto do Go

**Tempo estimado:** 10 minutos

---

## 1. Como o Go foi criado

- Nasceu dentro do **Google em 2007** e foi lançado como código aberto em **2009** (versão 1.0 em **2012**).
- Criado por três nomes veteranos da computação:
  - **Ken Thompson** — cocriador do Unix e da linguagem B (base do C)
  - **Rob Pike** — cocriador do Plan 9 e do UTF-8
  - **Robert Griesemer** — trabalhou na engine V8 (JavaScript do Chrome)
- O mascote oficial é o **Gopher** (um roedor estilizado, criado por Renée French).

<p align="center">
  <img src="https://go.dev/blog/gopher/header.jpg" alt="Gopher — mascote oficial da linguagem Go" width="260" />
</p>

---

## 2. O contexto em que foi criado

Em 2007, o Google enfrentava três dores fortes ao mesmo tempo:

1. **Compilação lenta:** projetos gigantes em C++ chegavam a levar dezenas de minutos para compilar. A história conta que o Go começou a ser desenhado enquanto os criadores esperavam um build de C++ terminar.
2. **Complexidade crescente:** linguagens tradicionais acumulavam recursos demais — cada desenvolvedor escrevia de um jeito diferente, dificultando a leitura em equipes grandes.
3. **Era multicore:** os processadores estavam ganhando vários núcleos, mas escrever código concorrente (várias tarefas ao mesmo tempo) em C++ ou Java era trabalhoso e fácil de quebrar.

---

## 3. Para que a linguagem foi criada

A ideia central do Go é juntar **desempenho de linguagem compilada** com **simplicidade de escrita e leitura**.

| Problema | Como o Go resolve |
| --- | --- |
| Build lento | Compilação em segundos, gerando um único arquivo executável |
| Código difícil de ler em equipe | Apenas **25 palavras-chave** e formatação padronizada (`gofmt`) |
| Concorrência complicada | Suporte nativo na linguagem (*goroutines* e *channels*) |
| Dependências chatas em produção | Compila para um binário único — sem precisar instalar máquina virtual |

> **Resumo em uma frase:** Go troca "mil jeitos espertos de escrever código" por **um jeito simples, rápido e legível**.

---

## 4. Onde o Go é usado atualmente

Hoje o Go é uma das linguagens mais usadas em **infraestrutura, nuvem e backend**:

- **Cloud e DevOps (base da nuvem moderna):**
  - **Docker** (containers)
  - **Kubernetes** (orquestração de containers)
  - **Terraform** (infraestrutura como código)
  - **Prometheus** (monitoramento)
- **Backends e APIs de alta escala:**
  - Google, Cloudflare, Uber, Twitch
  - No Brasil: **Mercado Livre**, **Nubank**, **PicPay**, **Globo**
- **Ferramentas de terminal (CLIs):**
  - GitHub CLI (`gh`), Hugo (gerador de sites estáticos)

---

## Próximo passo

Agora vamos abrir o **[Go Playground](https://go.dev/play/)** e escrever nosso primeiro código em Go.

---

[← Índice](./README.md) | [Próximo: 02 — Primeiros passos, variáveis e tipos →](./02-variaveis-e-tipos.md)

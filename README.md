# Jogo da Velha — Humano vs. Computador

Alunos:

- Andrey Garcia dos Santos
- Graziela Torres
- João Miguel de Castro Menna
- Sophia Eggert Freire da Rocha

Dois arquivos HTML independentes, sem dependências externas. Abra direto no navegador.

---

## Opção 1 — Heurística (`tictactoe_heuristic.html`)

A IA segue **5 regras em ordem de prioridade**:

| Prioridade | Regra |
|---|---|
| 1 | **Vencer** — se houver casa que completa uma linha, joga ali. |
| 2 | **Bloquear** — se o humano estiver a uma jogada de vencer, bloqueia. |
| 3 | **Centro** — ocupa a posição 5 (central) se livre. |
| 4 | **Canto** — ocupa qualquer canto livre (1, 3, 7, 9). |
| 5 | **Qualquer livre** — escolhe o primeiro disponível. |

**Dificuldade de implementação:** baixa. Bastam condições `if/else` simples e uma varredura pelas 8 linhas vencedoras. Código direto e fácil de ler.

---

## Opção 2 — Quadrado Mágico Lo Shu (`tictactoe_loshu.html`)

### O que é o Lo Shu

Grade 3×3 onde cada número de 1 a 9 aparece uma vez e toda linha, coluna e diagonal soma **15**:

```
2 | 9 | 4
---------
7 | 5 | 3
---------
6 | 1 | 8
```

### Como foi aplicado

Cada posição do tabuleiro recebe o número Lo Shu correspondente.
Em vez de rastrear posições, a IA rastreia **conjuntos de números**:

- **X** acumula os números das casas que escolheu.
- **O** acumula os seus números.
- **Vitória** = qualquer 3 números do conjunto somam 15.

A IA escolhe o próximo número livre assim:

1. Algum livre que complete uma soma 15 para `O`? → **vence**.
2. Algum livre que completaria soma 15 para `X`? → **bloqueia**.
3. Caso contrário, escolhe o livre com maior prioridade estratégica (5 > cantos > lados).

O visualizador lateral mostra a grade Lo Shu em tempo real, destacando os números de cada jogador e a tripla vencedora com a soma.

### Dificuldade de implementação vs. Heurística

| Aspecto | Heurística | Lo Shu |
|---|---|---|
| Conceito | Intuitivo (regras do jogo) | Requer entender a correspondência matemática |
| Código de vitória | Verifica 8 linhas fixas | Verifica combinações de 3 números que somam 15 |
| Código de jogada | Regras `if/else` sequenciais | Busca em subconjuntos + soma |
| Legibilidade | Muito alta | Média (precisa de comentários) |
| Complexidade | O(1) por regra | O(n³) nas combinações (n≤9, trivial na prática) |

**Conclusão:** a heurística é mais simples de implementar e ler. O Lo Shu é mais elegante matematicamente — a condição de vitória vira uma única verificação aritmética — mas exige compreender o mapeamento entre posições e números antes de codificar.

---

## Arquivos

| Arquivo | Descrição |
|---|---|
| `tictactoe_heuristic.html` | Opção 1 — IA por heurística |
| `tictactoe_loshu.html` | Opção 2 — IA pelo Quadrado Mágico Lo Shu |
| `tictactoe_heuristic.py` | Versão Python da Opção 1 (terminal) |

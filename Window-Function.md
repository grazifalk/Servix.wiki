Uma **Window Function** (ou **função de janela**) é um recurso do [[SQL]] que permite realizar **cálculos sobre um conjunto de linhas relacionadas à linha atual**, sem agrupar os dados como no `GROUP BY`.

Ela é usada com a cláusula `OVER()` e é extremamente útil para fazer:

- **Rankings**
    
- **Cálculos acumulados**
    
- **Médias móveis**
    
- **Comparações entre linhas**

📘 Estrutura básica:
```sql
<função> OVER (
  PARTITION BY <coluna de divisão>
  ORDER BY <coluna de ordenação>
)
```

### 🧠 Diferença entre `GROUP BY` e `Window Function`:

- `GROUP BY` **agrega** os dados e **reduz** o número de linhas.
    
- `Window Function` **mantém todas as linhas** e **adiciona cálculos em colunas extras**.

### ✅ Exemplos de funções de janela:

- `ROW_NUMBER()` – numera as linhas por grupo.
    
- `RANK()` – ranqueia com empates.
    
- `DENSE_RANK()` – como o `RANK()`, mas sem "buracos".
    
- `SUM()`, `AVG()`, `MIN()`, `MAX()` – acumulados ou por janela.
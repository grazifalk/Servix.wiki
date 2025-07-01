Uma **CTE** (_Common Table Expression_), ou **Expressão de Tabela Comum**, é uma forma **temporária e nomeada** de definir uma subconsulta em [[SQL]]. Ela melhora a **legibilidade**, **organização** e até permite **recursividade** (como para hierarquias).

## 📘 Estrutura básica da CTE:
```sql
WITH NomeCTE AS (
  SELECT ...
)
SELECT * FROM NomeCTE;
```

### ✅ Para que serve uma CTE?

- Escrever consultas complexas de forma mais limpa.
    
- Evitar repetir a mesma subconsulta.
    
- Usar recursão (ex: estruturas hierárquicas como árvore de categorias ou organogramas).
    
- Melhorar manutenibilidade e clareza.

### 🧠 Diferença entre **CTE** e **[[Subquery]]**:

| CTE                       | Subquery                  |
| ------------------------- | ------------------------- |
| Mais legível              | Pode ficar difícil de ler |
| Nomeada e reutilizável    | Não reutilizável          |
| Suporta recursão          | Não suporta recursão      |
| Útil para decompor lógica | Boa para lógica simples   |

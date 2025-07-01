### 📌 **O que é a cláusula HAVING no [[SQL]]?**

A cláusula `HAVING` é utilizada para **filtrar os resultados de uma agregação**, ou seja, quando usamos funções como `COUNT`, `SUM`, `AVG`, `MIN`, `MAX` em conjunto com `GROUP BY`.

Diferente da cláusula `WHERE`, que filtra **linhas individuais antes da agregação**, o `HAVING` atua **após o agrupamento**, permitindo restringir os grupos retornados.

### ✅ Exemplo prático:

Queremos listar os técnicos que concluíram **mais de 3 ordens**:
```sql
SELECT 
    t.Nome AS NomeTecnico,
    COUNT(o.OrdemID) AS TotalOrdensConcluidas
FROM 
    Tecnicos t
JOIN 
    Ordens o ON t.TecnicoID = o.TecnicoID
WHERE 
    o.Status = 'Concluída'
GROUP BY 
    t.Nome
HAVING 
    COUNT(o.OrdemID) > 3;
```

🔎 Neste exemplo:

- `WHERE` filtra apenas as ordens concluídas (linha por linha).
    
- `GROUP BY` agrupa as ordens por técnico.
    
- `HAVING` filtra os técnicos com mais de 3 ordens concluídas.

### 💡 Dica rápida:

> Use `WHERE` para filtrar **antes do GROUP BY**, e `HAVING` para filtrar **depois da agregação**.
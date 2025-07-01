Uma **subquery** (ou **subconsulta**) é uma consulta [[SQL]] **aninhada dentro de outra** — geralmente usada para retornar um valor ou conjunto de dados que a consulta externa utiliza.
## 🧠 Para que serve?

- Obter **valores auxiliares** para filtros
    
- Alimentar cláusulas como `WHERE`, `SELECT`, `FROM`
    
- Tornar a consulta mais dinâmica e inteligente

## 📘 Tipos de subquery

### 1. **Subquery no `WHERE`** (mais comum)
```sql
SELECT Nome, Email
FROM Clientes
WHERE ClienteID IN (
  SELECT ClienteID
  FROM Ordens
  WHERE Status = 'Concluída'
);
```
🔍 Traz todos os clientes que **têm pelo menos uma ordem concluída**.

### 2. **Subquery no `SELECT`** (valor calculado por linha)
```sql
SELECT 
  Nome,
  (SELECT COUNT(*) 
   FROM Ordens o 
   WHERE o.ClienteID = c.ClienteID) AS TotalOrdens
FROM Clientes c;
```
🔍 Para cada cliente, calcula quantas ordens ele tem.

### 3. **Subquery no `FROM`** (tratada como tabela temporária)
```sql
SELECT ClienteID, COUNT(*) AS QtdeOrdens
FROM (
  SELECT * FROM Ordens WHERE Status = 'Concluída'
) AS OrdensConcluidas
GROUP BY ClienteID;
```
🔍 Faz um agrupamento **somente sobre ordens concluídas**.

---
### ✅ Vantagens da subquery

- Permite **quebrar consultas complexas** em etapas.
    
- Facilita a **reutilização de lógica**.
    
- Torna o código mais **flexível e expressivo**.

### ⚠️ Cuidados

- Subqueries mal otimizadas podem afetar a performance.
    
- Em consultas que retornam **muitos dados por linha**, o uso excessivo de subqueries no `SELECT` pode deixar lento.
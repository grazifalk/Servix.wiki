Um dos recursos do [[SQL]] são os **JOINs**, que permitem combinar informações de diferentes tabelas com base em chaves relacionadas.

✅ 1. **LEFT JOIN** — retorna todos os registros da tabela da esquerda, mesmo sem correspondência na direita
```sql
SELECT 
    c.Nome AS NomeCliente,
    o.OrdemID,
    o.Status
FROM 
    Clientes c
LEFT JOIN 
    Ordens o ON c.ClienteID = o.ClienteID;
```

**📝 Explicação:** Lista todos os clientes, mesmo os que **nunca tiveram ordens**. Onde não houver ordem, os campos de `Ordens` virão como `NULL`.

---

✅ 2. **RIGHT JOIN** — retorna todos os registros da tabela da direita, mesmo sem correspondência na esquerda
```sql
SELECT 
    o.OrdemID,
    t.Nome AS NomeTecnico
FROM 
    Ordens o
RIGHT JOIN 
    Tecnicos t ON o.TecnicoID = t.TecnicoID;
```
**📝 Explicação:** Lista todos os técnicos, mesmo os que **ainda não atenderam nenhuma ordem**.

---

✅ 3. **FULL OUTER JOIN** — retorna tudo de ambos os lados, mesmo sem correspondência
```sql
SELECT 
    c.Nome AS NomeCliente,
    o.OrdemID
FROM 
    Clientes c
FULL OUTER JOIN 
    Ordens o ON c.ClienteID = o.ClienteID;
```
**📝 Explicação:** Traz **todos os clientes** e **todas as ordens**, mesmo que não estejam relacionadas entre si.

---

✅ 4. **SELF JOIN** — uma tabela sendo comparada com ela mesma
```sql
SELECT 
    o1.OrdemID AS OrdemAtual,
    o2.OrdemID AS OrdemAnterior,
    o1.ClienteID
FROM 
    Ordens o1
JOIN 
    Ordens o2 ON o1.ClienteID = o2.ClienteID
WHERE 
    o1.OrdemID <> o2.OrdemID;
```
**📝 Explicação:** Compara uma ordem com outras **do mesmo cliente**, permitindo análises como: "Este cliente já teve ordens anteriores?"

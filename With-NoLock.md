O `WITH (NOLOCK)` é uma **dica de tabela** (table hint) que diz ao [[SQL]] Server para **não aplicar bloqueios** na leitura de dados e **ignorar bloqueios existentes** feitos por outras transações.

É como dizer:

> “Quero ler os dados **sem esperar**, mesmo que eles estejam sendo modificados agora.”

## ✅ O que ele faz?

- Permite **leituras mais rápidas**
    
- **Não espera** por transações que estejam atualizando dados
    
- Usa **"read uncommitted"**, ou seja: pode ler dados **ainda não confirmados (committed)**
    

---
## 📉 Riscos (CUIDADO):

- Pode retornar **dados sujos**: dados que ainda vão ser desfeitos por um `ROLLBACK`
    
- Pode ler a **mesma linha mais de uma vez** (caso esteja sendo movida)
    
- Pode **pular linhas** ou trazer dados inconsistentes em JOINs
    

---

## 📘 Exemplo:

```sql
SELECT *
FROM Clientes WITH (NOLOCK)
WHERE Ativo = 1;
```

Esse comando vai buscar os clientes ativos **sem travar** a tabela `Clientes` e **sem respeitar bloqueios** de outras transações.

## 🛠 Quando usar (com cuidado!):

- Em **consultas de leitura somente** onde a **performance é mais importante que a precisão**
    
- Relatórios, dashboards ou consultas que toleram **dados temporariamente inconsistentes**
    
- Nunca em operações críticas ou financeiras
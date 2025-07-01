Um **índice** é uma estrutura usada pelo banco de dados para **acelerar a busca e filtragem de dados**, como um índice no final de um livro — ele **não armazena os dados, mas aponta onde encontrá-los rapidamente**.

## 🧠 Para que serve?

- **Melhorar performance** de consultas (`SELECT`, `JOIN`, `WHERE`, `ORDER BY`)
    
- Acelerar **buscas por chaves** (como `ClienteID`, `Email`, `CPF`)
    
- Evitar **full scans** (leitura de toda a tabela)


## 🏗️ Exemplo prático:

Se pegarmos a tabela `Clientes` com milhões de registros, e rodar isso:
```sql
SELECT * FROM Clientes WHERE Email = 'cliente@exemplo.com';
```
Sem índice, o banco precisa **varrer linha por linha** (muito lento).  
Com um índice sobre `Email`, ele vai **direto no ponto**.

## 🛠️ Como criar um índice

### Índice simples:
```sql
CREATE INDEX idx_Clientes_Email ON Clientes (Email);
```

### Índice composto (usado quando a consulta filtra por mais de uma coluna):
```sql
CREATE INDEX idx_Ordens_Cliente_Tecnico ON Ordens (ClienteID, TecnicoID);
```

## ✅ Tipos de índices

|Tipo|Uso principal|
|---|---|
|**Clustered**|Define a **ordem física** dos dados na tabela (só pode ter 1)|
|**Non-Clustered**|Índice separado da tabela, **pode ter vários**|
|**Único (UNIQUE)**|Garante que não haja duplicatas na coluna|
|**Composto**|Usa mais de uma coluna como chave|
|**Full-text index**|Para buscas em texto longo (ex: artigos, descrições)|

## ⚠️ Cuidados com índices

- **Demoram para ser atualizados** (impactam `INSERT`, `UPDATE`, `DELETE`)
    
- **Usar demais pode piorar** performance ao invés de melhorar
    
- Devem ser criados **com base nas consultas reais** do sistema

---

## 🧪 Verificando índices usados
```sql
SET STATISTICS IO ON;
-- Consulta
SELECT * FROM Ordens WHERE ClienteID = 5;
```
Ou, em ferramentas como **SQL Server Management Studio**, usar o **Execution Plan** (Plano de Execução) para ver **se o índice foi utilizado**.
O `SET NOCOUNT` é um comando no [[SQL]] Server que controla se o número de linhas afetadas por uma instrução (como `INSERT`, `UPDATE`, `DELETE` ou `SELECT`) será retornado como mensagem ao final da execução.

### 🔍 O que faz o `SET NOCOUNT ON`?

Quando você usa:
```sql
SET NOCOUNT ON;
```

Você **impede** que o SQL Server envie para o cliente a mensagem do tipo:
```scss
(3 rows affected)
```

### ✅ Vantagens de usar `SET NOCOUNT ON`

1. **Melhora de desempenho** em procedures que fazem muitos comandos, pois evita a troca de mensagens desnecessárias entre servidor e cliente.
    
2. **Evita problemas com triggers ou aplicações** que não sabem lidar com o retorno das mensagens de contagem de linhas.
    
3. **Melhora a legibilidade dos logs e resultados em ambientes com muitas operações.**
    

### 👎 Quando _não_ usar?

Se sua aplicação depende de saber quantas linhas foram afetadas por um comando, você pode querer deixar o `NOCOUNT` desligado:
```sql
SET NOCOUNT OFF;
```

### 📌 Exemplo prático:

```sql
CREATE PROCEDURE AtualizarCliente
AS
BEGIN
    SET NOCOUNT ON;

    UPDATE Cliente SET Ativo = 1 WHERE UltimaCompra > GETDATE() - 30;

    -- Outras instruções aqui
END
```

Com `SET NOCOUNT ON`, ao executar a procedure, não será exibida a mensagem "X rows affected", o que é útil em processos automatizados ou rotinas em lote.
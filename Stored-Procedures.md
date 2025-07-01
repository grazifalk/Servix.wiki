Uma **Stored Procedure** (ou **procedimento armazenado**) é um **bloco de código [[SQL]] nomeado, salvo no banco de dados**, que pode ser **executado sob demanda**, como se fosse uma função.

## 🧠 Para que serve uma stored procedure?

- **Automatizar rotinas** no banco de dados (relatórios, cálculos, atualizações).
    
- Reutilizar lógica SQL de forma padronizada.
    
- Melhorar a **performance** (executado no servidor).
    
- Centralizar regras de negócio no banco.
    
- Evitar repetição de código em aplicações.

## 📘 Sintaxe básica:
```sql
CREATE PROCEDURE NomeDaProcedure
    @Parametro1 Tipo,
    @Parametro2 Tipo = ValorPadrao -- opcional
AS
BEGIN
    -- Bloco de instruções SQL
    SELECT ...;
END;
```

## 🔄 Como executar:
```sql
EXEC sp_ObterOrdensPorCliente @ClienteID = 5;
```

## ✅ Vantagens das procedures:

|Vantagem|Explicação|
|---|---|
|**Reutilizável**|Pode ser chamada várias vezes, por diferentes sistemas ou scripts|
|**Organizada**|Centraliza lógica em um só lugar|
|**Mais segura**|Pode-se dar permissão de execução sem liberar acesso direto às tabelas|
|**Performance**|Otimizada pelo SQL Server, que pode manter planos de execução em cache
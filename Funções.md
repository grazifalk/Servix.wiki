Uma **função escalar** no [[SQL]] (também chamada de _scalar function_) é uma **função definida pelo usuário (UDF – User Defined Function)** que **retorna um único valor** (ou seja, **um escalar**) com base em um ou mais parâmetros de entrada.

### 🧠 Para que serve?

Ela é útil para **centralizar regras de negócio**, **formatar dados**, **realizar cálculos** ou **simplificar consultas repetitivas**, mantendo o código mais limpo e reutilizável.

📘 Sintaxe básica:
```sql
CREATE FUNCTION NomeDaFuncao (@parametro Tipo)
RETURNS TipoDeRetorno
AS
BEGIN
    DECLARE @resultado TipoDeRetorno;
    
    -- Lógica aqui
    SET @resultado = <alguma operação>;
    
    RETURN @resultado;
END
```

### 🚀 Como usar:

Você pode usar essa função em consultas SQL como se fosse uma função nativa.

### ✅ Vantagens:

- Reutilizável
    
- Encapsula lógica
    
- Deixa consultas mais legíveis

### ⚠️ Cuidados:

- Pode impactar performance se usada em grandes volumes dentro de `SELECT`, especialmente em joins.
    
- Funções escalares linha-a-linha (row-by-row) são menos performáticas que soluções com `JOIN` ou `APPLY`.
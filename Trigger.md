Uma **trigger** (ou **gatilho**) é um **bloco de código [[SQL]] que é executado automaticamente** quando um evento específico ocorre em uma tabela ou visão.

Ela reage a eventos como:

- `INSERT`
    
- `UPDATE`
    
- `DELETE`

## 🎯 Para que serve?

- **Auditoria de alterações** (registrar logs).
    
- **Validações automáticas**.
    
- **Atualizações em cascata** (ex: mudar status de uma ordem quando um serviço é inserido).
    
- **Impedir alterações inválidas**.
    
- **Enviar notificações ou alimentar tabelas auxiliares**.

## 🧱 Sintaxe básica:
```sql
CREATE TRIGGER NomeDaTrigger
ON NomeDaTabela
AFTER INSERT | UPDATE | DELETE
AS
BEGIN
    -- Código que será executado automaticamente
END;
```

## 🔄 Tipos de triggers

|Tipo|Quando executa|
|---|---|
|`AFTER`|Após a ação ocorrer (completa)|
|`INSTEAD OF`|Substitui a ação original (ex: evita um `DELETE`)|

## ✅ Benefícios

- **Automação** de tarefas no banco
    
- **Consistência de dados** garantida
    
- **Auditoria automática** sem depender do sistema externo
    

---
## ⚠️ Cuidados

- Triggers podem impactar performance se forem muito pesadas.
    
- Evite lógica complexa ou recursiva dentro de triggers.
    
- Sempre teste bem, pois elas rodam **automática e silenciosamente**.
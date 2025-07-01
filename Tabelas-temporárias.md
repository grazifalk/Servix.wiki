As tabelas com `@` e `#` são **tabelas temporárias** utilizadas no [[SQL]], mas têm **diferenças importantes** no escopo e comportamento.

## 📌 Tabela com `@` → **Variável de tabela**
```sql
DECLARE @MinhaTabela TABLE (
    ID INT,
    Nome VARCHAR(100)
);
```
### ✅ Características:

- Escopo **local ao batch**, procedure ou função onde foi declarada
    
- Não pode ser criada dinamicamente (sem `EXEC` dinâmico)
    
- **Não é registrada** no tempdb como objeto físico
    
- Geralmente **mais rápida para pequenas quantidades de dados**
    
- Não permite **índices não-clusterizados explícitos** (sem truques)
    

---

## 📌 Tabela com `#` → **Tabela temporária**
```sql
CREATE TABLE #MinhaTabela (
    ID INT,
    Nome VARCHAR(100)
);
```
### ✅ Características:

- Criada fisicamente na base de dados `tempdb`
    
- Permite **índices, constraints, joins complexos, etc**
    
- Pode ser usada em várias partes de um batch ou procedure
    
- **Desaparece automaticamente** ao final da sessão/conexão
    
- Mais adequada para **grandes volumes de dados**

## 📋 Comparação direta:

|Aspecto|`@MinhaTabela` (variável)|`#MinhaTabela` (temporária)|
|---|---|---|
|Escopo|Local ao bloco (batch/proc)|Sessão inteira (ou conexão)|
|Tamanho ideal|Pequenos dados|Médios e grandes volumes|
|Índices/Constraints|Limitado|Completo suporte|
|Armazenamento|Memória (tempdb em background)|`tempdb` como tabela física|
|Visível fora da procedure|Não|Sim (enquanto na mesma sessão)|
## 📌 E a `##MinhaTabela`?

- Tabela **temporária global**
    
- Visível por **todas as conexões**
    
- Só desaparece quando **todas as sessões** terminam
    

---

## 🧠 Dica prática:

- Usar `@` para tabelas **simples e rápidas**
    
- Usar `#` para tabelas **complexas ou grandes**
    
- Evitar `##` a não ser que **realmente precise** compartilhar entre sessões
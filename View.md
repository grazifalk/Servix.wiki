Uma **VIEW** (ou **visão**) é como uma **tabela virtual** no banco de dados. Ela **não armazena dados fisicamente**, mas sim uma **consulta [[SQL]] salva** que pode ser usada como se fosse uma tabela.

### 📘 Para que serve uma VIEW?

- Organizar consultas complexas de forma reutilizável.
    
- Facilitar acesso a dados com junções (`JOIN`) e filtros prontos.
    
- Melhorar a segurança, mostrando apenas colunas específicas para determinados usuários.
    
- Abstrair a lógica do sistema, criando “camadas” entre os dados reais e o uso prático.

### ⚠️ Observações importantes:

- A view **reflete os dados atualizados** das tabelas de origem.
    
- Algumas views **não são atualizáveis** (por exemplo, se usarem `GROUP BY`, `DISTINCT` ou agregações).
    
- Views ajudam na **manutenção do código SQL**, pois centralizam consultas comuns.
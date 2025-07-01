CURSOR é uma forma de navegar pelos dados do [[SQL]] (dados de tabela, consulta, query) de modo sequencial. Vai pra primeira linha, pega conjunto de dados da primeira linha, trabalha com esses dados e em algum momento vai pedir a próxima linha através do **FETCH NEXT**.

Declaração de variáveis (Se declarei um cursor em que vou pegar dois campos, preciso declarar duas variáveis):
```
Declare @tipoParceriaId Int, @sigla VarChar(15);
```

O cursor é declarado, assim como declaramos uma variável, informando o nome do cursor e sobre qual query ele vai atuar:
``` 
Declare _cursorParceria CURSOR FOR [COMANDO QUE QUER EXECUTAR];
```

É necessário abrir o cursor para começar a fazer a leitura:
``` 
Open _cursorParceria;
```

Após abrir o cursor, irá navegar entre os dados. Para isso, é necessário usar o **Fetch Next** fará a leitura da primeira linha e ficará posicionado para ler o próximo registro. Para ir para o próximo registro precisaremos saber se o **Fetch Next** deu certo, então usamos o **@@Fetch_Status**:
```
Fetch Next From _cursorParceria Into @tipoParceriaId, @sigla;
```

É nessa parte da estrutura que poderemos fazer a navegação dos dados e passar as demais instruções do que deverá ser feito, como criar um loop:
``` sql
While (@@Fetch_Status = 0)

Begin
	(aqui posso fazer o que quiser: print, select, insert...)
	
	Fetch Next From _cursorParceria Into @tipoParceriaId, @sigla; (é necessário chamar novamente essa linha pra ler a próxima, do contrário ficará em um loop infinito)
	
End
```

Quando terminar de navegar nos dados, é necessário fechar o cursos para terminar a leitura:
```
Close _cursorParceria;
```

Em seguida, é necessário desalocar o cursor da memória:
```
Deallocate _cursorParceria;
```

**Estrutura Completa:**
``` sql
Declare @tipoParceriaId Int, @sigla VarChar(15);

Declare _cursorParceria CURSOR FOR Select TipoParceriaId, Sigla From TipoParceria;

Open _cursorParceria;

Fetch Next From _cursorParceria Into @tipoParceriaId, @sigla;

While (@@Fetch_Status = 0)
Begin
	Print Concat('Id = ', @tipoParceriaId);
	Print Concat('Sigla = ', @sigla);
	(aqui posso fazer o que quiser: select, insert...)

	Fetch Next From _cursorParceria Into @tipoParceriaId, @sigla;
End

Close _cursorParceria;

Deallocate _cursorParceria;
```

Existem diferentes tipos de cursores e instruções do SQL que podem ser usados. Segue alguns exemplos:

- **FAST_FORWARD:** cursor somente leitura e somente avanço (não é possível voltar linhas ou atualizar dados. É mais leve e rápido.);
- **STATIC:** cursor somente leitura, mas pode voltar;
- **FETCH NEXT:** pega a próxima linha disponível no cursor;
- **FETCH PRIOR:** Volta para a linha anterior no cursor (se estiver em um cursor SCROLL, é necessário declarar o cursor como scroll);
- **@@Fetch_Status:** variável do sistema que retorna 0 (sucesso, fetch retornou uma linha), -1 (fim dos dados, não há mais linhas para ler) ou -2 (erro, o cursor não está na posição válida). Enquanto estiver no loop é zero, quando não conseguir pegar o próximo registro seta para -1.

## 🧩 EXERCÍCIO PRÁTICO

### Cenário:
Você recebeu um arquivo contendo os números da sorte que deveriam ter sido atribuídos a cada `CONTRATOSEGURADO`. Para validar se houve inconsistência na gravação, você carregou esse arquivo para uma **tabela temporária** no SQL Server, chamada `#TEMP_ARQUIVO_NUMEROS_SORTE`.

### Objetivo:
1. Comparar os números da sorte gravados em `CONTRATOSEGURADOSORTEIO` com os números esperados da tabela temporária;
    
2. Atualizar os que estiverem incorretos;
    
3. Registrar a alteração em um log.

### 📋 Massa para testes:

```sql
SELECT TOP 5 CONTRATOSEGURADOSORTEIOID, CS.CONTRATOSEGURADOID, NUMEROCERTIFICADO, SERIETITULO, NUMEROTITULO FROM CONTRATOSEGURADOSORTEIO CSS
INNER JOIN CONTRATOSEGURADO CS ON CS.CONTRATOSEGURADOID = CSS.CONTRATOSEGURADOID
WHERE CS.CONTRATOID = 53067;

/*CONTRATOSEGURADOSORTEIOID	CONTRATOSEGURADOID	NUMEROCERTIFICADO	SERIETITULO	NUMEROTITULO
6839267	10680522	553067000173	545	95432
922028	10680523	553067000174	713	17301
922029	10680524	553067000175	685	35143
6840151	10680525	553067000176	447	475
6841199	10680526	553067000177	906	11134

RESTAURAR DADOS ORIGINAIS:
UPDATE CONTRATOSEGURADOSORTEIO SET NUMEROTITULO = 95432 WHERE CONTRATOSEGURADOSORTEIOID = 6839267;
UPDATE CONTRATOSEGURADOSORTEIO SET NUMEROTITULO = 17301 WHERE CONTRATOSEGURADOSORTEIOID = 922028;
UPDATE CONTRATOSEGURADOSORTEIO SET NUMEROTITULO = 35143 WHERE CONTRATOSEGURADOSORTEIOID = 922029;
UPDATE CONTRATOSEGURADOSORTEIO SET NUMEROTITULO = 475	WHERE CONTRATOSEGURADOSORTEIOID = 6840151;
UPDATE CONTRATOSEGURADOSORTEIO SET NUMEROTITULO = 11134 WHERE CONTRATOSEGURADOSORTEIOID = 6841199;
*/
```

### 📋 01- Criar uma tabela temporária (para simular o arquivo de movimentação):

```sql
DROP TABLE IF EXISTS #TEMP_ARQUIVO_NUMEROS_SORTE;
CREATE TABLE #TEMP_ARQUIVO_NUMEROS_SORTE (
    CONTRATOSEGURADOSORTEIOID INT,
    NUMEROSORTE_ARQUIVO VARCHAR(5)
);
```

### 📋 02- Popular tabela temporária

```sql
INSERT INTO #TEMP_ARQUIVO_NUMEROS_SORTE (CONTRATOSEGURADOSORTEIOID, NUMEROSORTE_ARQUIVO)
VALUES
    (6839267, '11111'),
    (922028, '22222'),
    (922029, '33333'),
    (6840151, '44444'),
    (6841199, '55555');
    
SELECT * FROM #TEMP_ARQUIVO_NUMEROS_SORTE;
```

### 📋 03- Criar tabela temporária para armazenar log de atualização

```sql
DROP TABLE IF EXISTS #TEMP_LOG;

CREATE TABLE #TEMP_LOG (
	MENSAGEM VARCHAR(250)
);

SELECT * FROM #TEMP_LOG;
```
### 💻 04- Resolução com `CURSOR:`

```sql
Declare @ContratoSeguradoSorteioId int, @NumeroSorteBanco VarChar(5), @NumeroSorteArquivo VarChar(5);

Declare _cursorValidacaoNumerosSorte CURSOR FOR SELECT 
												CSS.CONTRATOSEGURADOSORTEIOID,
												CSS.NUMEROTITULO,
												TEMP.NUMEROSORTE_ARQUIVO
											FROM CONTRATOSEGURADOSORTEIO CSS
											INNER JOIN #TEMP_ARQUIVO_NUMEROS_SORTE TEMP ON TEMP.CONTRATOSEGURADOSORTEIOID = CSS.CONTRATOSEGURADOSORTEIOID
											WHERE CSS.NUMEROTITULO IS NOT NULL
											  AND TEMP.NUMEROSORTE_ARQUIVO IS NOT NULL
											  AND CSS.NUMEROTITULO <> TEMP.NUMEROSORTE_ARQUIVO;

Open _cursorValidacaoNumerosSorte;

Fetch Next From _cursorValidacaoNumerosSorte Into @ContratoSeguradoSorteioId, @NumeroSorteBanco, @NumeroSorteArquivo;

While (@@Fetch_Status = 0)
	Begin
	UPDATE CONTRATOSEGURADOSORTEIO SET NUMEROTITULO = @NumeroSorteArquivo WHERE CONTRATOSEGURADOSORTEIOID = @ContratoSeguradoSorteioId;

	IF @@ROWCOUNT > 0
		Begin
		INSERT INTO #TEMP_LOG (MENSAGEM) VALUES (Concat('O número da sorte ', @NumeroSorteBanco, ' foi atualizado para ', @NumeroSorteArquivo, '. Data Evento: ', GetDate()));
		End
	Fetch Next From _cursorValidacaoNumerosSorte Into @ContratoSeguradoSorteioId, @NumeroSorteBanco, @NumeroSorteArquivo;
	End

Close _cursorValidacaoNumerosSorte;

Deallocate _cursorValidacaoNumerosSorte;
```
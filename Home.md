# Testes Unitários na OO1

## Paradigmas de Linguagens de Programação
* Vitor Maciel - vmf
* Denini Silva - dgs


## Objectivo do Projeto:
* Implementar testes unitários na linguagem orientadas a objeto 1

1. Assertions
> assert equals, true, false

2. Test Suite
> Agrupa testes relacionados

3. Test Fixtures
> Setup e TearDown para cada suite

4. Test Case
> Unidade/função que realiza um teste

5. Test Runner
> Orquestra a execução dos testes

# BNF Atual
```
Programa ::= "{" DecClasse ";" Comando "}"

Comando ::= Atribuicao
            | ComDeclaracao
            | While
            | IfThenElse
            | IO
            | Comando ";" Comando
            | Skip
            | New
            | ChamadaMetodo

Skip ::=

ComDeclaracao :: = "{" DecVariavel ";" Comando"}"

While ::= "while" Expressao do" "{" Comando"}"

IfThenElse ::= "if" Expressao "then" "{" Comando"}"
                | "if" Expressao "then" "{" Comando"}" "else" "{" Comando"}"


ChamadaMetodo ::= Expressao "." Id "(" ListaExpressao ")" | Expressao "." Id "("")"

ListaExpressao ::= Expressao | Expressao "," ListaExpressao

New ::= LeftExpression ":=" "new" Id

Atribuicao ::= LeftExpression ":=" Expressao

IO ::= "write" "(" Expressao ")" | "read" "(" Id ")"

Expressao ::= Valor | ExpUnaria | ExpBinaria | LeftExpression | this

Valor ::= ValorConcreto

ValorConcreto ::= ValorInteiro | ValorBooleano | ValorString | ValorNull

ExpUnaria ::= "-" Expressao | "not" Expressao | "length" Expressao

ExpBinaria ::= Expressao "+" Expressao
                | Expressao "-" Expressao
                | Expressao "and" Expressao
                | Expressao "or" Expressao
                | Expressao "==" Expressao
                | Expressao "++" Expressao

LeftExpression ::= Id | AcessoAtributo

AcessoAtributo ::= LeftExpression.Id | this.Id

DecClasse ::= "classe" Id "{" DecVariavel ";" DecProcedimento "}"
                | DecClasse "," DecClasse

DecVariavel ::= Tipo Id "=" Expressao
                | DecVariavel "," DecVariavel
                | Tipo Id ":=" "new" Id

DecProcedimento ::= "proc" Id "(" ListaDeclaracaoParametro ")" "{" Comando "}"
                    | DecProcedimento "," DecProcedimento

ListaDeclaracaoParametro ::= Tipo Id | Tipo Id "," ListaDeclaracaoParametro

Tipo ::= TipoClasse | TipoPrimitivo

TipoClasse ::= Id

TipoPrimitivo ::= "string" | "int" | "boolean"
```

## NOVAS FEATURES BNF
```
Comando ::= Atribuicao

    | ComandoDeclaracao

    | While

    | IfThenElse

    | IO

    | Comando ";" Comando

    | Skip

    | ChamadaProcedimento

    | ChamadaTeste

    | Assercao


ComandoDeclaracao :: = "{" Declaracao [ "," DeclaracaoTestes] ";" Comando "}"

DeclaracaoTestes ::= [DeclaracaoTesteSetup] DeclaracaoTeste [DeclaracaoTesteTearDown]

DeclaracaoTeste ::= DecTest | DecTestComposto

DecTestComposto ::= DecTest | DecTestComposto

DecTest ::= "test" ID "(" ")" "{" Comando "}"

DeclaracaoTesteSetup ::= "test_setup" "(" ")" "{" Comando "}"

DeclaracaoTesteTearDown ::= "test_teardown" "(" ")" "{" Comando "}"


Assercao ::= AssertTrue

    | AssertFalse

    | AssertEquals

AssertTrue ::=  "assert_true" "(" Expressao ")"

AssertFalse ::=  "assert_false" "(" Expressao ")"

AssertEquals ::=  "assert" "(" Expressao "," Expressao ")"

```

### Features novas
#### Palavras chaves:
```
"test" -> Declara uma função de teste
"test_setup" -> Declara uma função que é executada antes cada teste 
"test_teardown" -> Declara uma função que é executada após cada teste
"assert_true" -> Asserção unária positiva de valor booleano
"assert_false" -> Asserção unária negativa de valor booleano
"assert" -> Asserção binária de demais valores
```
### Sintaxe:
```pascal
{
  var a = 0,
  var b = 0,

  test_setup(){
     a := 1;
     b := 2;
  },

  test testA(){
      a := a + a;
      b := b * b;
      assert(2, a);
      assert(4, b);
  },

  test testB(){
      a := a + b;
      b := a * b;
      assert_true(a == 3);
      assert_false(b == 3);
      assert(a, b); // failure
  },

  test_teardown(){
      a := 0;
      b := 0;
  };
}
```
Output:
```
comecando os testes
.F
testB -> FAILED: assertion error, expecting "3" but was "2"

1 of 2 tests fail
```
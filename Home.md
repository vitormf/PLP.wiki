# Testes Unitários na OO1

## Paradigmas de Linguagens de Programação
* Vitor Maciel - vmf
* Denini Silva - dgs


## Objectivo do Projeto:
* Implementar testes unitários na linguagem imperativa 2

1. Assertions
> assert equals, true, false

2. Test Fixtures
> Setup e TearDown

3. Test Case
> Unidade/função que realiza um teste

4. Test Runner
> Orquestra a execução dos testes

## BNF ATUAL
```
Programa ::= Comando

Comando ::= Atribuicao

    | ComandoDeclaracao

    | While

    | IfThenElse

    | IO

    | Comando ";" Comando

    | Skip

    | ChamadaProcedimento

Skip ::=

Atribuicao ::= Id ":=" Expressao

Expressao ::= Valor | ExpUnaria | ExpBinaria | Id

Valor ::= ValorConcreto

ValorConcreto ::= ValorInteiro | ValorBooleano | ValorString

ExpUnaria ::= "-" Expressao | "not" Expressao | "length" Expressao

ExpBinaria ::= Expressao "+" Expressao

    | Expressao "-" Expressao

    | Expressao "and" Expressao

    | Expressao "or" Expressao

    | Expressao "==" Expressao

    | Expressao "++" Expressao

ComandoDeclaracao :: = "{" Declaracao ";" Comando "}"

Declaracao ::= DeclaracaoVariavel

    | DeclaracaoProcedimento

    | DeclaracaoComposta

DeclaracaoVariavel ::= "var" Id "=" Expressao 

DeclaracaoComposta ::= Declaracao "," Declaracao

DeclaracaoProcedimento ::= "proc" Id "(" [ ListaDeclaracaoParametro ] ")" "{" Comando "}"

ListaDeclaracaoParametro ::= Tipo Id | Tipo Id "," ListaDeclaracaoParametro

Tipo ::= "string" | "int" | "boolean"

While ::= "while" Expressao "do" Comando

IfThenElse ::= "if" Expressao "then" Comando "else" Comando

IO ::= "write" "(" Expressao ")" | "read" "(" Id ")"

ChamadaProcedimento ::= "call" Id "(" [ ListaExpressao ] ")" 

ListaExpressao ::= Expressao | Expressao, ListaExpressao

```
## NOVA BNF

```
TODO
```

## DIFF BNF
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

DeclaracaoTestes ::= [DeclaracaoTesteSetup] [DeclaracaoTesteBefore] DeclaracaoTeste [DeclaracaoTesteAfter]

DeclaracaoTeste ::= DecTest | DecTestComposto

DecTestComposto ::= DecTest | DecTestComposto

DeclaracaoTesteSetup ::= "test_setup" "(" ")" "{" Comando "}"

DeclaracaoTesteBefore ::= "test_before" "(" ")" "{" Comando "}"

DeclaracaoTesteAfter ::= "test_after" "(" ")" "{" Comando "}"


Assercao ::= AssertTrue

    | AssertFalse

    | AssertEquals

AssertTrue ::=  "assert_true" "(" Expressao ")"

AssertFalse ::=  "assert_false" "(" Expressao ")"

AssertEquals ::=  "assert_equals" "(" Expressao "," Expressao ")"

ChamadaTeste ::= "run" Id "(" ")"

```

### Features novas
#### Palavras chaves:
```
"test" -> Declara uma função de teste
"test_setup" -> Declara uma função que é executada antes cada teste 
"test_before" ->Declara uma função que é executada antes de cada teste
"test_after" -> Declara uma função que é executada após cada teste
"assert_true" -> Asserção unária positiva de valor booleano
"assert_false" -> Asserção unária negativa de valor booleano
"assert_equals" -> Asserção binária de demais valores
```
### Sintaxe:
```
test testA(){
    a := 10
    b := 5
    assert_equals(a, b)
}

TODO
```

## Exemplos:
```
TODO
```
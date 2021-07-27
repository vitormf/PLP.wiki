# Testes Unitários na LI & OO1

Apresentação:
- https://docs.google.com/presentation/d/1q7rAxmcumyO6z9XwrNCZaes_YEZStUjAZwAlgji0xbw/edit?usp=sharing
- Compartilhado apenas com emails do CIn

## Paradigmas de Linguagens de Programação
* Vitor Maciel - vmf
* Denini Silva - dgs


## Objetivo do Projeto:

* Implementar testes unitários nas linguagens Imperativa 2 e Orientadas a Objeto 1

1. Assertions
> assert equals, true, false

2. Test Suite
> Agrupa testes relacionados

3. Test Fixtures
> Setup e TearDown para cada suite

4. Test Case
> Unidade/função que realiza um teste

5. Test Suite Executor
> Orquestra a execução das suítes de teste

6. Test Runner
> Coleta status das execuções e gera report

# LI2
## BNF Atual LI2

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

## Novas Features BNF LI2

* [BNF LI2](https://github.com/vitormf/PLP/blob/li2-unit-test/Imperativa2/FONTES.md)

## Palavras chaves LI2:

```
"test" -> Declara uma função de teste
"test_setup" -> Declara uma função que é executada antes cada teste 
"test_teardown" -> Declara uma função que é executada após cada teste
"assert_true" -> Asserção unária positiva de valor booleano
"assert_false" -> Asserção unária negativa de valor booleano
"assert" -> Asserção binária de demais valores
```

## Sintaxe LI2
```pascal
{
    var a = 0,
    var b = 0,

    test_setup() {
        a := 1;
        b := 2
    },

    test testA() {
        a := a + a;
        b := b + b;
        assert(2, a);
        assert(4, b)
    },

    test testB() {
        a := a + b;
        b := a - b;
        assert_true(a == 3);
        assert_false(b == 3);
        assert(a, b) // failure
    },

    test_teardown() {
        a := 0;
        b := 0
    };

    skip
}
```
## Output LI2
```
testA: sucesso
testB: FALHOU - Esperava "3" mas era "1"
```

# OO1

## BNF OO1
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

## Novas Features BNF OO1

* [BNF OO1](https://github.com/vitormf/PLP/blob/oo1-unit-test/Objetos1/FONTES.md)

## Palavras chaves OO1:
```
"suite" -> Declara um grupo de testes
"test" -> Declara uma função de teste
"setup" -> Declara uma função que é executada antes de cada teste da suíte
"teardown" -> Declara uma função que é executada após cada teste da suíte
"assertTrue" -> Asserção unária positiva de valor booleano
"assertFalse" -> Asserção unária negativa de valor booleano
"assert" -> Asserção binária de demais valores
```

## Sintaxe OO1:
```pascal
{
    classe Calculadora {
        int valor = 0;
        proc setValor(int valor) {
            this.valor := valor
        },
        proc soma(int valor) {
            this.valor := this.valor + valor
        },
        proc subtrai(int valor) {
            this.valor := this.valor - valor
        },
        proc print() {
            write(this.valor)
        }
    };

    suite CalculadoraTeste {
        Calculadora calc := new Calculadora;
        setup() {
            this.calc := new Calculadora;
            assert(0, ((this).calc).valor)
        },
        teardown() {
            this.calc := null;
            assert(null, this.calc)
        },
        test valorInicial() {
            assert(0, ((this).calc).valor)
        },
        test setValor() {
            (this).calc.setValor(1);
            assert(1, ((this).calc).valor)
        },
        test soma() {
            (this).calc.setValor(3);
            (this).calc.soma(2);
            assert(5, ((this).calc).valor)
        },
        test subtrai() {
            (this).calc.setValor(10);
            (this).calc.subtrai(4);
            assert(6, ((this).calc).valor)
        },
        test testeAssertTrue() {
            assertTrue(10 == 6+4)
        },
        test testeAssertFalse() {
            assertFalse(10 == 1)
        },
        test falhaEsperada() {
            assert(true, false)
        }
    };

    {
        Calculadora c := new Calculadora;
        c.print()
    }
}
```

## Output OO1:
```
CalculadoraTeste.valorInicial(): sucesso
CalculadoraTeste.setValor(): sucesso
CalculadoraTeste.soma(): sucesso
CalculadoraTeste.subtrai(): sucesso
CalculadoraTeste.testeAssertTrue(): sucesso
CalculadoraTeste.testeAssertFalse(): sucesso
CalculadoraTeste.falhaEsperada(): FALHOU - Esperava "true" mas era "false"
```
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

5. Test Suite Executor
> Orquestra a execução das suítes de teste

6. Test Runner
> Coleta status das execuções e gera report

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

[Programa](https://github.com/vitormf/PLP/blob/oo1-unit-test/Objetos1/src/loo1/plp/orientadaObjetos1/Programa.java) ::= "{" [DecClasse](https://github.com/vitormf/PLP/blob/oo1-unit-test/Objetos1/src/loo1/plp/orientadaObjetos1/declaracao/classe/DecClasse.java) ";" [DecTestSuite](https://github.com/vitormf/PLP/blob/oo1-unit-test/Objetos1/src/loo1/plp/orientadaObjetos1/declaracao/classe/DecTesteSuite.java) ";" [Comando](https://github.com/vitormf/PLP/blob/oo1-unit-test/Objetos1/src/loo1/plp/orientadaObjetos1/comando/Comando.java) "}"

DecTestSuite ::= [DecTestSuiteAtomica](https://github.com/vitormf/PLP/blob/oo1-unit-test/Objetos1/src/loo1/plp/orientadaObjetos1/declaracao/classe/DecTesteSuiteSimples.java) | [DecTestSuiteComposta](https://github.com/vitormf/PLP/blob/oo1-unit-test/Objetos1/src/loo1/plp/orientadaObjetos1/declaracao/classe/DecTesteSuiteComposta.java)

DecTestSuiteComposta ::= [DecTestSuiteAtomica](https://github.com/vitormf/PLP/blob/oo1-unit-test/Objetos1/src/loo1/plp/orientadaObjetos1/declaracao/classe/DecTesteSuiteSimples.java) "," [DecTestSuite](https://github.com/vitormf/PLP/blob/oo1-unit-test/Objetos1/src/loo1/plp/orientadaObjetos1/declaracao/classe/DecTesteSuite.java)

DecTestSuiteAtomica ::= "suite" Id "{" DecVariavel ";" DecTeste "}"  
&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;
| "suite" Id "{" DecVariavel ";" DeclaracaoTesteSetup ";" DecTeste "}"  
&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;
| "suite" Id "{" DecVariavel ";" DeclaracaoTesteTearDown ";" DecTeste "}"  
&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;&ensp;
| "suite" Id "{" DecVariavel ";" [DeclaracaoTesteSetup](https://github.com/vitormf/PLP/blob/oo1-unit-test/Objetos1/src/loo1/plp/orientadaObjetos1/declaracao/procedimento/DecTesteSetup.java) ";" [DeclaracaoTesteTearDown](https://github.com/vitormf/PLP/blob/oo1-unit-test/Objetos1/src/loo1/plp/orientadaObjetos1/declaracao/procedimento/DecTesteTearDown.java) ";" [DecTeste](https://github.com/vitormf/PLP/blob/oo1-unit-test/Objetos1/src/loo1/plp/orientadaObjetos1/declaracao/procedimento/DecTeste.java) "}"

DeclaracaoTesteSetup ::= "setup" "(" ")" "{" Comando "}"

DeclaracaoTesteTearDown ::= "teardown" "(" ")" "{" Comando "}"

DecTest ::= [DecTestAtomica](https://github.com/vitormf/PLP/blob/oo1-unit-test/Objetos1/src/loo1/plp/orientadaObjetos1/declaracao/procedimento/DecTesteSimples.java) | [DecTestComposta](https://github.com/vitormf/PLP/blob/oo1-unit-test/Objetos1/src/loo1/plp/orientadaObjetos1/declaracao/procedimento/DecTesteComposta.java)

DecTestComposta ::= [DecTestAtomica](https://github.com/vitormf/PLP/blob/oo1-unit-test/Objetos1/src/loo1/plp/orientadaObjetos1/declaracao/procedimento/DecTesteSimples.java) "," [DecTest](https://github.com/vitormf/PLP/blob/oo1-unit-test/Objetos1/src/loo1/plp/orientadaObjetos1/declaracao/procedimento/DecTeste.java)

DecTestAtomica ::= "test" ID "(" ")" "{" Comando "}"

Comando ::= Atribuicao
            | ComDeclaracao
            | While
            | IfThenElse
            | IO
            | Comando ";" Comando
            | Skip
            | New
            | ChamadaMetodo
            | [Assert](https://github.com/vitormf/PLP/blob/oo1-unit-test/Objetos1/src/loo1/plp/orientadaObjetos1/comando/ChamadaAssert.java)
            | [AssertTrue](https://github.com/vitormf/PLP/blob/oo1-unit-test/Objetos1/src/loo1/plp/orientadaObjetos1/comando/ChamadaAssertTrue.java)
            | [AssertFalse](https://github.com/vitormf/PLP/blob/oo1-unit-test/Objetos1/src/loo1/plp/orientadaObjetos1/comando/ChamadaAssertFalse.java)

Assert ::=  "assert" "(" Expressao "," Expressao ")"

AssertTrue ::=  "assertTrue" "(" Expressao ")"

AssertFalse ::=  "assertFalse" "(" Expressao ")"


### Features novas
#### Palavras chaves:
```
"suite" -> Declara um grupo de testes
"test" -> Declara uma função de teste
"setup" -> Declara uma função que é executada antes de cada teste da suíte
"teardown" -> Declara uma função que é executada após cada teste da suíte
"assertTrue" -> Asserção unária positiva de valor booleano
"assertFalse" -> Asserção unária negativa de valor booleano
"assert" -> Asserção binária de demais valores
```
### Sintaxe:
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
Output:
```
CalculadoraTeste.valorInicial(): sucesso
CalculadoraTeste.setValor(): sucesso
CalculadoraTeste.soma(): sucesso
CalculadoraTeste.subtrai(): sucesso
CalculadoraTeste.testeAssertTrue(): sucesso
CalculadoraTeste.testeAssertFalse(): sucesso
CalculadoraTeste.falhaEsperada(): FALHOU - Esperava "true" mas era "false"
```
# scilab-learning

**Repositório de exemplos para aprendizado em Scilab.**

Este repositório contém scripts simples desenvolvidos para treinar conceitos básicos da linguagem **Scilab**, como entrada de dados, estruturas de repetição e decisão, operações matemáticas e geração de gráficos.

---

## Pré-requisitos

* Scilab 6.x ou superior
* Conhecimentos básicos de lógica de programação

---

## Como executar os arquivos

1. Abra o **Scilab**.
2. Navegue até a pasta do repositório.
3. Execute o script desejado com:

```scilab
exec('nome_do_arquivo.sci');
```

Ou abra o arquivo no **SciNotes** e pressione **F5**.

---

## Exemplos incluídos

### 1. Soma de números com estrutura `while`

```scilab
total = 0;
x = input('Digite o primeiro número: ');
while (x ~=0)
    total = total+x;
    x = input ('Digite o próximo número ou 0 para encerrar; ');
end
printf('A soma dos números informados é: %d', total);
```

**Descrição:**

* Solicita números ao usuário até que seja digitado `0`.
* Soma todos os valores informados.
* Demonstra uso de `while`, `input` e `printf`.

---

### 2. Gráfico das funções seno e cosseno

```scilab
clf
x = [0:0.1:4*%pi];
y1 = sin(x);
y2 = cos(x);
plot(x,y1, '-*b');
plot(x,y2,'-*dr');
xtitle('Funções seno e cosseno');
xlabel('Eixo X');
ylabel('Eixo Y');
legend('Seno', 'Cosseno');
```

**Descrição:**

* Gera um gráfico das funções seno e cosseno.
* Utiliza vetores, funções trigonométricas e múltiplos plots.
* Demonstra personalização de gráficos com títulos, rótulos e legenda.

---

### 3. Gráfico simples de pontos

```scilab
x = [-3, -2, -1, 0, 1, 2, 3];
y = [9, 4, 1, 0, 1, 4, 9];
plot(x,y);
```

**Descrição:**

* Plota um conjunto simples de pontos.
* Introduz a relação entre vetores `x` e `y`.

---

### 4. Comparação entre dois números (`if / else`)

```scilab
n1 = input ("informe o primeiro número:");
n2 = input("Informe o segundo número:");
if (n1==n2) then
    printf("os números fornecidos são iguais");
else
    printf("os números fornecidos são diferentes");
end
```

**Descrição:**

* Compara dois valores fornecidos pelo usuário.
* Demonstra estrutura condicional `if / else`.

---

### 5. Cálculo da área de um quadrado com validação

```scilab
lado = input("Informe a medida do lado da sala: ");
if (lado > 0) then
    area = lado * lado;
    printf("A area da sala é %f", area);
else
    printf("O valor informado é inválido! ");
end
```

**Descrição:**

* Calcula a área de um quadrado.
* Valida se o valor informado é positivo.
* Introduz verificação de erros de entrada.

---

### 6. Cálculo simples da área de um quadrado

```scilab
lado = input("Informe a medida do lado da sala: ");
area = lado * lado;
disp("A área do quadrado é: ");
disp(area);
```

**Descrição:**

* Versão simplificada do cálculo da área.
* Utiliza `disp` para exibir resultados.

---

## Objetivo do repositório

Este projeto tem como objetivo:

* Servir como material de estudo introdutório em Scilab;
* Reforçar conceitos básicos de programação científica;
* Auxiliar estudantes em disciplinas de cálculo numérico, métodos computacionais ou introdução à programação.

---

## Melhorias futuras (sugestões)

* Separar exemplos por arquivos individuais
* Padronizar nomes dos scripts (`exemplo01.sci`, `exemplo02.sci`, etc.)
* Adicionar comentários explicativos em cada linha
* Incluir exemplos com matrizes e funções

---

## Licença

Uso educacional e livre para estudo. Caso deseje, adicione uma licença MIT ou similar.

---

**Autor:** pnakamoto
**Descrição:** Just training and learning Scilab.

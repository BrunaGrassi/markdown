# TÍTULO: Principal
*Descrevendo um projeto fictício para treinar markdown*

![testando incluir uma imagem](https://cdn.theatlantic.com/thumbor/Kto-jp-IrA7TydSu5W5uB1FBDmA=/0x131:2555x1568/1952x1098/media/img/mt/2017/06/shutterstock_319985324/original.jpg)

**Exemplo:**

``` 
while True: 
texto = input("Digite uma palavra: ")
    if texto is None:
        print("A palavra está vazia. Digite uma palavra: ")
    elif len(texto) == 0:
        print("A palavra deve conter ao menos um caracter. Digite uma palavra: ")
    elif texto.isspace():
        print("A palavra não pode ser um espaço em branco. Digite uma palavra: ")
    else:
        print("Sua palavra: " + texto)
        break
```

***Lista:***
- Item 1
- Item 2
  - Subitem 1
  - Subitem 2
    - item 1
    - item 2
  - Subitem 3
- Item 3


**Lista numerada**

1. Abrir ...
2. Pesquisar ... 
3. Iniciar ...
4. Finalizar ...

*Teste Tabela:* 
| Coluna 1 | Coluna 2 | Coluna 3 | 
|----------|----------|:--------:|
|      item|     valor|     tempo|
|    item 2|     valor|     tempo|
|    item 3|     valor|     tempo|


**TO DO**
- [ ] item 1
- [x] item 2
- [x] item 3
- [ ] item 4
- [ ] item 5

<details>
  <summary>Conteúdo módulo 1</summary>

  texto oculto aqui
  1. lista
  2. numerada
</details>
<details>
  <summary>Conteúdo módulo 2</summary>

  - [ ] checklist
  - [ ] também
  - [x] pode
</details>

> [!WARNING]
> teste
> não quebra linha

> [!NOTE]
> teste
> não quebra linha

> [!TIP]
> teste
> não quebra linha

> [!IMPORTANT]
> teste
> não quebra linha

> [!CAUTION]
> teste
> não quebra linha


```mermaid
graph TD
A[Início] --> B[Fim] --> C{Objetivo}
```

```mermaid
graph DT
A(Início) --> B((Fim))
```

[#1](https://github.com/BrunaGrassi/markdown/issues/1) link para issue

---
https://github.com/BrunaGrassi/markdown/issues/1

---
[Aqui](https://www.markdownguide.org/cheat-sheet/) também é um link 

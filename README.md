# Teste insertAdjacentHTML — XSS Inseguro

Projeto simples em HTML com JavaScript embutido para demonstrar vulnerabilidade de XSS usando `insertAdjacentHTML`, mostrando como entradas do usuário podem ser executadas diretamente e evidenciar riscos básicos de segurança.

## Preview

<img src="preview.png" width="400">

## Funcionalidades

* Campo para digitação de texto pelo usuário.
* Inserção de itens na lista usando `insertAdjacentHTML`.
* Validação simples de campo vazio.
* Demonstração de como entradas maliciosas podem executar código.

## Tecnologias

* HTML5
* CSS
* JavaScript puro (sem bibliotecas externas)

## Estrutura do Projeto

```
teste-insertAdjacentHTML/
│
├─ preview.png
└─ index.html
```

## Como usar

Clone o projeto:

```
git clone https://github.com/DevLabatut/teste-insertAdjacentHTML.git
```

Entre na pasta:

```
cd teste-insertAdjacentHTML
```

Abra o arquivo no navegador:

```
index.html
```

Digite um conteúdo e clique em **Adicionar** para ver como o HTML é inserido e executado.

## Exemplos para teste

Você pode testar entradas como:

```
<b>Texto em negrito</b>
```

ou

```
<img src=x onerror=alert('XSS')>
```

para entender como o navegador interpreta o conteúdo inserido.

## Observações de segurança

* Projeto feito apenas para aprendizado.
* Não possui backend ou armazenamento de dados.
* Nunca utilize `insertAdjacentHTML` com dados do usuário em aplicações reais sem validação ou sanitização.
* Aplicações reais devem usar `textContent` ou criar elementos dinamicamente para prevenir XSS.

## Autor

| [<img src="https://github.com/DevLabatut.png" width=115><br><sub>DevLabatut</sub>](https://github.com/DevLabatut) |
| :---------------------------------------------------------------------------------------------------------------: |
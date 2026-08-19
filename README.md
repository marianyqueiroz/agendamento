# agendamento
# Agendamento Web

Projeto desenvolvido para demonstrar, de forma prática, como **HTML, CSS e JavaScript** trabalham juntos na construção de uma aplicação web.

O projeto consiste em uma **tela simples de agendamento**, contendo campos para nome, data e horário, além de um botão para confirmar o agendamento.

## Objetivo

O objetivo deste projeto é apresentar os fundamentos do desenvolvimento web e demonstrar o papel de cada uma das três principais tecnologias utilizadas no front-end:

* **HTML** → estrutura da aplicação
* **CSS** → aparência e apresentação visual
* **JavaScript** → comportamento e interatividade

Mesmo sem banco de dados ou integrações externas, a aplicação permite compreender como essas tecnologias se complementam para criar uma experiência funcional para o usuário.

## Tecnologias utilizadas

### HTML

O **HTML (HyperText Markup Language)** é responsável pela estrutura da aplicação.

Ele organiza os elementos que serão apresentados pelo navegador, como:

* Título da página;
* Formulário;
* Campos de preenchimento;
* Rótulos dos campos;
* Botão de confirmação.

Algumas das principais tags utilizadas no projeto são:

| Tag        | Função                             |
| ---------- | ---------------------------------- |
| `<h1>`     | Cria o título da página            |
| `<form>`   | Representa o formulário            |
| `<label>`  | Identifica os campos do formulário |
| `<input>`  | Permite a entrada de informações   |
| `<button>` | Cria o botão de ação               |

**HTML é a estrutura da aplicação.**

### CSS

O **CSS (Cascading Style Sheets)** é responsável pela aparência da página.

Neste projeto, ele é utilizado para:

* Definir cores;
* Ajustar fontes e tamanhos;
* Controlar espaçamentos;
* Centralizar elementos;
* Arredondar bordas;
* Criar sombras;
* Destacar o botão de confirmação;
* Melhorar a apresentação visual do formulário.

Uma analogia simples:

> **HTML é a estrutura da casa.**
> **CSS é a decoração da casa.**

### JavaScript

O **JavaScript** adiciona comportamento e interatividade à aplicação.

Neste exemplo, ele realiza três tarefas principais:

1. Identifica quando o usuário clica no botão de confirmação;
2. Captura os valores preenchidos nos campos;
3. Exibe uma mensagem de confirmação do agendamento.

Sem JavaScript, o formulário apresentaria os campos na tela, mas não teria a mesma capacidade de responder às ações realizadas pelo usuário.

**JavaScript é o comportamento da aplicação.**

## Como as tecnologias trabalham juntas

Quando o usuário interage com a página, as três tecnologias atuam em conjunto:

```text
HTML
 ↓
Organiza e estrutura os elementos

CSS
 ↓
Define a aparência e apresentação

JavaScript
 ↓
Adiciona comportamento e interatividade
```

Podemos resumir da seguinte forma:

| Tecnologia     | Responsabilidade |
| -------------- | ---------------- |
| **HTML**       | Estrutura        |
| **CSS**        | Aparência        |
| **JavaScript** | Interatividade   |

## Funcionamento da aplicação

O fluxo básico do sistema é:

1. O usuário acessa a tela de agendamento;
2. Preenche o **nome**;
3. Seleciona a **data**;
4. Seleciona o **horário**;
5. Clica em **Confirmar agendamento**;
6. O JavaScript captura as informações;
7. Uma mensagem de confirmação é exibida na tela.

## Estrutura do projeto

Uma possível organização dos arquivos é:

```text
agendamento/
│
├── index.html
├── style.css
├── script.js
└── README.md
```

### `index.html`

Responsável pela estrutura e pelos elementos da tela.

### `style.css`

Responsável pela estilização e apresentação visual da aplicação.

### `script.js`

Responsável pela lógica e pelas interações realizadas pelo usuário.

### `README.md`

Documento que apresenta o projeto, suas tecnologias e seu funcionamento.

## Como executar

Como o projeto utiliza apenas HTML, CSS e JavaScript, não é necessário instalar dependências ou configurar um servidor.

Basta clonar o repositório e abrir o arquivo `index.html` em um navegador.

```bash
git clone <URL_DO_REPOSITORIO>
cd agendamento
```

Depois, abra o arquivo `index.html`.

## Conceitos apresentados

Este projeto permite compreender conceitos fundamentais do desenvolvimento web, como:

* Estruturação de páginas com HTML;
* Estilização com CSS;
* Formulários HTML;
* Campos de entrada;
* Eventos em JavaScript;
* Captura de valores dos campos;
* Manipulação da página;
* Interatividade no front-end.

## Conclusão

O projeto **Agendamento** demonstra que uma aplicação web pode ser construída a partir da combinação de diferentes tecnologias, cada uma com uma responsabilidade específica.

**HTML cria a estrutura.**

**CSS define a aparência.**

**JavaScript adiciona comportamento.**

Embora seja uma aplicação simples e não possua banco de dados ou integrações externas, ela apresenta fundamentos que servem como base para o desenvolvimento de sistemas web maiores e mais complexos.

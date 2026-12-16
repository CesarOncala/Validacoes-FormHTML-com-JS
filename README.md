# Validações de Formulário HTML com JavaScript

Validações de formulários de cadastro de clientes e produtos usando a Constraint Validation API do HTML5 e JavaScript, com preenchimento de endereço por CEP. Projeto de estudo de front-end feito sobre o layout-base "Doguito" (HTML/CSS).

> 🇺🇸 English version below.

**Demo:** https://validacoes-form-html-com-js.vercel.app

## Funcionalidades

**Cadastro de cliente (`cad.js`)**
- Data de nascimento: bloqueia o cadastro de menores de 18 anos com `setCustomValidity`.
- CPF: rejeita valores com todos os dígitos iguais.
- CEP: remove caracteres não numéricos e busca o endereço na API pública [ViaCEP](https://viacep.com.br), preenchendo logradouro, cidade e estado.
- Ao clicar no botão, cada campo inválido (`validity.valid`) é destacado e recebe uma mensagem de erro com o nome do campo.

**Cadastro de produto (`cadproduto.js`)**
- Máscara de moeda no campo de preço (`R$ 0.000,00`) com a biblioteca simple-mask-money.
- Mesma lógica de destaque e mensagem para campos inválidos.

## Tecnologias

HTML · CSS · JavaScript · jQuery (`$.ajax`) · simple-mask-money · ViaCEP

## Como rodar

O caminho mais simples é acessar a demo.

O repositório contém apenas os scripts (`cad.js` e `cadproduto.js`) e o arquivo `validacao-doguito-main.zip`, com o layout-base (páginas HTML, CSS, imagens e `simple-mask-money.js`). Para rodar localmente:

1. Extraia o `validacao-doguito-main.zip`.
2. Copie `cad.js` e `cadproduto.js` para a pasta extraída.
3. Em `cadastro.html`, inclua o jQuery e `cad.js`; em `cadastro_produto.html`, inclua `simple-mask-money.js` e `cadproduto.js` (as páginas do zip ainda não têm essas tags `<script>`).
4. Abra as páginas no navegador.

---

## 🇺🇸 English

A front-end study project with form validation in JavaScript using the HTML5 Constraint Validation API (`setCustomValidity`, `validity.valid`), built on top of the "Doguito" HTML/CSS starter layout. The customer form blocks users under 18, rejects CPFs with all-identical digits and fills in the address from the ViaCEP API; the product form applies a currency mask with simple-mask-money.

**Demo:** https://validacoes-form-html-com-js.vercel.app. The repository holds only the two scripts and a zip with the starter layout; to run locally, extract the zip, add the scripts (plus jQuery and `simple-mask-money.js`) to `cadastro.html` and `cadastro_produto.html`, and open them in a browser.

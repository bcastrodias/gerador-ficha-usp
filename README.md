# Gerador de Ficha do Aluno — Demonstração

Página estática (um único `index.html`) que gera uma "Ficha do Aluno" no layout do
sistema **Janus** (USP), preenchendo automaticamente unidade, orientador e disciplinas
conforme o curso escolhido (Sociologia, Física, Medicina, Biblioteconomia/Ciência da
Informação, Relações Internacionais).

**Esta é uma versão de demonstração:** os dados pessoais são de uma pessoa fictícia
("Marina Alves Ribeiro"), preenchidos apenas como exemplo. É um modelo/mock — não é
um documento oficial. O código do programa passou a ser fixo, determinado pelo curso.

- Palavra-passe da tela inicial: `subete` (proteção apenas cosmética — o conteúdo é
  público neste site estático).
- Data de emissão = momento da consulta · início do mestrado fixo em 2026 · graduação
  na mesma área do mestrado.
- Como a emissão ocorre poucos meses após a matrícula (aluno ainda no 1º semestre), os
  marcos posteriores — exame de qualificação, depósito e defesa — aparecem **em branco
  (pendentes)**. Não faria sentido exibir "Aprovado" numa defesa ainda não realizada, que
  cairia sempre em data futura em relação à emissão.
- Botão **Gerar PDF (2 páginas)** usa a impressão do navegador ("Salvar como PDF").

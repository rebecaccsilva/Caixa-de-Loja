# 🛒 Caixa de Loja

> Programa em Python que simula o caixa de uma loja: registra os produtos vendidos e, ao final, apresenta um relatório completo da compra.

![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Status](https://img.shields.io/badge/status-concluído-brightgreen?style=for-the-badge)
![License](https://img.shields.io/badge/license-MIT-blue?style=for-the-badge)

---

## 💡 Sobre o projeto

Este é um exercício clássico de lógica de programação: simular o funcionamento de um caixa registrador. O programa pede repetidamente o nome e o preço de cada produto vendido até o usuário decidir encerrar a compra, e então exibe um resumo com:

- 💰 o valor total da compra;
- 📈 quantos produtos custaram mais de R$ 1.000,00;
- 🏷️ qual foi o produto mais barato.

## 🚀 Como usar

```bash
# Clone o repositório
git clone https://github.com/rebecaccsilva/Caixa-de-Loja.git
cd Caixa-de-Loja

# Rode o programa
python caixa.py
```

## 🖥️ Exemplo de execução

```
------------------------------
     LOJA SUPER BARATÃO
------------------------------
Nome do Produto: Fone de ouvido
Preço: R$150
Quer continuar[S/N]? s
Nome do Produto: Notebook
Preço: R$3500
Quer continuar[S/N]? n
--------------- FIM DO PROGRAMA ---------------
O total da compra foi R$3650.00
Temos 0 produtos custando mais de R$1000.00
O produto mais barato foi Fone de ouvido que custa R$150.00
```

## 🎯 O que eu pratiquei aqui

- Estruturas de repetição (`while`) com condição de parada controlada pelo usuário
- Entrada e validação de dados via `input()`
- Comparações para encontrar o menor valor em tempo real, sem usar listas
- Formatação de saída no terminal, incluindo cores com ANSI escape codes

## 🔧 Possíveis evoluções

- [ ] Guardar os produtos em uma lista para permitir relatórios mais detalhados
- [ ] Tratar entradas inválidas (preço não numérico, por exemplo)
- [ ] Corrigir o contador de produtos acima de R$ 1.000 (atualmente não incrementa corretamente)

---

<p align="center">Feito por <a href="https://github.com/rebecaccsilva">Rebeca Silva</a> 💻</p>

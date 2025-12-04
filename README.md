# 🛒 Instacart Insights: Decodificando o Comportamento de Compra

## Sobre o Projeto

A ideia aqui é mergulhar nos dados da Instacart --- aquela plataforma
estilo iFood/Uber Eats focada em supermercado --- e extrair padrões
sólidos sobre como os clientes compram, quando compram e o que
influencia esses hábitos.

O dataset usado é uma versão reduzida e propositalmente "bagunçada" do
original disponibilizado pela Instacart em 2017 para um desafio no
Kaggle. Ele inclui valores faltantes, duplicados e outras pequenas
armadilhas, tudo para te obrigar a trabalhar como alguém do front da
análise de dados.

## 🎯 Objetivo Principal

Limpar, analisar e transformar os dados em insights acionáveis sobre o
comportamento dos clientes. No final, você terá um relatório que
responde perguntas-chave e mostra padrões de forma visual.

## 📌 O Que Você Vai Fazer

### **1. Limpeza de Dados**

-   Lidar com valores ausentes e duplicados.
-   Padronizar colunas e revisar tipos de dados.
-   Garantir integridade antes de qualquer análise.

### **2. Análise Exploratória**

-   Explorar hábitos de compra.
-   Entender padrões de recorrência, horários, categorias e
    comportamentos do cliente.

### **3. Visualizações**

-   Criar gráficos claros, com:
    -   título,
    -   eixos bem rotulados,
    -   legenda quando fizer sentido.
-   Cada gráfico deve finalizar com `plt.show()` para exibir
    corretamente.

### **4. Relatório Final**

-   Responder às questões propostas no notebook.
-   Documentar cada análise com explicações curtas, diretas e embasadas.

## 📂 Fonte dos Dados

Os dados originais podem ser encontrados diretamente no Kaggle (versão
completa e sem alterações).\
A versão usada neste projeto foi adaptada para deixar a execução mais
rápida e mais próxima de cenários reais de sujidade de dados.

## 🚀 Resultado Esperado

Ao concluir, você terá: - Uma base limpa e confiável. - Visualizações
sólidas. - Um mini--painel analítico com respostas claras. - Um
entendimento afiado dos hábitos dos clientes da Instacart.

## Conclusão

A análise mostrou que os clientes compram principalmente aos domingos e entre 9h e 11h, reforçando um padrão de compra semanal, com picos em 7 dias e na compra do mês (30 dias). Após as 18h, o movimento despenca. O engajamento é baixo para a maioria — muitos fazem só 1 a 5 pedidos — enquanto um pequeno grupo de heavy users concentra alto valor. Nos produtos, banana lidera com folga, e os carrinhos costumam ter 5 a 10 itens, com raras compras grandes. O padrão geral indica oportunidades claras de retenção, personalização e previsão de demanda.

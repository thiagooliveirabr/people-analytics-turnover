# Turnover: o que faz as pessoas pedirem demissão?

Sou HRBP há mais de 10 anos e, neste projeto, uni a experiência de RH com ciência de dados para responder uma pergunta que todo RH se faz: **quem tem mais risco de sair, e o que fazer com isso?**

📓 **Notebook completo no Kaggle:** [clique aqui](https://www.kaggle.com/code/thiagodoliv/turnover-o-que-faz-as-pessoas-pedirem-demiss-o)

## Base de dados
IBM HR Analytics Employee Attrition & Performance (pública e fictícia), com 1.470 funcionários e 35 variáveis.

## Etapas
1. **Análise exploratória:** quem sai mais, por hora extra, satisfação, nível e salário
2. **Testes estatísticos:** qui-quadrado para verificar se as diferenças são reais
3. **Machine learning:** regressão logística, com tratamento da base desbalanceada
4. **Interpretação:** quais fatores mais pesam no risco de saída
5. **Recomendações de RH:** ações práticas e cuidados éticos

## Principais resultados
- Quem faz hora extra saiu cerca de **3 vezes mais** (30,5% contra 10,4%; p-valor < 0,001)
- A acurácia engana em turnover: o primeiro modelo tinha 86,7% de acurácia, mas identificava só 36% das saídas
- Com `class_weight='balanced'`, a acurácia caiu para 77,7%, mas as saídas identificadas subiram para **64%**
- Anos sem promoção aumentam o risco; mais tempo com o mesmo gestor e mais anos de carreira diminuem

## Ferramentas
Python · pandas · scipy · scikit-learn · matplotlib · Kaggle Notebooks

## Cuidados éticos
O modelo é apoio à decisão, nunca a decisão. Os resultados mostram associações, não causas.

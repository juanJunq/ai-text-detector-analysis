# Detecção de Texto Gerado por IA com Análise de Representação

## 🎯 Objetivo Principal
O objetivo deste projeto foi realizar o fine-tuning de um modelo `roberta-base` para classificar textos como escritos por humanos ou gerados por IA. Além de alcançar alta performance, a investigação focou em analisar e provar a reorganização do espaço de representações interno do modelo como resultado do treinamento.

## 🛠️ Metodologia
* **Modelo:** `roberta-base`
* **Dataset:** `Hello-SimpleAI/HC3`, com um subconjunto balanceado de 20.000 amostras.
* **Técnica de Treino:** Full Fine-Tuning.
* **Análise de Representação:**
    * Visual: PCA e t-SNE
    * Numérica: Similaridade de Cosseno, K-Means com Score de Silhueta e ARI.

## 📊 Resultados Finais Consolidados

| Métrica                                       | Valor        |
|-----------------------------------------------|--------------|
| Modelo Base                                   | roberta-base |
| Total de Amostras (Treino+Val+Teste)          | 20000        |
| Parâmetros Treináveis (Milhões)               | 124.65 M     |
| --- Métricas de Performance ---               |              |
| Acurácia no Teste                             | 0.9935       |
| F1-Score no Teste                             | 0.9935       |
| Precisão no Teste                             | 0.9872       |
| Recall no Teste                               | 1.0000       |
| --- Métricas de Qualidade da Representação ---|              |
| Score de Silhueta (Pós-Treino)                | 0.8489       |
| Adjusted Rand Index (ARI) (Pós-Treino)        | 0.9604       |

## 🖼️ Evidência Visual Chave
*A prova mais impactante da aprendizagem do modelo é a separação de clusters no espaço t-SNE após o fine-tuning:*

![t-SNE Comparativo](tsne_comparativo_1x2.png)


## 💡 Conclusão Principal da Fase 1
O fine-tuning foi extremamente eficaz, não apenas resultando em um classificador com performance próxima da perfeição (~99.5% de acurácia), mas também induzindo uma transformação fundamental no espaço latente do modelo. A análise demonstrou a formação de clusters de classe matematicamente robustos, densos e linearmente separáveis, provando que o modelo aprendeu uma representação interna que espelha fielmente a natureza da tarefa.

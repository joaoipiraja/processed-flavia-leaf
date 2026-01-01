# Flavia Leaf — Máscaras e Contornos (Pré-processamento)

Este repositório contém **máscaras (masks)** e **contornos (contours)** gerados a partir do **Flavia Leaf Dataset**, para uso em tarefas de visão computacional (ex.: extração de descritores de forma, PCA e classificação).

> **Observação:** este repositório **não inclui** as imagens originais do dataset (por questões de licença/distribuição). Ele contém apenas os *artefatos derivados* (máscaras e contornos) e scripts para reproduzir o pipeline.

---

## 📌 O que há aqui

- **Máscaras (masks):** imagens binárias (ou em tons de cinza) indicando a região da folha.
- **Contornos (contours):** imagens com o contorno da folha (overlay ou desenho do contorno).
- **Estrutura por classe:** os arquivos são organizados seguindo o padrão `class_XX_Nome/arquivo.ext`, preservando a correspondência com o dataset.
